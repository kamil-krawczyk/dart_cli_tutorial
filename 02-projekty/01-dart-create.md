---
id: "2.1"
title: "Tworzenie projektów — dart create"
difficulty: "beginner"
section: "02-projekty"
prerequisites:
  - "Wprowadzenie i opcje globalne"
---

# 2.1 Tworzenie projektów — dart create

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [Wprowadzenie i opcje globalne](../01-wprowadzenie/01-wprowadzenie-opcje-globalne.md)
- **Cele nauki:**
  1. Zrozumieć przeznaczenie komendy `dart create`, jej składnię oraz strukturę generowanego projektu.
  2. Wiedzieć, do czego służy każdy wygenerowany plik i jak `bin/`, `lib/` i `test/` współpracują ze sobą.
  3. Stosować opcje `-t`/`--template`, `--[no-]pub` oraz `--force` i znać ich wartości domyślne.
  4. Rozróżniać pięć szablonów (`console`, `cli`, `package`, `server-shelf`, `web`) i wybierać właściwy.
  5. Przewidzieć zachowanie `dart create` przy próbie utworzenia projektu w istniejącym katalogu.

> Komendy i wyjście zweryfikowano na **Dart SDK 3.14.0** (macOS arm64). Liczba pobieranych zależności i ich wersje zmieniają się w czasie, więc u Ciebie mogą być inne.

---

## Sekcja wyjaśniająca

Komenda `dart create` **tworzy nowy projekt Dart w oparciu o wybrany szablon**. Zamiast ręcznie zakładać katalogi i pisać od zera `pubspec.yaml`, otrzymujesz poprawnie skonfigurowany szkielet z przykładowym kodem, testem i konfiguracją analizatora.

**Składnia:**

```console
dart create [arguments] <directory>
```

Ostatni argument (`<directory>`) to nazwa katalogu, który zostanie utworzony. Z niej wyprowadzana jest **nazwa pakietu** (pole `name` w `pubspec.yaml`), która musi być poprawnym identyfikatorem Dart w konwencji `snake_case`. `dart create` sam ją normalizuje — `dart create MojaApka` i `dart create moja-apka` utworzą katalogi o podanych nazwach, ale pakiet nazwie się `moja_apka`. Nazwy, których nie da się zamienić na identyfikator (np. `123abc`, słowo kluczowe `class`), są odrzucane komunikatem `"123abc" is not a valid Dart project name.`

### Struktura generowanego projektu i rola każdego pliku

Dla domyślnego szablonu `console`:

```
moja_apka/
├── pubspec.yaml              # manifest pakietu: nazwa, wersja, wymagany SDK, zależności
├── pubspec.lock              # (po pub get) dokładne wersje zależności — moduł 5.1
├── analysis_options.yaml     # konfiguracja analizatora i lintów — moduł 4.1
├── CHANGELOG.md              # historia zmian (ważna przy publikacji pakietu)
├── README.md
├── .gitignore                # ignoruje .dart_tool/ (build/ warto dopisać samodzielnie)
├── .dart_tool/               # (po pub get) pliki robocze narzędzi — nie commitujemy
├── bin/
│   └── moja_apka.dart        # punkt wejścia: funkcja main()
├── lib/
│   └── moja_apka.dart        # kod biblioteczny — logika programu
└── test/
    └── moja_apka_test.dart   # test jednostkowy logiki z lib/
```

Wygenerowany kod pokazuje ważny wzorzec architektoniczny — **cienki `bin/`, gruby `lib/`**:

```dart
// lib/moja_apka.dart — logika, którą da się przetestować
int calculate() {
  return 6 * 7;
}
```

```dart
// bin/moja_apka.dart — tylko „klej”: wywołuje logikę z lib/
import 'package:moja_apka/moja_apka.dart' as moja_apka;

void main(List<String> arguments) {
  print('Hello world: ${moja_apka.calculate()}!');
}
```

```dart
// test/moja_apka_test.dart — test importuje lib/, nie bin/
import 'package:moja_apka/moja_apka.dart';
import 'package:test/test.dart';

void main() {
  test('calculate', () {
    expect(calculate(), 42);
  });
}
```

