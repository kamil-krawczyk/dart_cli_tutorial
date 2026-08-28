---
id: "3.1"
title: "dart run — uruchamianie programów"
difficulty: "intermediate"
section: "03-uruchamianie-kompilacja"
prerequisites:
  - "Tworzenie projektów — dart create"
---

# 3.1 dart run — uruchamianie programów

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Tworzenie projektów — dart create](../02-projekty/01-dart-create.md)
- **Cele nauki:**
  1. Uruchamiać lokalny plik Dart, plik wykonywalny lokalnego pakietu (`<pakiet>:<wykonywalny>`) oraz zdalnego pakietu (`<pakiet>@<deskryptor>`).
  2. Rozumieć, co dzieje się przy `dart run` (kompilacja JIT) i jak odróżnić błąd kompilacji od błędu w czasie działania po kodzie wyjścia.
  3. Stosować flagi `--enable-asserts`, `--observe`, `--verbosity`, `-e`/`--eval` i `--offline`.
  4. Przekazywać argumenty do programu i odróżniać je od opcji VM.
  5. Definiować stałe kompilacyjne opcją `-D<nazwa>=<wartość>` i odczytywać je konstruktorami `fromEnvironment`.

> Komendy i wyjście zweryfikowano na **Dart SDK 3.14.0** (macOS arm64). Ścieżki w komunikatach skrócono do `/sciezka/...`.

---

## Sekcja wyjaśniająca

`dart run` uruchamia program Dart na **maszynie wirtualnej Dart (Dart VM)** bez tworzenia osobnego pliku wykonywalnego. Pod spodem kod jest najpierw kompilowany do formatu pośredniego (*kernel*), a potem wykonywany przez VM z kompilatorem **JIT** (just-in-time), który tłumaczy kod na maszynowy w trakcie działania. Dzięki temu cykl „zmień kod → uruchom” jest szybki, co sprawia, że `dart run` to podstawowe narzędzie w trakcie programowania. Do dystrybucji gotowego programu służy `dart compile` (moduł 3.2).

**Składnia:**

```text
dart run [vm-options] <dart-file>|<local-package>[:<executable>] [args]
dart run <remote-package>[:<executable>]@<descriptor> [args]
```

Cztery formy uruchamiania:

1. **Bez argumentów** — `dart run` w katalogu pakietu uruchamia `bin/<nazwa_pakietu>.dart`. Dlatego `dart create` podpowiada po prostu `cd moja_apka && dart run`.
2. **Lokalny plik Dart** — `dart run bin/main.dart` (albo skrót `dart bin/main.dart`).
3. **Plik wykonywalny lokalnego pakietu** — `<pakiet>:<wykonywalny>` uruchamia program z pakietu będącego zależnością projektu (lub z samego projektu). `dart run test:test` uruchamia plik wykonywalny `test` z pakietu `test`. Gdy nazwę pliku wykonywalnego pominiesz, użyta zostanie nazwa pakietu: `dart run test` ≡ `dart run test:test`.
4. **Plik wykonywalny zdalnego pakietu** — `<pakiet>@<deskryptor>` pobiera i uruchamia pakiet, który **nie jest** zależnością projektu (np. jednorazowe narzędzie).

**Argumenty po wskazaniu programu trafiają do programu** (do `main(List<String> args)`), a nie do `dart run`. Opcje dla `dart run` i dla VM muszą stać **przed** nazwą pliku.

### Tabela flag

| Flaga | Forma skrócona | Opis | Wartość domyślna |
|-------|----------------|------|------------------|
| `--[no-]enable-asserts` | — | Włącza wykonywanie instrukcji `assert`. | wyłączone |
| `--observe[=<port>[/<adres>]]` | — | Uruchamia program w trybie debugowania: włącza VM Service (domyślnie port `8181`), serwuje DevTools i wstrzymuje izolaty przy wyjściu oraz przy nieobsłużonym wyjątku. | wyłączone |
| `--verbosity=<poziom>` | — | Poziom szczegółowości komunikatów **kompilacji**: `error`, `warning`, `info`, `all`. | `all` |
| `--eval=<kod>` | `-e` | Wykonuje fragment kodu Dart podany w wierszu poleceń (musi zawierać funkcję `main`). | — |
| `--offline` | — | Nie odpytuje sieci (np. przy rozwiązywaniu zależności). | wyłączone |
| `--package-constraint=<spec>` | `-P` | Dodatkowe ograniczenie wersji jednego pakietu przy rozwiązywaniu zależności, np. `-P path:^1.8.0` (przydatne przy zdalnych pakietach). | — |
| `-D<nazwa>=<wartość>` | — | Opcja VM: definiuje stałą środowiskową odczytywaną przez `fromEnvironment`. | — |

Pełną listę opcji VM (np. `--pause-isolates-on-start`, `--enable-vm-service`) pokazuje `dart help -v run`.

### Składnia `@<deskryptor>` dla zdalnych pakietów

Deskryptor to łańcuch w formacie YAML opisujący, skąd pobrać pakiet — tak samo jak wpis zależności w `pubspec.yaml`:

