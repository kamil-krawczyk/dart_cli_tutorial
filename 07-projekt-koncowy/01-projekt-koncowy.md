---
id: "7.1"
title: "Projekt końcowy — pełny cykl życia narzędzia CLI"
difficulty: "intermediate"
section: "07-projekt-koncowy"
prerequisites:
  - "Wszystkie poprzednie moduły"
---

# 7.1 Projekt końcowy — pełny cykl życia narzędzia CLI

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** moduły 1.1–6.2
- **Cele nauki:**
  1. Przejść z jednym projektem przez wszystkie etapy: utworzenie, implementację, testy, kontrolę jakości, dokumentację, kompilację i instalację.
  2. Zobaczyć, jak komendy `dart` współpracują ze sobą w realnym przepływie pracy.
  3. Zbudować lokalną bramkę jakości i potok CI.

> Wszystkie kroki i wyjścia zweryfikowano na **Dart SDK 3.14.0** (macOS arm64).

---

## Cel projektu

Zbudujemy narzędzie `slowa`, które wypisuje najczęstsze słowa w pliku tekstowym lub w tekście podanym na wejściu standardowym:

```console
$ slowa -n 3 tekst.txt
    3  ma
    2  ala
    2  kot
```

| Etap | Komendy | Moduł |
|------|---------|-------|
| 1. Utworzenie projektu | `dart create -t cli` | 2.1 |
| 2. Logika i testy | `dart test` | 4.4 |
| 3. Interfejs CLI i uruchamianie | `dart run` | 3.1 |
| 4. Kontrola jakości | `dart analyze`, `dart format`, `dart fix` | 4.1–4.3 |
| 5. Dokumentacja | `dart doc` | 6.1 |
| 6. Kompilacja i dystrybucja | `dart compile exe`, `dart build cli`, `dart install` | 3.2, 3.3, 5.3 |
| 7. Automatyzacja | skrypt bramki jakości, CI | — |

---

## Etap 1 — utworzenie projektu

```console
$ dart create -t cli slowa
$ cd slowa
```

Szablon `cli` daje nam zależność `args` i gotowy szkielet parsera argumentów, ale nie ma katalogów `lib/` i `test/` — utworzymy je, stosując wzorzec „cienki `bin/`, gruby `lib/`”.

Uzupełnij metadane w `pubspec.yaml` i dodaj sekcję `executables`, żeby narzędzie dało się zainstalować globalnie:

```yaml
name: slowa
description: Zlicza najczęstsze słowa w tekście.
version: 1.0.0

environment:
  sdk: ^3.14.0

dependencies:
  args: ^2.7.0

dev_dependencies:
  lints: ^6.0.0
  test: ^1.25.6

executables:
  slowa:
```

---

## Etap 2 — logika w `lib/` i testy

Logika nie wie nic o terminalu ani plikach — przyjmuje tekst, zwraca dane. Dzięki temu łatwo ją przetestować.

```dart
// lib/slowa.dart
/// Narzędzia do analizy częstości słów w tekście.
library;

/// Zlicza wystąpienia słów w [tekst], ignorując wielkość liter.
///
/// Słowem jest ciąg liter (także polskich) lub cyfr.
///
/// ```dart
/// policzSlowa('Ala ma kota, kota ma Ala'); // {ala: 2, ma: 2, kota: 2}
/// ```
Map<String, int> policzSlowa(String tekst) {
  final wynik = <String, int>{};
  final wzorzec = RegExp(r'[\p{L}\p{N}]+', unicode: true);
  for (final dopasowanie in wzorzec.allMatches(tekst.toLowerCase())) {
    final slowo = dopasowanie.group(0)!;
    wynik[slowo] = (wynik[slowo] ?? 0) + 1;
  }
  return wynik;
}

/// Zwraca [n] najczęstszych słów z [liczniki], od najczęstszego.
///
/// Przy równej liczbie wystąpień słowa są sortowane alfabetycznie.
List<MapEntry<String, int>> najczestsze(Map<String, int> liczniki, int n) {
  final wpisy = liczniki.entries.toList()
    ..sort((a, b) {
      final porownanie = b.value.compareTo(a.value);
      return porownanie != 0 ? porownanie : a.key.compareTo(b.key);
    });
  return wpisy.take(n).toList();
}
```

Wzorzec `[\p{L}\p{N}]+` z flagą `unicode: true` dopasowuje litery dowolnego alfabetu — zwykłe `\w` nie obejmuje polskich znaków.

```dart
// test/slowa_test.dart
import 'package:slowa/slowa.dart';
import 'package:test/test.dart';

