---
id: "5.1"
title: "dart pub — podstawy zarządzania pakietami"
difficulty: "intermediate"
section: "05-pakiety"
prerequisites:
  - "Tworzenie projektów — dart create"
---

# 5.1 dart pub — podstawy zarządzania pakietami

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Tworzenie projektów — dart create](../02-projekty/01-dart-create.md)
- **Cele nauki:**
  1. Zrozumieć składnię `dart pub <subcommand>`, wspólne opcje oraz role plików `pubspec.yaml` i `pubspec.lock`.
  2. Czytać ograniczenia wersji (`^1.6.0`, `>=1.2.0 <2.0.0`, `any`) i rozumieć wersjonowanie semantyczne.
  3. Znać podkomendy `get`, `add`, `remove`, `upgrade`, `downgrade`, `outdated`, `deps` i wiedzieć, który plik każda z nich zmienia.
  4. Rozumieć zależności bezpośrednie i przechodnie oraz odczytywać raport `dart pub outdated`.
  5. Stosować `--enforce-lockfile`, `--major-versions` i `--dry-run` w codziennej pracy i w CI.

> Komendy i wyjście zweryfikowano na **Dart SDK 3.14.0**. Numery wersji pakietów z pub.dev zmieniają się w czasie — u Ciebie mogą być nowsze.

---

## Sekcja wyjaśniająca