- **Najnowsza stabilna wersja:** `dart run pubviz@`
- **Ograniczenie wersji:** `dart run pubviz@^4.0.0`
- **Własny serwer pakietów:** `dart run 'pubviz@{hosted: https://my_repository.com, version: ^1.0.0}'`
- **Repozytorium git:** `dart run 'pubviz@{git: https://github.com/kevmoo/pubviz}'`

Deskryptory ze spacjami lub nawiasami klamrowymi ujmij w apostrofy, aby powłoka przekazała je jako jeden argument. Pamiętaj, że uruchamiasz w ten sposób **cudzy kod** — tak samo jak przy instalowaniu programu, upewnij się, że ufasz źródłu.

### Stałe kompilacyjne przez `-D`

`-D<nazwa>=<wartość>` definiuje **stałą środowiskową dostępną w czasie kompilacji**. Odczytuje się ją konstruktorami `String.fromEnvironment`, `bool.fromEnvironment` lub `int.fromEnvironment`, zawsze jako `const`:

```dart
const tryb = String.fromEnvironment('TRYB', defaultValue: 'produkcja');
const debug = bool.fromEnvironment('DEBUG');            // domyślnie false
const port = int.fromEnvironment('PORT', defaultValue: 8080);
```

Ponieważ wartość jest stałą kompilacyjną, kompilator może wyciąć nieużywane gałęzie (`if (debug) {...}` przy `debug == false` znika z wyniku). Przy `dart compile` wartość zostaje **na stałe wkompilowana** w artefakt — zmiana wymaga ponownej kompilacji. To odróżnia `-D` od zmiennych środowiskowych systemu (`Platform.environment['X']`), które są odczytywane w czasie działania.

### Kody wyjścia: błąd kompilacji czy błąd w działaniu?

| Sytuacja | Kod wyjścia |
|----------|-------------|
| program zakończył się normalnie | `0` (lub wartość ustawiona przez `exit(n)` z `dart:io`) |
| błąd kompilacji (np. błąd typów) — program w ogóle nie wystartował | `254` |
| nieobsłużony wyjątek w czasie działania (np. niespełniony `assert`) | `255` |

---

## Przykłady użycia

### Przykład 1 — lokalny plik Dart z argumentami

```dart
// powitanie.dart
void main(List<String> args) {
  if (args.isEmpty) {
    print('Uzycie: dart run powitanie.dart <imie> [imie...]');
    return;
  }
  for (final imie in args) {
    print('Witaj, $imie!');
  }
}
```

```console
$ dart run powitanie.dart Ala Bartek
Witaj, Ala!
Witaj, Bartek!
```

### Przykład 2 — plik wykonywalny pakietu

```console
$ dart run test:test
00:00 +0: loading test/moja_apka_test.dart
00:00 +0: test/moja_apka_test.dart: calculate
00:00 +1: All tests passed!
```

Uruchomiony został plik wykonywalny `test` z pakietu `test` (zależności projektu) — dokładnie to robi pod spodem `dart test`. W projekcie `moja_apka` zadziałają też `dart run moja_apka` oraz `dart run moja_apka:moja_apka` — wszystkie trzy uruchomią `bin/moja_apka.dart`.

### Przykład 3 — zdalny pakiet z ograniczeniem wersji

```console
$ dart run pubviz@^4.0.0 --help
```

`dart run` pobierze z pub.dev pakiet `pubviz` w wersji zgodnej z `^4.0.0` (do pamięci podręcznej, nie do Twojego `pubspec.yaml`), skompiluje go i uruchomi z argumentem `--help`.

### Przykład 4 — `--enable-asserts`

```dart
// sprawdz.dart
void main(List<String> args) {
  final wiek = int.parse(args.isEmpty ? '-5' : args[0]);
  assert(wiek >= 0, 'wiek nie moze byc ujemny: $wiek');
  print('wiek = $wiek');
}
```

Domyślnie `assert` jest ignorowany:

```console
$ dart run sprawdz.dart -5
wiek = -5
```

Z `--enable-asserts` niespełniony `assert` rzuca `AssertionError`:

```console
$ dart run --enable-asserts sprawdz.dart -5
Unhandled exception:
'file:///sciezka/sprawdz.dart': Failed assertion: line 3 pos 10: 'wiek >= 0': wiek nie moze byc ujemny: -5
#0      _AssertionError._doThrowNew (dart:core-patch/errors_patch.dart:67:4)
#1      _AssertionError._throwNew (dart:core-patch/errors_patch.dart:49:5)
#2      main (file:///sciezka/sprawdz.dart:3:10)
#3      _delayEntrypointInvocation.<anonymous closure> (dart:isolate-patch/isolate_patch.dart:311:33)
#4      _RawReceivePort._handleMessage (dart:isolate-patch/isolate_patch.dart:192:12)
$ echo $?
255
```

Pod komunikatem widać **ślad stosu** (stack trace): ramka `#2 main (.../sprawdz.dart:3:10)` wskazuje dokładne miejsce w Twoim kodzie. Asercje to narzędzie programisty — `dart test` włącza je automatycznie, a skompilowane programy (`dart compile exe`) domyślnie je pomijają.