void main() {
  group('policzSlowa', () {
    test('ignoruje wielkość liter i interpunkcję', () {
      expect(policzSlowa('Ala ma kota, kota ma Ala!'), {
        'ala': 2,
        'ma': 2,
        'kota': 2,
      });
    });

    test('obsługuje polskie znaki', () {
      expect(policzSlowa('Żółw żółw'), {'żółw': 2});
    });

    test('pusty tekst daje pustą mapę', () {
      expect(policzSlowa(''), isEmpty);
    });
  });

  group('najczestsze', () {
    test('sortuje malejąco, a przy remisie alfabetycznie', () {
      final wynik = najczestsze({'b': 2, 'a': 2, 'c': 5}, 2);
      expect(wynik.map((e) => e.key), ['c', 'a']);
    });
  });
}
```

```console
$ dart test
00:00 +0: loading test/slowa_test.dart
00:00 +0: test/slowa_test.dart: policzSlowa ignoruje wielkość liter i interpunkcję
00:00 +1: test/slowa_test.dart: policzSlowa obsługuje polskie znaki
00:00 +2: test/slowa_test.dart: policzSlowa pusty tekst daje pustą mapę
00:00 +3: test/slowa_test.dart: najczestsze sortuje malejąco, a przy remisie alfabetycznie
00:00 +4: All tests passed!
```

---

## Etap 3 — interfejs CLI i uruchamianie

`bin/` zajmuje się tylko argumentami, wejściem/wyjściem i kodami wyjścia — zgodnie z konwencją z modułu 1.1 (`64` — błędne użycie, `66` — brak pliku wejściowego, `EX_NOINPUT`):

```dart
// bin/slowa.dart
import 'dart:io';

import 'package:args/args.dart';
import 'package:slowa/slowa.dart';

const String version = '1.0.0';

ArgParser buildParser() {
  return ArgParser()
    ..addFlag('help', abbr: 'h', negatable: false, help: 'Wyświetla tę pomoc.')
    ..addFlag('version', negatable: false, help: 'Wyświetla wersję narzędzia.')
    ..addOption(
      'top',
      abbr: 'n',
      defaultsTo: '10',
      help: 'Liczba najczęstszych słów do wyświetlenia.',
    );
}

Future<void> main(List<String> arguments) async {
  final parser = buildParser();
  final ArgResults wyniki;
  try {
    wyniki = parser.parse(arguments);
  } on FormatException catch (e) {
    stderr.writeln(e.message);
    stderr.writeln('Użycie: slowa [opcje] [plik]\n${parser.usage}');
    exit(64);
  }

  if (wyniki.flag('help')) {
    stdout.writeln('Użycie: slowa [opcje] [plik]\n${parser.usage}');
    return;
  }
  if (wyniki.flag('version')) {
    stdout.writeln('slowa $version');
    return;
  }

  final top = int.tryParse(wyniki.option('top')!);
  if (top == null || top < 1) {
    stderr.writeln('Opcja --top wymaga dodatniej liczby całkowitej.');
    exit(64);
  }

  final String tekst;
  if (wyniki.rest.isEmpty) {
    tekst = await stdin.transform(systemEncoding.decoder).join();
  } else {
    final plik = File(wyniki.rest.first);
    if (!plik.existsSync()) {
      stderr.writeln('Nie znaleziono pliku: ${plik.path}');
      exit(66);
    }
    tekst = plik.readAsStringSync();
  }

  for (final wpis in najczestsze(policzSlowa(tekst), top)) {
    stdout.writeln('${wpis.value.toString().padLeft(5)}  ${wpis.key}');
  }
}
```

Komunikaty o błędach trafiają na `stderr`, a wyniki na `stdout` — dzięki temu wynik można przekierować do pliku lub kolejnego programu, a błędy nadal widać w terminalu.

Plik testowy `tekst.txt`:

```text
Ala ma kota.
Kot ma Alę, a Ala ma psa.
Pies i kot to przyjaciele Ali.
```

```console
$ dart run bin/slowa.dart -n 3 tekst.txt
    3  ma
    2  ala
    2  kot

$ echo "ala ma kota ala" | dart run bin/slowa.dart
    2  ala
    1  kota
    1  ma

$ dart run bin/slowa.dart --top abc tekst.txt
Opcja --top wymaga dodatniej liczby całkowitej.
$ echo $?
64

