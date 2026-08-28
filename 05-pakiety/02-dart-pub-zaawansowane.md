---
id: "5.2"
title: "dart pub — zaawansowane podkomendy"
difficulty: "advanced"
section: "05-pakiety"
prerequisites:
  - "dart pub — podstawy zarządzania pakietami"
---

# 5.2 dart pub — zaawansowane podkomendy

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [dart pub — podstawy zarządzania pakietami](01-dart-pub-podstawy.md)
- **Cele nauki:**
  1. Rozpoznawać przeznaczenie zaawansowanych podkomend `dart pub`: `cache`, `publish`, `bump`, `unpack`, `login`, `logout`, `token` i `workspace`.
  2. Rozumieć, czym jest systemowa pamięć podręczna pakietów, i umieć ją naprawiać oraz porządkować.
  3. Sprawdzać pakiet przed publikacją (`dart pub publish --dry-run`) i kontrolować zawartość archiwum (`.pubignore`).
  4. Podnosić wersję pakietu (`dart pub bump`) i przeglądać źródła cudzych pakietów (`dart pub unpack`).
  5. Konfigurować uwierzytelnianie do pub.dev i prywatnych repozytoriów.
  6. Organizować monorepo jako przestrzeń roboczą pub (*workspace*).

> Komendy i wyjście zweryfikowano na **Dart SDK 3.14.0** (macOS). Ścieżki skrócono do `/sciezka/...`.

---

## Sekcja wyjaśniająca — przegląd

| Podkomenda | Do czego służy |
|------------|----------------|
| `cache` | Praca z systemową pamięcią podręczną pakietów: `add`, `repair`, `gc`, `clean`. |
| `publish` | Walidacja i publikacja pakietu na pub.dev (lub innym serwerze). |
| `bump` | Podniesienie numeru wersji w `pubspec.yaml`: `major`, `minor`, `patch`, `breaking`. |
| `unpack` | Pobranie i rozpakowanie pakietu do katalogu `<pakiet>-<wersja>`. |
| `login` / `logout` | Interaktywne logowanie do pub.dev (przez przeglądarkę) i wylogowanie. |
| `token` | Tokeny dla serwerów pakietów, w tym prywatnych: `add`, `list`, `remove`. |
| `workspace` | Praca z przestrzenią roboczą: `list`. |

---

## Sekcja wyjaśniająca — pamięć podręczna (`dart pub cache`)

Pakiety nie są kopiowane do każdego projektu. Pub pobiera je raz do **systemowej pamięci podręcznej** (domyślnie `~/.pub-cache` na macOS i Linuksie, `%LOCALAPPDATA%\Pub\Cache` na Windows; zmienisz to zmienną środowiskową `PUB_CACHE`), a projekty odwołują się do niej przez plik `.dart_tool/package_config.json`. Dzięki temu dziesięć projektów z tym samym pakietem zajmuje miejsce tylko raz.

| Podkomenda | Opis | Ważne flagi |
|------------|------|-------------|
| `add <pakiet>` | Pobiera pakiet do pamięci podręcznej bez dodawania go do projektu. | `--version <ograniczenie>`, `--all` |
| `repair` | Pobiera ponownie pakiety (np. gdy pliki uległy uszkodzeniu). Domyślnie tylko pakiety z `pubspec.lock` bieżącego projektu. | `--all` — wszystkie pakiety w pamięci podręcznej |
| `gc` | Usuwa pakiety nieużywane przez żaden znany projekt. | `--dry-run`, `-f`/`--force` |
| `clean` | Usuwa **całą** zawartość pamięci podręcznej (pyta o potwierdzenie). | `-f`/`--force` |

---

## Sekcja wyjaśniająca — `dart pub publish`

`dart pub publish` wysyła pakiet na pub.dev. Najpierw przeprowadza **walidację**: rozwiązuje zależności, buduje listę plików archiwum i sprawdza wymagania, m.in.:

- obecność pliku `LICENSE`,
- poprawność `pubspec.yaml` (opis, wersja, ograniczenie SDK),
- zalecane elementy, np. pole `homepage` lub `repository`,
- rozmiar archiwum.

Ustalenia dzielą się na **błędy** (blokują publikację) i **potencjalne problemy** (ostrzeżenia).

| Flaga | Opis |
|-------|------|
| `-n`, `--dry-run` | Pełna walidacja **bez wysyłania**. |
| `-f`, `--force` | Publikacja bez pytania o potwierdzenie (jeśli nie ma błędów) — do automatyzacji. |
| `--ignore-warnings` | Ostrzeżenia nie blokują publikacji. |
| `--skip-validation` | Pomija walidację (niezalecane). |

