---
id: "1.1"
title: "Wprowadzenie i opcje globalne"
difficulty: "beginner"
section: "01-wprowadzenie"
prerequisites: []
---

# 1.1 Wprowadzenie i opcje globalne

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** brak (wystarczy zainstalowany Dart SDK)
- **Cele nauki:**
  1. Rozumieć ogólną składnię wywołań narzędzia `dart` oraz różnicę między uruchamianiem komendy a uruchamianiem pliku Dart bezpośrednio.
  2. Rozpoznawać i stosować wszystkie sześć opcji globalnych narzędzia `dart`.
  3. Odczytywać wyjście komend `dart --version` oraz `dart help`, w tym pełną listę komend pogrupowanych w cztery kategorie.
  4. Samodzielnie odkrywać flagi komend — także te ukryte — za pomocą `dart help <komenda>` i `dart help -v <komenda>`.
  5. Rozumieć, czym są kody wyjścia i dlaczego są ważne przy pracy ze skryptami i CI.

> **Wersja SDK:** Wszystkie komendy, flagi i przykłady wyjścia w całym samouczku odnoszą się do **Dart SDK 3.14** (zweryfikowano na wersji 3.14.0, macOS arm64). Jeśli zainstalowana u Ciebie wersja `dart` jest inna, wyjście może się różnić (numery wersji, dodatkowe lub brakujące komendy albo flagi). Zawsze możesz sprawdzić aktualny stan komendą `dart help <komenda>`.

---

## Sekcja wyjaśniająca

Narzędzie `dart` to program wiersza poleceń dostarczany razem z Dart SDK. Służy do tworzenia projektów, uruchamiania i kompilowania kodu, analizy jakości, testowania oraz zarządzania pakietami. Wszystko, co robi za Ciebie edytor (VS Code, IntelliJ), sprowadza się ostatecznie do wywołań tego narzędzia — dlatego jego znajomość pozwala zrozumieć, co dzieje się „pod maską”, i zautomatyzować pracę w skryptach oraz potokach CI.

> **Dart z Flutterem.** Jeśli masz zainstalowany Flutter, komenda `dart` jest częścią Fluttera (`flutter/bin/dart`) i działa identycznie. Wersję Darta dołączoną do Fluttera sprawdzisz tak samo: `dart --version`.

### Ogólna składnia wywołań

```console
dart <command|dart-file> [arguments]
```

Pierwszym argumentem po nazwie programu jest albo **komenda** (np. `run`, `analyze`, `pub`), albo **ścieżka do pliku Dart** (np. `bin/main.dart`). Po nim następują opcjonalne argumenty — flagi lub parametry przekazywane do komendy bądź do uruchamianego programu.

**Uruchomienie komendy vs uruchomienie pliku Dart.** To rozróżnienie jest kluczowe:

- Gdy pierwszym argumentem jest **nazwa komendy**, narzędzie `dart` wykonuje wbudowaną funkcję o tej nazwie. Przykładowo `dart analyze` uruchamia statyczną analizę kodu — to funkcja narzędzia, a nie Twój program.
- Gdy pierwszym argumentem jest **ścieżka do pliku `.dart`**, narzędzie `dart` uruchamia funkcję `main()` z tego pliku. Jest to skrót równoważny komendzie `dart run <plik>`.

Innymi słowy: `dart <nazwa_komendy>` steruje samym narzędziem, a `dart <plik>.dart` uruchamia Twój kod.

### Opcje globalne

Opcje globalne to flagi stosowane do samego narzędzia `dart`, niezależnie od wybranej komendy. Zwyczajowo podaje się je przed nazwą komendy (np. `dart --verbose analyze`), choć parser akceptuje je także po niej.