Zwróć uwagę na import `package:moja_apka/...`: pliki z `lib/` są dostępne pod nazwą pakietu, a pliki z `bin/` i `test/` — nie. Dlatego logikę umieszcza się w `lib/`: wtedy mogą z niej korzystać zarówno `bin/`, jak i testy.

A tak wygląda wygenerowany `pubspec.yaml` (bez komentarzy):

```yaml
name: moja_apka
description: A sample command-line application.
version: 1.0.0

environment:
  sdk: ^3.14.0          # projekt wymaga Darta >=3.14.0 <4.0.0

dependencies:
  path: ^1.9.0          # zależność potrzebna w czasie działania

dev_dependencies:
  lints: ^6.0.0         # zestaw reguł lintera (używany w analysis_options.yaml)
  test: ^1.25.6         # framework testów (dart test — moduł 4.4)
```

Ograniczenie `sdk: ^3.14.0` jest ustawiane na wersję SDK, którą tworzysz projekt. Wpływa ono nie tylko na to, kto może użyć pakietu, ale też na **wersję języka** (language version), w której analizowany jest kod — do tego wrócimy przy `dart migrate` (moduł 4.5).

### Tabela flag

| Flaga | Forma skrócona | Opis | Wartość domyślna |
|-------|----------------|------|------------------|
| `--template` | `-t` | Wybiera szablon projektu (`console`, `cli`, `package`, `server-shelf`, `web`). | `console` |
| `--[no-]pub` | — | Czy po utworzeniu projektu uruchomić `pub get` (pobranie zależności); `--no-pub` pomija ten krok, np. gdy pracujesz offline. | włączona |
| `--force` | — | Wymusza wygenerowanie projektu, nawet gdy katalog docelowy już istnieje. | wyłączona |

### Dostępne szablony projektu

| Szablon | Do czego | Co generuje (pliki Dart) | Zależności |
|---------|----------|---------------------------|------------|
| `console` (domyślny) | prosty program konsolowy | `bin/`, `lib/`, `test/` | `path`; dev: `lints`, `test` |
| `cli` | narzędzie CLI z parsowaniem flag | tylko `bin/<nazwa>.dart` (bez `lib/` i `test/`) | `args`; dev: `lints`, `test` |
| `package` | biblioteka do współdzielenia/publikacji | `lib/<nazwa>.dart`, `lib/src/<nazwa>_base.dart`, `example/`, `test/` | dev: `lints`, `test` |
| `server-shelf` | serwer HTTP | `bin/server.dart`, `test/server_test.dart` oraz `Dockerfile` i `.dockerignore` | `shelf`, `shelf_router`; dev: `http`, `lints`, `test` |
| `web` | aplikacja w przeglądarce | `web/index.html`, `web/main.dart`, `web/styles.css` | `web`; dev: `build_runner`, `build_web_compilers`, `lints` |

Szablon `cli` jest ciekawy edukacyjnie: zawiera gotowy przykład użycia pakietu `args` (`ArgParser` z flagami `--help`, `--verbose`, `--version`) — dobry punkt startowy dla własnego narzędzia. Mimo braku katalogu `test/` ma już `test` w `dev_dependencies`, więc wystarczy dodać pliki testów.

W szablonie `package` widać konwencję `lib/src/`: wszystko w `lib/src/` jest **prywatną implementacją**, a publiczne API wystawia plik `lib/<nazwa>.dart` za pomocą `export 'src/...';`.

### Zachowanie przy istniejącym katalogu i flaga `--force`

- **Bez `--force`:** gdy katalog `<directory>` już istnieje (nawet pusty), `dart create` odmawia działania, wypisuje błąd z **pełną ścieżką** katalogu i kończy się kodem wyjścia `73`. Istniejąca zawartość nie jest modyfikowana.
- **Z `--force`:** generacja przebiega mimo to — pliki szablonu są zapisywane w istniejącym katalogu, **nadpisując** pliki o tych samych nazwach. Pozostałe pliki zostają nietknięte.