$ dart run bin/slowa.dart brak.txt
Nie znaleziono pliku: brak.txt
$ echo $?
66

$ dart run bin/slowa.dart --nieznana
Could not find an option named "--nieznana".
Użycie: slowa [opcje] [plik]
-h, --help       Wyświetla tę pomoc.
    --version    Wyświetla wersję narzędzia.
-n, --top        Liczba najczęstszych słów do wyświetlenia.
                 (defaults to "10")
```

Zauważ, że „Alę” i „Ali” są liczone osobno od „ala” — narzędzie nie zna polskiej odmiany.

---

## Etap 4 — kontrola jakości

Zaostrzamy analizator:

```yaml
# analysis_options.yaml
include: package:lints/recommended.yaml

analyzer:
  language:
    strict-casts: true
    strict-raw-types: true

linter:
  rules:
    - prefer_single_quotes
    - prefer_final_locals
    - avoid_print
```

W pierwszej wersji `bin/slowa.dart` (jak w szablonie `cli`) wyniki wypisywano przez `print`. Analizator to wychwycił:

```console
$ dart analyze
Analyzing slowa...

   info - bin/slowa.dart:37:5 - Don't invoke 'print' in production code. Try using a logging framework. - avoid_print
   info - bin/slowa.dart:41:5 - Don't invoke 'print' in production code. Try using a logging framework. - avoid_print
   info - bin/slowa.dart:64:5 - Don't invoke 'print' in production code. Try using a logging framework. - avoid_print

3 issues found.
```

W narzędziu CLI wypisywanie wyników to właściwe zachowanie, a nie „debugowy” `print` — dlatego zamiast wyłączać regułę zamieniliśmy `print(...)` na `stdout.writeln(...)`, co jasno wyraża intencję i pozostaje spójne z `stderr.writeln` dla błędów.

Formater również miał uwagi:

```console
$ dart format -o none --set-exit-if-changed .
Changed bin/slowa.dart
Formatted 3 files (1 changed) in 0.00 seconds.
$ dart format .
```

Zmienił wywołanie, które ręcznie podzieliliśmy na kilka wierszy, choć mieściło się w 80 znakach:

```diff
-    ..addFlag(
-      'help',
-      abbr: 'h',
-      negatable: false,
-      help: 'Wyświetla tę pomoc.',
-    )
+    ..addFlag('help', abbr: 'h', negatable: false, help: 'Wyświetla tę pomoc.')
```

To styl tall w działaniu (moduł 4.2): formater sam decyduje o podziale i usuwa zbędny przecinek końcowy.

```console
$ dart analyze
Analyzing slowa...
No issues found!
```

---

## Etap 5 — dokumentacja

Komentarze `///` w `lib/slowa.dart` już istnieją. Sprawdzamy, czy odwołania są poprawne:

```console
$ dart doc --dry-run
Found 0 warnings and 0 errors.
```

---

## Etap 6 — kompilacja i dystrybucja

Samodzielny plik wykonywalny i porównanie czasu startu z `dart run`:

```console
$ dart compile exe bin/slowa.dart -o slowa_exe
Generated: /sciezka/slowa/slowa_exe

$ time ./slowa_exe -n 1 tekst.txt
    3  ma
./slowa_exe -n 1 tekst.txt  0.01s user 0.00s system 73% cpu 0.015 total

$ time dart run bin/slowa.dart -n 1 tekst.txt
    3  ma
dart run bin/slowa.dart -n 1 tekst.txt  0.25s user 0.05s system 122% cpu 0.246 total
```

Plik AOT startuje kilkanaście razy szybciej — dla narzędzia wywoływanego często (np. w skryptach) to ogromna różnica.

Paczka do dystrybucji i instalacja globalna:

```console
$ dart build cli
...
Generated: /sciezka/slowa/build/cli/macos_arm64/bundle/bin/slowa

$ dart install 'slowa@{path: /sciezka/slowa}'
...
Installed: /Users/<user>/Library/Application Support/Dart/install/bin/slowa

$ slowa --version
slowa 1.0.0

$ dart installed
slowa 1.0.0 from "/sciezka/slowa" at 2026-11-28 21:50:23.147798
```

(Wywołanie po samej nazwie `slowa` wymaga katalogu instalacji w `PATH` — moduł 5.3.)

---

## Etap 7 — automatyzacja

### Lokalna bramka jakości

```sh
#!/bin/sh
# tool/sprawdz.sh — bramka jakości: przerywa przy pierwszym niepowodzeniu.
set -e

dart pub get --enforce-lockfile
dart format -o none --set-exit-if-changed .
dart analyze --fatal-infos
dart test
dart doc --dry-run

echo "Wszystkie kontrole przeszły."
```

