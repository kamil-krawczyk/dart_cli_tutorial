---
id: "4.1"
title: "dart analyze — analiza statyczna kodu"
difficulty: "intermediate"
section: "04-jakosc-kodu"
prerequisites:
  - "Tworzenie projektów — dart create"
---

# 4.1 dart analyze — analiza statyczna kodu

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Tworzenie projektów — dart create](../02-projekty/01-dart-create.md)
- **Cele nauki:**
  1. Zrozumieć, na czym polega statyczna analiza kodu i czym różnią się poziomy ważności `error`, `warning` i `info`.
  2. Poznać składnię `dart analyze` oraz flagi `--fatal-infos`, `--[no-]fatal-warnings` i ukrytą `--format`.
  3. Konfigurować analizator w `analysis_options.yaml`: zestawy reguł, włączanie i wyłączanie lintów, zmiana ważności, wykluczanie plików.
  4. Wyciszać pojedyncze diagnostyki komentarzami `// ignore:`.
  5. Interpretować kody wyjścia i budować z nich bramkę jakości w CI.

> Komendy i wyjście zweryfikowano na **Dart SDK 3.14.0** z pakietem `lints` 6.1.0.

---

## Sekcja wyjaśniająca

`dart analyze` przeprowadza **statyczną analizę** kodu — bada go bez uruchamiania. To ten sam analizator, który podkreśla błędy w edytorze; komenda pozwala uruchomić go z terminala lub w CI dla całego projektu naraz.

**Składnia:** `dart analyze [arguments] [<directory>]`

Bez argumentu analizowany jest bieżący katalog. Można wskazać inny katalog albo pojedynczy plik (`dart analyze bin/main.dart`).

### Trzy poziomy ważności

| Poziom | Co oznacza | Przykład |
|--------|------------|----------|
| `error` | kod jest niepoprawny i się nie skompiluje | przypisanie `String` do zmiennej `int` (`invalid_assignment`) |
| `warning` | kod się skompiluje, ale niemal na pewno zawiera błąd | nieużywana zmienna lokalna (`unused_local_variable`), martwy kod |
| `info` | sugestia stylu lub dobrej praktyki — najczęściej reguła lintera | `prefer_single_quotes`, `avoid_print` |

Diagnostyki typu `error` i `warning` pochodzą z samego języka. Diagnostyki `info` to w większości **linty** — reguły, które włączasz sam w `analysis_options.yaml`.

### Tabela flag

| Flaga | Opis | Wartość domyślna |
|-------|------|------------------|
| `--fatal-infos` | Problemy `info` też powodują niezerowy kod wyjścia. | wyłączona |
| `--[no-]fatal-warnings` | Problemy `warning` powodują niezerowy kod wyjścia; `--no-fatal-warnings` to wyłącza. | włączona |
| `--format=<default\|json\|machine>` | Format wyjścia (opcja ukryta, widoczna w `dart help -v analyze`). `json` i `machine` służą do przetwarzania przez inne narzędzia. | `default` |

### Kody wyjścia

Kod wyjścia odpowiada **najpoważniejszemu** zgłoszonemu problemowi, ale tylko jeśli ten poziom jest uznany za krytyczny (*fatal*):

| Najpoważniejszy problem | Domyślnie | `--fatal-infos` | `--no-fatal-warnings` |
|-------------------------|-----------|-----------------|-----------------------|
| brak problemów | `0` | `0` | `0` |
| `info` | `0` | `1` | `0` |
| `warning` | `2` | `2` | `0` |
| `error` | `3` | `3` | `3` |

Błędy (`error`) zawsze dają kod `3` — nie da się ich „wyłączyć” flagą. Dzięki temu w CI ustalasz rygor bramki jakości: od „blokują tylko błędy” (`--no-fatal-warnings`) po „blokuje nawet sugestia stylu” (`--fatal-infos`).

### Konfiguracja w `analysis_options.yaml`

Plik w katalogu głównym projektu steruje analizatorem. Projekt z `dart create` zawiera minimalną wersję:

```yaml
include: package:lints/recommended.yaml
```

`include` dołącza gotowy **zestaw reguł**. Pakiet `lints` oferuje dwa: `core.yaml` (reguły wykrywające realne problemy, wymagane przez pub.dev do pełnej punktacji) oraz `recommended.yaml` (core + reguły stylu; zalecany dla większości projektów). Flutter ma własny zestaw `package:flutter_lints/flutter.yaml`.

Rozbudowany przykład pokazujący wszystkie najważniejsze mechanizmy:

```yaml
include: package:lints/recommended.yaml

analyzer:
  exclude:
    - lib/generated/**          # nie analizuj plików generowanych
  errors:
    unused_local_variable: error   # podnieś ważność: warning -> error
    avoid_print: ignore            # wyłącz zgłaszanie całkowicie
  language:
    strict-casts: true          # zabroń niejawnych rzutowań z dynamic

linter:
  rules:
    - prefer_single_quotes      # włącz dodatkową regułę
    - prefer_final_locals
    - avoid_print
```

- **`linter.rules`** — lista reguł do włączenia ponad to, co daje zestaw z `include`. Aby wyłączyć regułę z zestawu, użyj formy mapy: `rules: { avoid_print: false }`.
- **`analyzer.errors`** — zmienia ważność diagnostyki (`error`, `warning`, `info`) lub ją wyłącza (`ignore`).
- **`analyzer.exclude`** — wzorce plików pomijanych przez analizator.
- **`analyzer.language`** — tryby ścisłe: `strict-casts`, `strict-inference`, `strict-raw-types`.

Katalog wszystkich reguł lintera: <https://dart.dev/tools/linter-rules>.

### Wyciszanie pojedynczej diagnostyki

Czasem naruszenie reguły jest świadome. Zamiast wyłączać regułę w całym projekcie, wycisz ją lokalnie:

```dart
// ignore: avoid_print
print('debug');                 // wyciszone tylko w następnym wierszu

// ignore_for_file: avoid_print  // wyciszone w całym pliku (na początku pliku)
```

Dobra praktyka: przy `// ignore:` dopisz krótko, dlaczego naruszenie jest uzasadnione.

---

## Przykłady użycia

### Przykład 1 — analiza bez problemów

```console
$ dart analyze
Analyzing analyze_demo...
No issues found!
$ echo $?
0
```

### Przykład 2 — ostrzeżenie (`warning`)

```dart
// bin/analyze_demo.dart
void main() {
  int x = 5;
  print('hi');
}
```

```console
$ dart analyze
Analyzing analyze_demo...

warning - bin/analyze_demo.dart:2:7 - The value of the local variable 'x' isn't used. Try removing the variable or using it. - unused_local_variable

1 issue found.
$ echo $?
2
```

Anatomia diagnostyki: **ważność** (`warning`) – **lokalizacja** (`plik:wiersz:kolumna`) – **komunikat z podpowiedzią** – **kod diagnostyki** (`unused_local_variable`). Kod diagnostyki wpiszesz w wyszukiwarkę, w `// ignore:` albo w `dart fix --code=` (moduł 4.3).

Z `--no-fatal-warnings` ta sama analiza zwróci kod `0`.

### Przykład 3 — linty (`info`) i `--fatal-infos`

Z konfiguracją włączającą `prefer_single_quotes` i `avoid_print`:

```yaml
# analysis_options.yaml
include: package:lints/recommended.yaml

linter:
  rules:
    - prefer_single_quotes
    - avoid_print
```

```dart
// bin/analyze_demo.dart
void main() {
  print("hi");
}
```

```console
$ dart analyze
Analyzing analyze_demo...

   info - bin/analyze_demo.dart:2:3 - Don't invoke 'print' in production code. Try using a logging framework. - avoid_print
   info - bin/analyze_demo.dart:2:9 - Unnecessary use of double quotes. Try using single quotes unless the string contains single quotes. - prefer_single_quotes

2 issues found.
$ echo $?
0

$ dart analyze --fatal-infos
...
2 issues found.
$ echo $?
1
```