---

## Przykłady użycia

### Przykład 1: Utworzenie projektu z domyślnego szablonu

```console
$ dart create moja_apka
Creating moja_apka using template console...

  .gitignore
  analysis_options.yaml
  CHANGELOG.md
  pubspec.yaml
  README.md
  bin/moja_apka.dart
  lib/moja_apka.dart
  test/moja_apka_test.dart

Running pub get...
  Resolving dependencies...
  Downloading packages...
  Changed 50 dependencies!

Created project moja_apka in moja_apka! In order to get started, run the following commands:

  cd moja_apka
  dart run
```

Skąd 50 zależności, skoro `pubspec.yaml` wymienia tylko trzy? To **zależności przechodnie** — `test` potrzebuje wielu innych pakietów, a te kolejnych. Liczba zależy od aktualnych wersji pakietów.

Sprawdźmy, czy projekt działa:

```console
$ cd moja_apka
$ dart run
Hello world: 42!
```

`dart run` bez argumentów uruchamia plik `bin/<nazwa_pakietu>.dart` (moduł 3.1).

### Przykład 2: Szablon `cli` bez pobierania zależności

```console
$ dart create -t cli --no-pub moje_narzedzie
Creating moje_narzedzie using template cli...

  .gitignore
  analysis_options.yaml
  CHANGELOG.md
  pubspec.yaml
  README.md
  bin/moje_narzedzie.dart

Created project moje_narzedzie in moje_narzedzie! In order to get started, run the following commands:

  cd moje_narzedzie
  dart run bin/moje_narzedzie.dart
```

Brak sekcji „Running pub get...” to efekt `--no-pub`. Przed pierwszym uruchomieniem trzeba więc wykonać `dart pub get` (choć `dart run` zrobi to automatycznie, jeśli wykryje brak zależności).

### Przykład 3: Konflikt istniejącego katalogu i flaga `--force`

```console
$ dart create moja_apka
Directory '/sciezka/do/biezacego/katalogu/moja_apka' already exists (use '--force' to force project generation).
$ echo $?
73

$ dart create --force moja_apka
Creating moja_apka using template console...
  ...
Created project moja_apka in moja_apka! ...
```

---

## Typowe pułapki

- **Rozjazd nazwy katalogu i pakietu.** Po `dart create MojaApka` katalog nazywa się `MojaApka`, ale importujesz `package:moja_apka/...`, a plik wejścia to `bin/moja_apka.dart`. Żeby uniknąć zamieszania, od razu nazywaj katalog w `snake_case`.
- **`--force` w katalogu z Twoim kodem.** `--force` nadpisze m.in. `pubspec.yaml`, `README.md` i `bin/<nazwa>.dart` bez pytania. Przed użyciem upewnij się, że masz commit w gicie.
- **Logika w `bin/`.** Kod umieszczony w `bin/` jest trudny do przetestowania, bo test nie może go zaimportować przez `package:`. Trzymaj w `bin/` tylko parsowanie argumentów i wywołanie funkcji z `lib/`.

---

## Podsumowanie

### Kluczowe wnioski

1. `dart create [arguments] <directory>` generuje szkielet projektu; z nazwy katalogu wyprowadzana jest nazwa pakietu (normalizowana do `snake_case`).
2. Wzorzec „cienki `bin/`, gruby `lib/`”: logika w `lib/` jest dostępna przez `package:<nazwa>/...` dla `bin/` i testów.
3. Szablon wybiera się flagą `-t`/`--template` (domyślnie `console`); `--pub` (domyślnie włączona) uruchamia `pub get`.
4. Istniejący katalog powoduje odmowę z kodem `73`; `--force` generuje projekt mimo to, nadpisując pliki szablonu.

---

**Następny moduł:** [dart run — uruchamianie programów](../03-uruchamianie-kompilacja/01-dart-run.md)
**Poprzedni moduł:** [Wprowadzenie i opcje globalne](../01-wprowadzenie/01-wprowadzenie-opcje-globalne.md)