### Przykład 5 — błąd kompilacji

```dart
// blad.dart
void main() {
  int x = "a";
}
```

```console
$ dart run blad.dart
blad.dart:2:11: Error: A value of type 'String' can't be assigned to a variable of type 'int'.
  int x = "a";
          ^
$ echo $?
254
```

Tym razem nie ma śladu stosu — program nawet nie wystartował. Taki błąd wykryłby wcześniej `dart analyze` (moduł 4.1).

### Przykład 6 — stała kompilacyjna przez `-D`

```dart
// env.dart
const tryb = String.fromEnvironment('TRYB', defaultValue: 'produkcja');

void main() {
  print('Tryb: $tryb');
}
```

```console
$ dart run env.dart
Tryb: produkcja

$ dart run -DTRYB=deweloperski env.dart
Tryb: deweloperski

$ dart run env.dart -DTRYB=deweloperski
Tryb: produkcja
```

Trzecie wywołanie to częsty błąd: `-DTRYB=...` stoi **po** nazwie pliku, więc trafiło do `args` programu jako zwykły tekst, a nie do VM.

### Przykład 7 — szybki eksperyment z `-e`

```console
$ dart run -e 'void main() => print(2 + 2);'
4
```

Kod musi być kompletnym programem z funkcją `main` — samo `print(2 + 2)` zakończy się błędem kompilacji. `-e` przydaje się do szybkich sprawdzeń, np. `dart run -e 'import "dart:io"; void main() => print(Platform.version);'`.

### Przykład 8 — debugowanie z `--observe`

```dart
// dlugi.dart
Future<void> main() async {
  print('start');
  await Future<void>.delayed(const Duration(seconds: 2));
  print('koniec');
}
```

```console
$ dart run --observe dlugi.dart
The Dart VM service is listening on http://127.0.0.1:8181/<TOKEN>=/
The Dart DevTools debugger and profiler is available at: http://127.0.0.1:8181/<TOKEN>=/devtools/?uri=ws://127.0.0.1:8181/<TOKEN>=/ws
start
koniec
vm-service: isolate(...)  'main' has no debugger attached and is paused at exit.  Connect to the Dart VM service at http://127.0.0.1:8181/<TOKEN>=/ to debug.
```

Otwórz drugi adres w przeglądarce, aby zobaczyć DevTools (profiler, pamięć, debugger) dla działającego programu. Zwróć uwagę na ostatni wiersz: `--observe` **wstrzymuje program przy wyjściu**, żebyś zdążył obejrzeć jego stan — proces nie zakończy się sam, przerwij go klawiszami Ctrl+C. Port zmienisz przez `--observe=8282`. `<TOKEN>` to losowy kod uwierzytelniający, który chroni VM Service przed nieuprawnionym dostępem.

---

## Typowe pułapki

- **Opcje po nazwie pliku.** `dart run plik.dart --enable-asserts` przekaże `--enable-asserts` programowi, a nie VM. Opcje `dart run` zawsze przed plikiem.
- **„Mój program się zawiesił” przy `--observe`.** To zamierzone wstrzymanie przy wyjściu, nie zawieszenie.
- **Asercje w produkcji.** Nie używaj `assert` do walidacji danych od użytkownika — w skompilowanym programie asercje są domyślnie wyłączone, więc walidacja zniknie. Do tego służą zwykłe `if` + wyjątek.
- **`-D` a zmienne środowiskowe.** `-DTRYB=x` nie ustawia zmiennej środowiskowej i `Platform.environment['TRYB']` jej nie zobaczy. Z kolei `TRYB=x dart run env.dart` ustawia zmienną środowiskową, ale nie stałą `fromEnvironment`.

---

## Podsumowanie

### Kluczowe wnioski

1. `dart run` uruchamia program na Dart VM (kompilacja JIT) — szybki cykl pracy podczas programowania; bez argumentów uruchamia `bin/<nazwa_pakietu>.dart`.
2. Formy: plik (`dart run plik.dart` lub `dart plik.dart`), pakiet lokalny (`<pakiet>:<wykonywalny>`), pakiet zdalny (`<pakiet>@<deskryptor>`).
3. Wszystko po nazwie programu trafia do `main(args)`; opcje VM i `dart run` (`--enable-asserts`, `-D...`, `--observe`) muszą stać przed nią.
4. Kod `254` oznacza błąd kompilacji, `255` — nieobsłużony wyjątek w czasie działania.
5. `-D<nazwa>=<wartość>` definiuje stałą kompilacyjną (`fromEnvironment`), wkompilowywaną na stałe przy `dart compile`.
6. `--observe` uruchamia VM Service i DevTools, a `-e` pozwala wykonać fragment kodu z wiersza poleceń.

---

**Następny moduł:** [dart compile — kompilacja do różnych formatów](02-dart-compile.md)
**Poprzedni moduł:** [Tworzenie projektów — dart create](../02-projekty/01-dart-create.md)