**Publikacja jest nieodwracalna.** Opublikowanej wersji nie da się usunąć z pub.dev — można ją najwyżej oznaczyć jako wycofaną (*retracted*) w ciągu 7 dni albo oznaczyć cały pakiet jako porzucony (*discontinued*). Dlatego zawsze zaczynaj od `--dry-run`.

**Co trafia do archiwum?** Wszystkie pliki pakietu z wyjątkiem ignorowanych przez `.gitignore` oraz plik `.pubignore` (składnia jak `.gitignore`). Jeśli istnieje `.pubignore`, w danym katalogu zastępuje on `.gitignore`. Lista plików w raporcie `--dry-run` to najlepszy sposób, by sprawdzić, czy nie wysyłasz np. plików z hasłami.

---

## Sekcja wyjaśniająca — uwierzytelnianie

- **`dart pub login`** — otwiera logowanie przez przeglądarkę (konto Google) i zapisuje poświadczenia lokalnie. Potrzebne do `dart pub publish` na pub.dev.
- **`dart pub logout`** — usuwa zapisane poświadczenia pub.dev.
- **`dart pub token`** — tokeny dla innych serwerów pakietów (np. firmowego repozytorium). Używane zarówno przy pobieraniu zależności, jak i przy publikacji. Na macOS zapisywane w `~/Library/Application Support/dart/pub-tokens.json`.
  - `dart pub token add <hosted-url>` — dodaje token (pyta o niego na wejściu standardowym),
  - `dart pub token add <hosted-url> --env-var=NAZWA` — zamiast zapisywać token, odczytuje go przy każdym żądaniu ze zmiennej środowiskowej; zalecane w CI, gdzie sekrety przekazuje się przez zmienne,
  - `dart pub token list` — serwery, dla których istnieje token,
  - `dart pub token remove <hosted-url>` — usuwa token.

Zależność z prywatnego serwera deklaruje się w `pubspec.yaml` tak:

```yaml
dependencies:
  firmowy_pakiet:
    hosted: https://pub.mojafirma.pl
    version: ^1.0.0
```

W CI publikację na pub.dev zaleca się realizować przez **automatyczne publikowanie** z GitHub Actions lub Google Cloud (bez przechowywania własnych poświadczeń) — konfiguruje się je w panelu administracyjnym pakietu na pub.dev.

---

## Sekcja wyjaśniająca — przestrzeń robocza (`workspace`)

**Przestrzeń robocza pub** pozwala trzymać w jednym repozytorium wiele powiązanych pakietów, które **współdzielą jedno rozwiązanie zależności**: jeden `pubspec.lock` i jeden `.dart_tool/package_config.json` w katalogu głównym. Rozwiązuje to typowe problemy monorepo: różne wersje tej samej zależności w różnych pakietach, ręczne `dependency_overrides` z `path:` i konieczność uruchamiania `pub get` w każdym katalogu osobno. Analizator w edytorze również ładuje wtedy wszystkie pakiety jako jeden kontekst, co przyspiesza pracę.

Konfiguracja:

- **Pakiet główny** wymienia członków w polu `workspace`:

  ```yaml
  # pubspec.yaml (katalog główny)
  name: moje_monorepo
  environment:
    sdk: ^3.14.0
  workspace:
    - packages/pkg_a
    - packages/pkg_b
  ```

- **Każdy członek** deklaruje `resolution: workspace`:

  ```yaml
  # packages/pkg_b/pubspec.yaml
  name: pkg_b
  environment:
    sdk: ^3.14.0
  resolution: workspace
  dependencies:
    pkg_a: any
    path: ^1.9.0
  ```

Zależność od nazwy innego członka (tu: `pkg_a`) jest rozwiązywana jako pakiet lokalny — **bez `path:` i bez `dependency_overrides`**. Wymagania:

- wszyscy członkowie muszą mieć zgodne ograniczenia SDK, które pozwalają na workspace (wersja języka co najmniej 3.5),
- `dart pub get` uruchomione w **dowolnym** katalogu przestrzeni rozwiązuje zależności dla **całej** przestrzeni,
- członkowie nie mają własnego `pubspec.lock` ani `package_config.json`; ich katalog `.dart_tool/` zawiera tylko plik `pub/workspace_ref.json` ze wskazaniem na katalog główny,
- w `pubspec.lock` blokowane są tylko zależności zewnętrzne — członkowie przestrzeni się tam nie pojawiają.

---

## Przykłady użycia

### Przykład 1 — naprawa i porządkowanie pamięci podręcznej

W katalogu projektu:

```console
$ dart pub cache repair
Reinstalled 50 packages.
```

Bez `--all` ponownie pobierane są tylko pakiety z `pubspec.lock` bieżącego projektu. Poza projektem komenda poprosi o tę flagę:

```console
$ dart pub cache repair
No pubspec.yaml found. Run from a Dart project or use --all to repair all cached packages.
```

`dart pub cache repair --all` naprawia całą pamięć podręczną i ponownie aktywuje globalne narzędzia (moduł 5.3).

Porządkowanie nieużywanych pakietów — najpierw podgląd:

```console
$ dart pub cache gc --dry-run
Found 1 active project:
* /sciezka/pubdemo
No unused cache entries found.
```

Wyczyszczenie całej pamięci podręcznej:

```console
$ dart pub cache clean
This will remove everything inside /Users/<user>/.pub-cache.
You will have to run `dart pub get` again in each project.
Are you sure? (y/N)?
```

Domyślna odpowiedź `N` przerywa operację. Po wyczyszczeniu każdy projekt będzie wymagał ponownego `dart pub get` (i dostępu do sieci).

### Przykład 2 — walidacja, która nie przechodzi

Świeżo utworzony pakiet (`dart create -t package my_pkg`) nie ma pliku `LICENSE`:

```console
$ dart pub publish --dry-run
Resolving dependencies...
Downloading packages...
Got dependencies!
Publishing my_pkg 1.0.0 to https://pub.dev:
├── CHANGELOG.md (<1 KB)
├── README.md (1 KB)
├── analysis_options.yaml (<1 KB)
├── example
│   └── my_pkg_example.dart (<1 KB)
├── lib
│   ├── my_pkg.dart (<1 KB)
│   └── src
│       └── my_pkg_base.dart (<1 KB)
├── pubspec.yaml (<1 KB)
└── test
    └── my_pkg_test.dart (<1 KB)

Total compressed archive size: 1 KB.
Package validation found the following error:
* You must have a LICENSE file in the root directory.
  An open-source license helps ensure people can legally use your code.

Package validation found the following potential issue:
* It's strongly recommended to include a "homepage" or "repository" field in your pubspec.yaml
Sorry, your package is missing a requirement and can't be published yet.
For more information, see: https://dart.dev/tools/pub/cmd/pub-lish.
$ echo $?
65
```

Jeden błąd (brak `LICENSE`) blokuje publikację, a jedno ostrzeżenie (brak `homepage`/`repository`) wymaga uwagi. Kod wyjścia `65` pozwala wykryć problem w CI.

### Przykład 3 — walidacja, która przechodzi

Po dodaniu pliku `LICENSE` i pola `repository: https://github.com/przyklad/my_pkg` w `pubspec.yaml`:

```console
$ dart pub publish --dry-run
Resolving dependencies...
Downloading packages...
Got dependencies!
Publishing my_pkg 1.0.0 to https://pub.dev:
├── CHANGELOG.md (<1 KB)
├── LICENSE (<1 KB)
├── README.md (1 KB)
...
└── test
    └── my_pkg_test.dart (<1 KB)

Total compressed archive size: 2 KB.
The server may enforce additional checks.

Package has 0 warnings.
$ echo $?
0
```

Pakiet przeszedłby walidację, ale dzięki `--dry-run` nadal nie został opublikowany. Komunikat `The server may enforce additional checks.` przypomina, że pub.dev może sprawdzić więcej (np. czy nazwa jest wolna).

### Przykład 4 — `.pubignore`

Plik `notatki.txt` w katalogu pakietu trafiłby do archiwum:

```console
$ dart pub publish --dry-run
...
├── notatki.txt (<1 KB)
...
```

Po utworzeniu pliku `.pubignore` z wierszem `notatki.txt` plik znika z listy. Pamiętaj, że `.pubignore` zastępuje `.gitignore` — jeśli go tworzysz, przepisz do niego także potrzebne reguły z `.gitignore`.

### Przykład 5 — podnoszenie wersji (`dart pub bump`)

```console
$ dart pub bump patch
Updating version from 1.0.0 to 1.0.1.
Diff:
- version: 1.0.0
+ version: 1.0.1

Remember to update `CHANGELOG.md` before publishing.

$ dart pub bump minor
Updating version from 1.0.1 to 1.1.0.
Diff:
- version: 1.0.1
+ version: 1.1.0

Remember to update `CHANGELOG.md` before publishing.
```

`dart pub bump major` daje `1.1.0` → `2.0.0`. `dart pub bump breaking` przechodzi do najbliższej wersji łamiącej zgodność: przed `1.0.0` podnosi minor (`0.1.2` → `0.2.0`), od `1.0.0` — major. Komenda zmienia tylko `pubspec.yaml`; o `CHANGELOG.md` musisz zadbać sam.

### Przykład 6 — przeglądanie źródeł pakietu (`dart pub unpack`)