| Flaga | Forma skrócona | Opis |
|-------|----------------|------|
| `--verbose` | `-v` | Włącza tryb szczegółowy — narzędzie wypisuje dodatkowe informacje. W połączeniu z `help` (`dart help -v <komenda>`) pokazuje **wszystkie** flagi komendy, także te ukryte w zwykłej pomocy. |
| `--version` | — | Wypisuje wersję Dart SDK, kanał wydania, datę zbudowania i platformę, po czym kończy działanie. |
| `--enable-analytics` | — | Trwale włącza wysyłanie anonimowych danych analitycznych o użyciu narzędzia do zespołu Dart. |
| `--disable-analytics` | — | Trwale wyłącza wysyłanie danych analitycznych. |
| `--suppress-analytics` | — | Wyłącza zbieranie danych analitycznych **tylko dla bieżącego wywołania**, nie zmieniając trwałego ustawienia (przydatne w skryptach i CI). |
| `--help` | `-h` | Wyświetla pomoc narzędzia `dart` (lub wybranej komendy) i kończy działanie. |

### Lista komend według kategorii `dart help`

Komenda `dart help` wypisuje dostępne komendy pogrupowane w cztery kategorie. W Dart SDK 3.14:

- **Global** (narzędzia globalne):
  - `install` — instaluje lub aktualizuje globalne narzędzie CLI (moduł 5.3)
  - `installed` — wypisuje zainstalowane globalne narzędzia (moduł 5.3)
  - `uninstall` — usuwa globalne narzędzie (moduł 5.3)
- **Project** (projekt):
  - `build` — buduje aplikację Dart wraz z zasobami kodu (moduł 3.3)
  - `compile` — kompiluje kod Dart do różnych formatów (moduł 3.2)
  - `create` — tworzy nowy projekt z szablonu (moduł 2.1)
  - `pub` — zarządza pakietami i zależnościami (moduły 5.1–5.3)
  - `run` — uruchamia program Dart z pliku lub pakietu (moduł 3.1)
  - `test` — uruchamia testy projektu (moduł 4.4)
- **Source code** (kod źródłowy):
  - `analyze` — statyczna analiza kodu (moduł 4.1)
  - `doc` — generowanie dokumentacji API (moduł 6.1)
  - `fix` — automatyczne poprawki (moduł 4.3)
  - `format` — formatowanie kodu (moduł 4.2)
  - `migrate` — migracja pakietu do nowszej wersji SDK — **nowość w 3.14** (moduł 4.5)
- **Tools** (narzędzia):
  - `devtools` — otwiera pakiet narzędzi DevTools (moduł 6.2)
  - `info` — informacje diagnostyczne o środowisku (moduł 6.2)

> **Uwaga:** zestaw komend zmienia się między wersjami SDK — np. `install`/`installed`/`uninstall` oraz `build` są stosunkowo nowe, a `migrate` pojawiło się dopiero w 3.14. Jeśli używasz innej wersji, sprawdź aktualny układ komendą `dart help`.

### Kody wyjścia — język, którym narzędzia rozmawiają ze skryptami

Każdy proces po zakończeniu zwraca **kod wyjścia** (exit code): `0` oznacza sukces, każda inna wartość — jakiś rodzaj niepowodzenia. Człowiek czyta komunikaty, ale skrypt powłoki czy potok CI patrzy **wyłącznie na kod wyjścia**. Dlatego w tym samouczku przy wielu przykładach podajemy kod wyjścia. Sprawdzisz go po każdej komendzie tak:

```console
$ dart analyze
...
$ echo $?        # bash/zsh; w PowerShell: $LASTEXITCODE
0
```

Narzędzie `dart` stosuje kilka powtarzających się konwencji (zweryfikowane w 3.14):

