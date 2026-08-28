---
id: "3.3"
title: "Budowanie aplikacji — dart build"
difficulty: "intermediate"
section: "03-uruchamianie-kompilacja"
prerequisites:
  - "Tworzenie projektów — dart create"
  - "dart compile — kompilacja do różnych formatów"
---

# 3.3 Budowanie aplikacji — dart build

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Tworzenie projektów — dart create](../02-projekty/01-dart-create.md), [dart compile — kompilacja do różnych formatów](02-dart-compile.md)
- **Cele nauki:**
  1. Zrozumieć przeznaczenie komendy `dart build` i jej składnię z podkomendami.
  2. Wyjaśnić pojęcia „zasobów kodu” (*code assets*) i „haków budowania” (*build hooks*).
  3. Użyć `dart build cli` do zbudowania paczki aplikacji CLI i wskazać lokalizację wyniku.
  4. Rozróżnić `dart build` od `dart compile` i dobrać komendę do scenariusza.

> Komendy i wyjście zweryfikowano na **Dart SDK 3.14.0** (macOS arm64). W 3.14 `dart build` ma jedną podkomendę: `cli`.

---

## Sekcja wyjaśniająca

`dart build` służy do **zbudowania aplikacji Dart wraz z zasobami kodu**. W odróżnieniu od `dart compile exe`, który tworzy jeden plik, wynikiem jest **paczka** (*bundle*): katalog z plikiem wykonywalnym i dodatkowymi plikami potrzebnymi w czasie działania.

**Składnia:**

```console
dart build <subcommand> [arguments]
```

Komenda sama w sobie nic nie buduje — wymaga podkomendy określającej rodzaj aplikacji.

### Zasoby kodu i haki budowania

Wiele pakietów Dart korzysta z bibliotek napisanych w C, C++ czy Ruście (np. bazy danych, kodeki, kryptografia), wywołując je przez **FFI** (*foreign function interface*). Taka biblioteka musi zostać skompilowana na konkretną platformę (`.so` na Linuksie, `.dylib` na macOS, `.dll` na Windows) i dostarczona razem z programem. To właśnie **zasoby kodu** (*code assets*).

Skąd `dart build` wie, co zbudować? Pakiet może zawierać plik **`hook/build.dart`** — tzw. **hak budowania** (*build hook*). To zwykły program Dart, który `dart build` uruchamia przed kompilacją: hak kompiluje kod natywny (lub pobiera gotową bibliotekę) i zgłasza powstałe pliki jako zasoby kodu. `dart build` uruchamia haki wszystkich zależności, a wyniki umieszcza w paczce. Dzięki temu użytkownik pakietu nie musi ręcznie instalować ani kompilować biblioteki natywnej.

`dart compile exe` nie uruchamia haków budowania i nie potrafi dołączyć zasobów kodu — dlatego dla aplikacji, których zależności używają kodu natywnego, właściwym narzędziem jest `dart build`.

### Podkomenda `cli`

`dart build cli` buduje aplikację z interfejsem wiersza poleceń. Wynik ma strukturę:

```
bundle/
  bin/
    <plik_wykonywalny>       # program skompilowany AOT
  lib/
    <biblioteki dynamiczne>  # zasoby kodu (puste, jeśli aplikacja ich nie ma)
```

Domyślna lokalizacja to `build/cli/<system>_<architektura>/bundle/`, np. `build/cli/macos_arm64/bundle/`.

| Flaga | Forma skrócona | Opis | Wartość domyślna |
|-------|----------------|------|------------------|
| `--output=<ścieżka>` | `-o` | Zapisuje paczkę do `<ścieżka>/bundle/`. | `build/cli/<platforma>/` |
| `--target=<plik>` | `-t` | Plik punktu wejścia. Wymagany, gdy w `bin/` jest więcej niż jeden plik `.dart`. | jedyny plik w `bin/` |
| `--target-os`, `--target-arch` | — | Budowanie na inną platformę (jak w `dart compile`, cele linuksowe). | platforma bieżąca |
| `--enable-asserts` | — | Wkompilowuje asercje. | wyłączone |
| `--verbosity=<poziom>` | — | Szczegółowość komunikatów kompilacji. | `all` |

Plik wykonywalny nazywa się tak jak plik punktu wejścia (bez `.dart` i — inaczej niż w `dart compile exe` — bez dopisanego `.exe` na systemach uniksowych).

### `dart build` a `dart compile` — kiedy której użyć?

| | `dart compile exe` | `dart build cli` |
|---|---|---|
| Wynik | jeden plik | katalog `bundle/` z `bin/` i `lib/` |
| Haki budowania / zasoby kodu | nie | tak |
| Inne formaty (JS, Wasm, kernel, snapshoty) | tak | nie |
| Typowy scenariusz | proste narzędzie, skopiowanie jednego pliku do `/usr/local/bin` | aplikacja z zależnościami natywnymi, dystrybucja jako archiwum katalogu |