```console
$ dart pub unpack args
Downloading args 2.7.0 to `./args-2.7.0`...
Resolving dependencies in `./args-2.7.0`...
Downloading packages...
+ _fe_analyzer_shared 111.0.0
...
+ yaml 3.1.4
Changed 50 dependencies in `./args-2.7.0`!
To explore type: cd ./args-2.7.0
To explore the example type: cd ./args-2.7.0/example
```

Pub od razu uruchomił `pub get` w rozpakowanym katalogu, więc testy i przykłady są gotowe do uruchomienia. Konkretna wersja bez rozwiązywania zależności:

```console
$ dart pub unpack args@2.5.0 --no-resolve
Downloading args 2.5.0 to `./args-2.5.0`...
```

Inne flagi: `-o <katalog>` (katalog docelowy), `-f` (nadpisanie istniejącego katalogu). `unpack` to świetny sposób na naukę — możesz czytać i uruchamiać kod popularnych pakietów oraz wprowadzać w nim eksperymentalne zmiany.

### Przykład 7 — przestrzeń robocza

Struktura monorepo z sekcji wyjaśniającej (`pkg_a/lib/pkg_a.dart` zawiera `int podwoj(int x) => x * 2;`):

```text
moje_monorepo/
├── pubspec.yaml
└── packages/
    ├── pkg_a/
    │   ├── pubspec.yaml
    │   └── lib/pkg_a.dart
    └── pkg_b/
        ├── pubspec.yaml
        └── bin/main.dart
```

```console
$ dart pub get
Resolving dependencies...
Downloading packages...
+ path 1.9.1
Changed 1 dependency!

$ dart pub workspace list
Package        Path
moje_monorepo  ./
pkg_a          packages/pkg_a/
pkg_b          packages/pkg_b/
```

Lista obejmuje także pakiet główny. `dart pub get` z wnętrza członka nadal działa na całej przestrzeni:

```console
$ cd packages/pkg_b
$ dart pub get
Resolving dependencies in `/sciezka/moje_monorepo`...
Downloading packages...
Got dependencies in `/sciezka/moje_monorepo`!

$ dart run bin/main.dart
10
```

`bin/main.dart` importuje `package:pkg_a/pkg_a.dart` i wywołuje `podwoj(5)`. Działa, choć `pkg_b` deklaruje tylko `pkg_a: any`, bez `path:`. W całym repozytorium jest jeden `pubspec.lock` (w katalogu głównym), a jedyną zablokowaną w nim zależnością jest zewnętrzny pakiet `path`.

---

## Typowe pułapki

- **Publikacja bez `--dry-run`.** Wersji nie da się usunąć. Zawsze najpierw podgląd.
- **Sekrety w archiwum.** Pliki nieignorowane przez `.gitignore`/`.pubignore` trafiają na pub.dev publicznie. Przejrzyj listę plików w raporcie.
- **Token w repozytorium.** Nie commituj tokenów; w CI używaj `dart pub token add <url> --env-var=...`.
- **`dart pub cache clean` „na wszelki wypadek”.** Najpierw spróbuj `dart pub cache repair` — clean wymusza ponowne pobranie wszystkiego.
- **Członek workspace bez `resolution: workspace`.** `dart pub get` kończy się błędem (kod `1`): `packages/pkg_a/pubspec.yaml is included in the workspace from ./pubspec.yaml, but does not have 'resolution: workspace'.` Każdy pakiet z listy `workspace` musi mieć to pole.

---

## Podsumowanie

### Kluczowe wnioski

1. Pakiety są przechowywane raz w systemowej pamięci podręcznej (`PUB_CACHE`); `dart pub cache repair` naprawia pakiety bieżącego projektu (`--all` — wszystkie), `gc` usuwa nieużywane, `clean` usuwa wszystko.
2. `dart pub publish --dry-run` przeprowadza pełną walidację bez wysyłania; błędy (np. brak `LICENSE`) blokują publikację i dają kod `65`. Publikacja jest nieodwracalna.
3. Zawartość archiwum kontroluje `.gitignore` lub `.pubignore`.
4. `dart pub bump <major|minor|patch|breaking>` zmienia wersję w `pubspec.yaml`, a `dart pub unpack` pobiera źródła pakietu do katalogu `<pakiet>-<wersja>`.
5. `login`/`logout` obsługują pub.dev, a `token` — inne (także prywatne) serwery; w CI tokeny przekazuj przez `--env-var`.
6. Przestrzeń robocza (`workspace` w pakiecie głównym, `resolution: workspace` w członkach) daje monorepo jeden `pubspec.lock` i lokalne rozwiązywanie zależności między członkami.

---

**Następny moduł:** [Globalne narzędzia — dart pub global, install, installed, uninstall](03-globalne-narzedzia.md)
**Poprzedni moduł:** [dart pub — podstawy zarządzania pakietami](01-dart-pub-podstawy.md)