| Kod | Znaczenie | Przykład |
|-----|-----------|----------|
| `0` | sukces | `dart analyze` bez problemów |
| `1`, `2`, `3` | `dart analyze`: najpoważniejszy znaleziony problem to odpowiednio info / warning / error (o ile osiąga próg — moduł 4.1) | `dart analyze` z ostrzeżeniem → `2` |
| `1` | „coś się zmieniło / coś nie przeszło” | `dart format --set-exit-if-changed`, nieudane testy |
| `64` | błędne użycie komendy (nieznana komenda, brak wymaganej flagi) | `dart nieistnieje`, `dart migrate` bez `--apply`/`--dry-run` |
| `65` | błąd danych wejściowych | `dart test` bez `package:test`, nieudana walidacja `dart pub publish` |
| `73` | nie można utworzyć wyniku | `dart create` do istniejącego katalogu |
| `254` | błąd kompilacji uruchamianego programu | `dart run` pliku z błędem typu |
| `255` | nieobsłużony wyjątek w programie / brak pliku | niespełniony `assert`, `dart run nie_ma_pliku.dart` |

Kody `64`, `65` i `73` pochodzą z uniksowej konwencji `sysexits.h` (`EX_USAGE`, `EX_DATAERR`, `EX_CANTCREAT`) — nie musisz ich pamiętać, ale warto wiedzieć, że nie są przypadkowe.

---

## Przykłady użycia

### Przykład 1: Uruchomienie komendy

Pierwszym argumentem jest nazwa komendy (`analyze`), więc narzędzie wykonuje swoją wbudowaną funkcję — nie uruchamia żadnego programu użytkownika.

```console
$ dart analyze
Analyzing moja_apka...
No issues found!
```

### Przykład 2: Uruchomienie pliku Dart bezpośrednio

Tutaj pierwszym argumentem jest ścieżka do pliku `.dart`, więc narzędzie uruchamia jego funkcję `main()`. Argumenty po nazwie pliku (`Anna`) trafiają do programu.

```dart
// bin/powitanie.dart
void main(List<String> args) {
  print('Witaj, ${args.first}!');
}
```

```console
$ dart bin/powitanie.dart Anna
Witaj, Anna!
```

### Przykład 3: `dart --version`

```console
$ dart --version
Dart SDK version: 3.14.0 (stable) (Wed Nov 4 16:28:39 2026 -0800) on "macos_arm64"
```

Pola do odczytania z wyjścia:

- **Numer wersji SDK** — `3.14.0` (schemat `major.minor.patch`).
- **Kanał wydania** — `stable`; inne kanały to `beta` i `dev` (wersje z sufiksem, np. `3.15.0-123.0.dev`).
- **Data zbudowania SDK** — w nawiasie.
- **Platforma** — `"macos_arm64"`: system operacyjny i architektura, dla których zbudowano SDK (np. `linux_x64`, `windows_x64`).

### Przykład 4: `dart help` oraz `dart help <command>`

```console
$ dart help
A command-line utility for Dart development.

Usage: dart <command|dart-file> [arguments]

Global options:
-v, --verbose               Show additional command output.
    --version               Print the Dart SDK version.
    --enable-analytics      Enable analytics.
    --disable-analytics     Disable analytics.
    --suppress-analytics    Disallow analytics for this `dart *` run without changing the analytics configuration.
-h, --help                  Print this usage information.

Available commands:

Global
  install     Install or upgrade a Dart CLI tool for global use.
  installed   List globally installed Dart CLI tools.
  uninstall   Remove a globally installed Dart CLI tool.

Project
  build       Build a Dart application including code assets.
  compile     Compile Dart to various formats.
  create      Create a new Dart project.
  pub         Work with packages.
  run         Run a Dart program from a file or a local or remote package.
  test        Run tests for a project.

Source code
  analyze     Analyze Dart code in a directory.
  doc         Generate API documentation for Dart projects.
  fix         Apply automated fixes to Dart source code.
  format      Idiomatically format Dart source code.
  migrate     Migrate Dart packages to newer SDK versions.

Tools
  devtools    Open DevTools (optionally connecting to an existing application).
  info        Show diagnostic information about the installed tooling.

Run "dart help <command>" for more information about a command.
See https://dart.dev/tools/dart-tool for detailed documentation.
```

Dodanie nazwy komendy wyświetla jej szczegółową pomoc (to samo da `dart create --help`):