`dart pub` zarządza **zależnościami** projektu — pakietami pobieranymi domyślnie z [pub.dev](https://pub.dev).

**Składnia:**

```console
dart pub <subcommand> [arguments]
```

### Wspólne opcje

| Flaga | Forma skrócona | Opis | Wartość domyślna |
|-------|----------------|------|------------------|
| `--verbose` | `-v` | Szczegółowe logowanie (przydatne przy problemach z siecią lub rozwiązywaniem zależności). | wyłączone |
| `--[no-]color` | — | Kolorowanie wyjścia. | kolor w terminalu, bez koloru w pozostałych przypadkach |
| `--directory=<dir>` | `-C` | Uruchamia podkomendę w podanym katalogu, np. `dart pub -C packages/core get`. | `.` |

### Wersjonowanie semantyczne i ograniczenia wersji

Pakiety Dart używają **wersjonowania semantycznego** `MAJOR.MINOR.PATCH`:

- **PATCH** (1.6.0 → 1.6.1) — poprawki błędów, bez zmian API;
- **MINOR** (1.6.0 → 1.7.0) — nowe funkcje, zgodne wstecz;
- **MAJOR** (1.6.0 → 2.0.0) — zmiany łamiące zgodność.

Dla wersji `0.x` przesunięte jest o jeden poziom: zmiana `0.4` → `0.5` traktowana jest jak łamiąca.

W `pubspec.yaml` nie podajesz zwykle konkretnej wersji, lecz **ograniczenie**:

| Zapis | Znaczenie | Uwagi |
|-------|-----------|-------|
| `^1.6.0` | `>=1.6.0 <2.0.0` | zalecany — „zgodne z 1.6.0” |
| `^0.4.2` | `>=0.4.2 <0.5.0` | dla 0.x caret blokuje minor (także dla `0.0.x`: `^0.0.3` = `>=0.0.3 <0.1.0`) |
| `'>=1.2.0 <3.0.0'` | jawny zakres | w cudzysłowie, bo `>` ma znaczenie w YAML |
| `1.1.0` | dokładnie 1.1.0 | przypinanie — utrudnia aktualizacje |
| `any` | dowolna wersja | unikaj w publikowanych pakietach |

### `pubspec.yaml` a `pubspec.lock`

- **`pubspec.yaml`** — edytujesz Ty (bezpośrednio lub przez `dart pub add`). Mówi, **czego chcesz**: ograniczenia wersji zależności bezpośrednich.
- **`pubspec.lock`** — generuje `pub`. Zapisuje, **co dokładnie wybrano**: konkretne wersje (i skróty zawartości) wszystkich pakietów, także przechodnich. Nie edytuje się go ręcznie.

Dzięki `pubspec.lock` każdy członek zespołu i serwer CI dostaje te same wersje. W aplikacjach (narzędzia CLI, serwery) **commituj `pubspec.lock`** do repozytorium.

### Zależności bezpośrednie i przechodnie

Gdy dodajesz `http`, dostajesz też pakiety, których potrzebuje `http` (`async`, `http_parser`, `meta`…), a także pakiety potrzebne tamtym. Te drugie to **zależności przechodnie** (*transitive*). Pub rozwiązuje cały graf tak, by każdy pakiet występował w **jednej** wersji spełniającej wszystkie ograniczenia — jeśli to niemożliwe, zgłasza konflikt wersji.

### Podkomendy i pliki, które zmieniają

| Podkomenda | Opis | `pubspec.yaml` | `pubspec.lock` |
|------------|------|----------------|----------------|
| `get` | Pobiera zależności; respektuje istniejący `pubspec.lock`. | — | tworzy lub uzupełnia, gdy brakuje lub jest nieaktualny |
| `add` | Dodaje zależności z domyślnym ograniczeniem i je rozwiązuje. | ✔ | ✔ |
| `remove` | Usuwa zależności i rozwiązuje pozostałe. | ✔ | ✔ |
| `upgrade` | Podnosi wersje do najnowszych **mieszczących się w ograniczeniach**. | — (chyba że `--major-versions` / `--tighten`) | ✔ |
| `downgrade` | Obniża wersje do najstarszych dozwolonych (do testowania dolnych granic). | — | ✔ |
| `outdated` | Raportuje dostępne nowsze wersje. | — | — |
| `deps` | Wypisuje graf zależności. | — | — |

Różnica `get` vs `upgrade` jest kluczowa: `get` zostawia wersje zapisane w `pubspec.lock`, a `upgrade` celowo szuka nowszych. W codziennej pracy i w CI używaj `get`; `upgrade` uruchamiaj świadomie.

### Przydatne flagi

| Flaga | Podkomendy | Opis |
|-------|------------|------|
| `--dry-run` (`-n`) | `get`, `add`, `upgrade`, `downgrade` | Pokazuje, co by się zmieniło, bez zmieniania plików. |
| `--enforce-lockfile` | `get` | Kończy się błędem, jeśli `pubspec.lock` nie odpowiada `pubspec.yaml` lub skróty pobranych pakietów się nie zgadzają. Do CI i wdrożeń produkcyjnych. |
| `--offline` | `get`, `add`, `upgrade` | Używa tylko pakietów z pamięci podręcznej. |
| `--major-versions` | `upgrade` | Podnosi zależności do najnowszych wersji **także łamiących zgodność** i aktualizuje ograniczenia w `pubspec.yaml`. |
| `--tighten` | `upgrade` | Podnosi dolne granice ograniczeń w `pubspec.yaml` do rozwiązanych wersji. |
| `-s tree\|list\|compact` | `deps` | Styl wyświetlania grafu; `--no-dev` pomija zależności deweloperskie. |

---

## Przykłady użycia

Przykłady zaczynają się od minimalnego projektu:

```yaml
# pubspec.yaml
name: pubdemo
environment:
  sdk: ^3.14.0
```

### Przykład 1 — `dart pub add`: zależność z pub.dev

```console
$ dart pub add http
Resolving dependencies...
Downloading packages...
+ async 2.13.1
+ collection 1.19.1
+ http 1.6.0
+ http_parser 4.1.2
+ meta 1.19.0
+ path 1.9.1
+ source_span 1.10.2
+ string_scanner 1.4.1
+ term_glyph 1.2.2
+ typed_data 1.4.0
+ web 1.1.2
Changed 11 dependencies!
```

Dodaliśmy jeden pakiet, a zmieniło się 11 — `+` oznacza każdy nowy pakiet w `pubspec.lock`, w tym zależności przechodnie `http`. Do `pubspec.yaml` trafił tylko wpis `http: ^1.6.0` (ograniczenie wyprowadzone z najnowszej wersji).

### Przykład 2 — ograniczenie wersji (`@`)

```console
$ dart pub add 'args@^2.4.0'
Resolving dependencies...
Downloading packages...
+ args 2.7.0
Changed 1 dependency!
```

W `pubspec.yaml` zapisano `args: ^2.4.0`, a wybrano 2.7.0 — najnowszą wersję mieszczącą się w ograniczeniu. Deskryptor po `@` pozwala też wskazać inne źródło: `dart pub add 'moj_pakiet@{path: ../moj_pakiet}'`, `dart pub add 'foo@{git: https://github.com/foo/foo}'`.

### Przykład 3 — zależność deweloperska (`dev:`)

```console
$ dart pub add dev:test
Resolving dependencies...
Downloading packages...
+ _fe_analyzer_shared 111.0.0
+ analyzer 14.7.0
...
+ yaml 3.1.4
Changed 48 dependencies!
```

Prefiks `dev:` umieszcza pakiet w `dev_dependencies` — potrzebny tylko podczas rozwoju (testy, linty, generatory kodu). Zależności deweloperskie nie są pobierane przez użytkowników Twojego pakietu. Kilka pakietów naraz: `dart pub add http dev:test`.

### Przykład 4 — `dart pub get`

```console
$ dart pub get
Resolving dependencies...
Downloading packages...
Got dependencies!
```

### Przykład 5 — `upgrade` w granicach ograniczeń

Załóżmy, że `pubspec.yaml` przypina `http: 1.1.0`:

```console
$ dart pub upgrade
Resolving dependencies...
Downloading packages...
  http 1.1.0 (1.6.0 available)
No dependencies changed.
1 package has newer versions incompatible with dependency constraints.
Try `dart pub outdated` for more information.
```

`upgrade` nie wyjdzie poza ograniczenie z `pubspec.yaml`. Zapis `(1.6.0 available)` informuje, że nowsza wersja istnieje, ale nie spełnia ograniczenia.

### Przykład 6 — `dart pub outdated`

```console
$ dart pub outdated
Showing outdated packages.
[*] indicates versions that are not the latest available.

Package Name  Current  Upgradable  Resolvable  Latest

direct dependencies:
http          *1.1.0   *1.1.0      1.6.0       1.6.0

dev_dependencies: all up-to-date.

1 dependency is constrained to a version that is older than a resolvable version.
To update it, edit pubspec.yaml, or run `dart pub upgrade --major-versions`.
```

Cztery kolumny:

- **Current** — wersja w `pubspec.lock`;
- **Upgradable** — najwyższa osiągalna przez `dart pub upgrade` bez zmiany `pubspec.yaml`;
- **Resolvable** — najwyższa osiągalna po poluzowaniu ograniczenia (przy zgodności z resztą grafu);
- **Latest** — najnowsza opublikowana wersja.

Gdy **Upgradable < Resolvable**, blokuje Cię Twoje własne ograniczenie. Gdy **Resolvable < Latest**, blokuje Cię inna zależność, która nie obsługuje jeszcze najnowszej wersji.

### Przykład 7 — podgląd `--major-versions`

```console
$ dart pub upgrade --major-versions --dry-run

Would change 1 constraint in pubspec.yaml:
  http: 1.1.0 -> ^1.6.0
Resolving dependencies...
Downloading packages...
> http 1.6.0 (was 1.1.0)
Would change 1 dependency.
```

`>` oznacza podniesienie wersji (`<` — obniżenie, `+` — nowy pakiet, `-` — usunięty). Bez `--dry-run` zmiana zostanie zapisana w obu plikach.

### Przykład 8 — `dart pub deps`

```console
$ dart pub deps --no-dev
Dart SDK 3.14.0
pubdemo 0.0.0
├── args 2.7.0
└── http 1.1.0
    ├── async 2.13.1
    │   ├── collection 1.19.1
    │   └── meta...
    ├── http_parser 4.1.2
    │   ├── collection...
    │   ├── source_span 1.10.2
    │   │   ├── collection...
    │   │   ├── path 1.9.1
    │   │   └── term_glyph 1.2.2
    │   ├── string_scanner 1.4.1
    │   │   └── source_span...
    │   └── typed_data 1.4.0
    │       └── collection...
    └── meta 1.19.0
```

`...` oznacza pakiet już rozwinięty wcześniej w drzewie. To najszybszy sposób, by odpowiedzieć na pytanie „skąd w moim projekcie wziął się pakiet X?”. Jeśli Dart pochodzi z instalacji Fluttera, nad drzewem pojawi się też wiersz z wersją Flutter SDK.

---

## Typowe pułapki

- **`dart pub upgrade` w CI.** CI powinno testować wersje z `pubspec.lock` (`dart pub get`, najlepiej z `--enforce-lockfile`), a nie losowo nowsze.
- **Przypinanie dokładnych wersji.** `http: 1.1.0` blokuje nawet poprawki bezpieczeństwa. Używaj `^`.
- **Ręczna edycja `pubspec.lock`.** Zmiany zostaną nadpisane lub spowodują niespójność. Zmieniaj `pubspec.yaml` i uruchamiaj `pub`.
- **Brak `pub get` po `git pull`.** Gdy ktoś zmienił zależności, zobaczysz błędy importów. Narzędzia (`dart run`, `dart test`) zwykle uruchamiają `pub get` automatycznie, ale edytor nie zawsze.

---

## Podsumowanie

### Kluczowe wnioski

1. `pubspec.yaml` zawiera ograniczenia (czego chcesz), `pubspec.lock` — konkretne wersje całego grafu (co wybrano); w aplikacjach commituj oba.
2. `^X.Y.Z` oznacza wersje zgodne wstecz według semver; dla `0.x` caret blokuje wersję minor.
3. `add`/`remove` zmieniają oba pliki, `get`/`upgrade`/`downgrade` tylko `pubspec.lock` (o ile nie użyjesz `--major-versions`/`--tighten`), `outdated` i `deps` jedynie raportują.
4. `get` respektuje lockfile, `upgrade` szuka nowszych wersji; w CI używaj `dart pub get --enforce-lockfile`.
5. `dart pub outdated` pokazuje, czy aktualizację blokuje Twoje ograniczenie (Upgradable < Resolvable), czy inna zależność (Resolvable < Latest).

---

**Następny moduł:** [dart pub — zaawansowane podkomendy](02-dart-pub-zaawansowane.md)
**Poprzedni moduł:** [dart migrate — migracja do nowszej wersji SDK](../04-jakosc-kodu/05-dart-migrate.md)