Zasada praktyczna: jeśli żadna zależność nie ma `hook/build.dart`, wynik obu komend jest w praktyce taki sam (katalog `lib/` będzie pusty). Gdy pojawi się zależność z kodem natywnym, `dart build cli` to jedyna z tych dwóch komend, która da działający program. To także `dart build` wykorzystuje `dart install` (moduł 5.3) do instalowania narzędzi.

---

## Przykłady użycia

### Przykład 1 — budowanie aplikacji CLI

Projekt utworzony poleceniem `dart create -t cli witaj_cli`:

```console
$ cd witaj_cli
$ dart build cli
Compiling witaj_cli...
Generating snapshot for witaj_cli...
Generated: /sciezka/witaj_cli/build/cli/macos_arm64/bundle/bin/witaj_cli
$ ./build/cli/macos_arm64/bundle/bin/witaj_cli --version
witaj_cli version: 0.0.1
```

Zawartość katalogu `build/`:

```text
build/cli/macos_arm64/bundle/
├── bin/
│   └── witaj_cli
└── lib/              # pusty — aplikacja nie ma zasobów kodu
```

### Przykład 2 — własny katalog wyjściowy

```console
$ dart build cli -o dist
...
Generated: /sciezka/witaj_cli/dist/bundle/bin/witaj_cli
```

Zwróć uwagę, że `-o dist` tworzy `dist/bundle/`, a nie umieszcza plików bezpośrednio w `dist/`.

### Przykład 3 — wiele plików w `bin/`

```console
$ ls bin
drugi.dart  witaj_cli.dart
$ dart build cli
There are multiple possible targets in the `bin/` directory, and the target wasn't specified.
$ echo $?
255
$ dart build cli -t bin/drugi.dart
...
Generated: /sciezka/witaj_cli/build/cli/macos_arm64/bundle/bin/drugi
```

Po tym poleceniu w `bundle/bin/` jest tylko `drugi` — wcześniej zbudowany `witaj_cli` został usunięty, bo `dart build` czyści katalog paczki przed budowaniem.

### Przykład 4 — paczka dla serwera z Linuksem

```console
$ dart build cli --target-os=linux --target-arch=x64
...
Generated: /sciezka/witaj_cli/build/cli/linux_x64/bundle/bin/witaj_cli
```

Paczki dla różnych platform trafiają do osobnych podkatalogów (`macos_arm64`, `linux_x64`), więc się nie nadpisują.

---

## Typowe pułapki

- **Kopiowanie samego pliku z `bundle/bin/`.** Jeśli aplikacja ma zasoby kodu, plik wykonywalny szuka bibliotek w sąsiednim `bundle/lib/`. Dystrybuuj **cały katalog `bundle/`** (np. jako archiwum `.tar.gz`).
- **`dart build` czyści katalog `bundle/`.** Przed każdym budowaniem zawartość `bundle/` jest usuwana. Własne pliki zostawione w tym katalogu znikną, a zbudowanie drugiego programu (`-t bin/drugi.dart`) usunie pierwszy. Kilka programów buduj do osobnych katalogów (`-o`).
- **Commitowanie katalogu `build/`.** To artefakty budowania, ale `.gitignore` wygenerowany przez `dart create` zawiera tylko `.dart_tool/` — dopisz do niego `build/` samodzielnie.
- **Szukanie `dart build web`.** W 3.14 jedyną podkomendą jest `cli`; aplikacje webowe kompiluje się przez `dart compile js`/`wasm` lub narzędzie `webdev`.

---

## Podsumowanie

### Kluczowe wnioski

1. `dart build <subcommand>` buduje aplikację wraz z **zasobami kodu** — bibliotekami natywnymi tworzonymi przez **haki budowania** (`hook/build.dart`) zależności.
2. `dart build cli` tworzy paczkę `bundle/` (plik wykonywalny w `bin/`, zasoby kodu w `lib/`), domyślnie w `build/cli/<system>_<architektura>/bundle/`.
3. Przy kilku plikach w `bin/` punkt wejścia wskazuje się flagą `-t`.
4. `dart compile exe` wystarczy dla programów bez kodu natywnego; gdy zależności używają FFI z bibliotekami natywnymi, potrzebny jest `dart build cli`.

---

**Następny moduł:** [dart analyze — analiza statyczna kodu](../04-jakosc-kodu/01-dart-analyze.md)
**Poprzedni moduł:** [dart compile — kompilacja do różnych formatów](02-dart-compile.md)