Jeden wiersz kodu narusza dwie reguły — każda jest zgłaszana osobno. Bez wpisów w `linter.rules` ten sam kod nie wygenerowałby żadnej diagnostyki.

### Przykład 4 — błąd (`error`)

```dart
void main() {
  int x = "a";
  print(x);
}
```

```console
$ dart analyze
Analyzing analyze_demo...

  error - bin/analyze_demo.dart:2:11 - A value of type 'String' can't be assigned to a variable of type 'int'. Try changing the type of the variable, or casting the right-hand type to 'int'. - invalid_assignment
   info - bin/analyze_demo.dart:2:11 - Unnecessary use of double quotes. Try using single quotes unless the string contains single quotes. - prefer_single_quotes
   info - bin/analyze_demo.dart:3:3 - Don't invoke 'print' in production code. Try using a logging framework. - avoid_print

3 issues found.
$ echo $?
3
```

### Przykład 5 — format maszynowy dla CI

```console
$ dart analyze --format=machine
ERROR|COMPILE_TIME_ERROR|INVALID_ASSIGNMENT|/sciezka/bin/analyze_demo.dart|2|11|3|A value of type 'String' can't be assigned to a variable of type 'int'.
INFO|LINT|PREFER_SINGLE_QUOTES|/sciezka/bin/analyze_demo.dart|2|11|3|Unnecessary use of double quotes.
INFO|LINT|AVOID_PRINT|/sciezka/bin/analyze_demo.dart|3|3|5|Don't invoke 'print' in production code.
```

Pola oddzielone `|`: ważność, typ, kod, plik, wiersz, kolumna, długość, komunikat — łatwe do przetworzenia skryptem (np. `cut -d'|' -f1 | sort | uniq -c`). `--format=json` zwraca to samo jako JSON. Pamiętaj, że domyślny format jest przeznaczony dla ludzi i może się zmieniać między wersjami SDK — skrypty powinny korzystać z `json` lub `machine`.

---

## Typowe pułapki

- **„W edytorze widzę błędy, a CI przechodzi”.** Domyślnie `info` nie zmienia kodu wyjścia. Jeśli chcesz, by linty blokowały CI, użyj `--fatal-infos`.
- **Reguła z listy nie działa.** Sprawdź wcięcia YAML (reguły to elementy listy pod `linter:` → `rules:`) i czy nazwa reguły jest poprawna — analizator zgłosi nieznaną regułę jako ostrzeżenie w samym `analysis_options.yaml`.
- **Masowe `// ignore_for_file:`.** Wyciszenie diagnostyki w całym pliku ukrywa też przyszłe problemy. Wyciszaj możliwie wąsko.
- **Analiza pojedynczego pliku a konfiguracja.** `dart analyze bin/main.dart` nadal korzysta z `analysis_options.yaml` projektu, w którym leży plik.

---

## Podsumowanie

### Kluczowe wnioski

1. `dart analyze` bada kod bez uruchamiania i zgłasza diagnostyki trzech poziomów: `error` (kod niepoprawny), `warning` (prawdopodobny błąd) i `info` (sugestie, głównie linty).
2. Kod wyjścia: `0` brak problemów krytycznych, `1` info (tylko z `--fatal-infos`), `2` warning (domyślnie krytyczne), `3` error (zawsze).
3. `analysis_options.yaml` dołącza zestaw reguł (`include`), włącza linty (`linter.rules`), zmienia ważność (`analyzer.errors`) i wyklucza pliki (`analyzer.exclude`).
4. `// ignore: <kod>` i `// ignore_for_file: <kod>` wyciszają diagnostykę lokalnie.
5. Do skryptów i CI używaj `--format=json` lub `--format=machine`.

---

**Następny moduł:** [dart format — formatowanie kodu](02-dart-format.md)
**Poprzedni moduł:** [Budowanie aplikacji — dart build](../03-uruchamianie-kompilacja/03-dart-build.md)