```console
$ dart help create
Create a new Dart project.

Usage: dart create [arguments] <directory>
-h, --help                       Print this usage information.
-t, --template                   The project template to use.

          [cli]                  A command-line application with basic argument parsing.
          [console] (default)    A command-line application.
          [package]              A package containing shared Dart libraries.
          [server-shelf]         A server app using package:shelf.
          [web]                  A web app that uses only core Dart libraries.

    --[no-]pub                   Whether to run 'pub get' after the project has been created.
                                 (defaults to on)
    --force                      Force project generation, even if the target directory already exists.

Run "dart help" to see global options.
```

Jak czytać taką pomoc: `-t, --template` to forma krótka i długa tej samej opcji; zapis `--[no-]pub` oznacza flagę z negacją (`--pub` / `--no-pub`); `(default)` i `(defaults to ...)` wskazują wartość domyślną.

### Przykład 5: ukryte flagi — `dart help -v <komenda>`

Zwykła pomoc pokazuje tylko najczęściej używane opcje. Globalna flaga `-v` odsłania resztę. Porównaj:

```console
$ dart help analyze
...
    --fatal-infos            Treat info level issues as fatal.
    --[no-]fatal-warnings    Treat warning level issues as fatal.
                             (defaults to on)

$ dart help -v analyze
...
    --fatal-infos            Treat info level issues as fatal.
    --[no-]fatal-warnings    Treat warning level issues as fatal.
                             (defaults to on)
    --cache=<path>           Override the location of the analysis cache.
    --[no-]memory            Attempt to print memory usage before exiting. Will only print if format is json.
    --format=<value>         Specifies the format to display errors.

          [default]          The default output format. This format is intended to be user consumable.
                             The format is not specified and can change between releases.
          [json]             A machine readable output in a JSON format.
          [machine]          A machine readable output. ...
...
```

Opcja `--format=json` jest ukryta, a bardzo przydaje się w CI (moduł 4.1). Zapamiętaj ten trik — działa dla każdej komendy (`dart help -v run`, `dart format --help -v` itd.).

---

## Typowe pułapki

- **`--version` po komendzie znaczy co innego.** `dart --version` wypisuje wersję SDK, ale `dart format --version` wypisuje wersję formatera (`3.1.14` — pakiet `dart_style`), a `dart devtools --version` — wersję DevTools. Niektóre komendy w ogóle nie znają tej flagi (`dart create --version` kończy się komunikatem pomocy i kodem `1`). Wersję SDK sprawdzaj zawsze przez `dart --version`.
- **Mylenie `dart plik` z `dart komenda`.** Jeśli plik nazywa się tak jak komenda (np. `test`), `dart test` uruchomi komendę, nie plik. Podawaj pliki z rozszerzeniem: `dart test.dart`.
- **Zgadywanie flag.** Zanim zaczniesz szukać w internecie, uruchom `dart help -v <komenda>` — pomoc wbudowana zawsze odpowiada Twojej wersji SDK.

---

## Podsumowanie

### Kluczowe wnioski

1. Ogólna składnia to `dart <command|dart-file> [arguments]`: nazwa komendy steruje narzędziem, a ścieżka do pliku `.dart` uruchamia funkcję `main()` Twojego programu.
2. Narzędzie ma sześć opcji globalnych: `-v`/`--verbose`, `--version`, `--enable-analytics`, `--disable-analytics`, `--suppress-analytics` oraz `-h`/`--help`.
3. `dart help` grupuje komendy w cztery kategorie: Global, Project, Source code i Tools; w 3.14 doszła komenda `migrate`.
4. `dart help -v <komenda>` pokazuje wszystkie flagi komendy, także ukryte.
5. Kod wyjścia `0` to sukces; skrypty i CI podejmują decyzje wyłącznie na podstawie kodu wyjścia.

---

**Następny moduł:** [Tworzenie projektów — dart create](../02-projekty/01-dart-create.md)