```console
$ chmod +x tool/sprawdz.sh
$ ./tool/sprawdz.sh
Resolving dependencies...
Downloading packages...
Got dependencies!
Formatted 3 files (0 changed) in 0.00 seconds.
Analyzing slowa...
No issues found!
00:00 +0: loading test/slowa_test.dart
...
00:00 +4: All tests passed!
Found 0 warnings and 0 errors.
Wszystkie kontrole przeszły.
```

Gdy ktoś wprowadzi np. łańcuch w podwójnym cudzysłowie, skrypt zatrzyma się na `dart analyze --fatal-infos` i zakończy kodem `1`:

```console
$ ./tool/sprawdz.sh
...
   info - bin/slowa.dart:6:24 - Unnecessary use of double quotes. Try using single quotes unless the string contains single quotes. - prefer_single_quotes

1 issue found.
$ echo $?
1
```

Kolejność kroków jest celowa: najtańsze i najczęściej zawodzące kontrole (formatowanie, analiza) idą przed wolniejszymi testami.

### Potok CI (GitHub Actions)

Ten sam zestaw kontroli w CI, uruchamiany przy każdym pushu i pull requeście. Plik `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dart-lang/setup-dart@v1
        with:
          sdk: 3.14.0
      - run: dart pub get --enforce-lockfile
      - run: dart format -o none --set-exit-if-changed .
      - run: dart analyze --fatal-infos
      - run: dart test
      - run: dart compile exe bin/slowa.dart -o slowa
```

W GitHub Actions `dart test` automatycznie używa reportera `github`, który oznacza niezaliczone testy bezpośrednio w interfejsie pull requesta (moduł 4.4). Przypięcie wersji SDK (`sdk: 3.14.0`) gwarantuje, że CI formatuje i analizuje kod tak samo jak Twój komputer. Pamiętaj o commitowaniu `pubspec.lock` — bez niego `--enforce-lockfile` się nie powiedzie.

---

## Ściągawka — najważniejsze komendy

| Zadanie | Komenda |
|---------|---------|
| Nowy projekt CLI | `dart create -t cli nazwa` |
| Uruchomienie | `dart run [plik] [args]` |
| Uruchomienie z asercjami / debugowaniem | `dart run --enable-asserts plik.dart` / `dart run --observe plik.dart` |
| Testy | `dart test`, `dart test -n "nazwa"`, `dart test -x wolne` |
| Analiza (CI) | `dart analyze --fatal-infos` |
| Formatowanie / sprawdzenie | `dart format .` / `dart format -o none --set-exit-if-changed .` |
| Poprawki | `dart fix --dry-run` → `dart fix --apply` |
| Migracja SDK | `dart migrate --dry-run` → `dart migrate --apply` |
| Zależności | `dart pub add pakiet`, `dart pub add dev:pakiet`, `dart pub get --enforce-lockfile` |
| Aktualizacje | `dart pub outdated`, `dart pub upgrade`, `dart pub upgrade --major-versions` |
| Plik wykonywalny | `dart compile exe bin/main.dart -o nazwa` |
| Paczka z zasobami kodu | `dart build cli` |
| Instalacja narzędzia | `dart install pakiet`, `dart installed`, `dart uninstall pakiet` |
| Publikacja (podgląd) | `dart pub publish --dry-run` |
| Dokumentacja | `dart doc`, `dart doc --dry-run` |
| Diagnostyka | `dart info`, `dart devtools` |
| Ukryte flagi | `dart help -v <komenda>` |

---

## Podsumowanie

### Kluczowe wnioski

1. Komendy `dart` tworzą spójny przepływ: `create` → `run`/`test` → `analyze`/`format`/`fix` → `doc` → `compile`/`build` → `install`.
2. Podział na logikę w `lib/` i cienki interfejs w `bin/` ułatwia testowanie i dokumentowanie.
3. Narzędzie CLI powinno komunikować się przez kody wyjścia, wypisywać wyniki na `stdout`, a błędy na `stderr`.
4. Ten sam zestaw kontroli warto uruchamiać lokalnie (skrypt) i w CI, z przypiętą wersją SDK i zacommitowanym `pubspec.lock`.

---

**Poprzedni moduł:** [Narzędzia diagnostyczne — dart info i dart devtools](../06-narzedzia-deweloperskie/02-dart-info-devtools.md)
