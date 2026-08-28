---
id: "4.4"
title: "dart test — uruchamianie testów"
difficulty: "intermediate"
section: "04-jakosc-kodu"
prerequisites:
  - "Tworzenie projektów — dart create"
---

# 4.4 dart test — uruchamianie testów

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Tworzenie projektów — dart create](../02-projekty/01-dart-create.md)
- **Cele nauki:**
  1. Zrozumieć, do czego służy `dart test` i dlaczego jego możliwości zależą od pakietu `package:test`.
  2. Odczytywać wyjście testów (licznik `+N -M`, komunikat porażki, ślad stosu).
  3. Wybierać testy po pliku, nazwie (`-n`, `-N`) i tagach (`-t`, `-x`) oraz konfigurować tagi w `dart_test.yaml`.
  4. Sterować współbieżnością, reporterem, limitem czasu i pokryciem kodu.
  5. Rozpoznawać błąd braku zależności `package:test` i go naprawiać.

> Komendy i wyjście zweryfikowano na **Dart SDK 3.14.0** z pakietem `test` 1.33.0.

---

## Sekcja wyjaśniająca

`dart test` uruchamia testy projektu — domyślnie wszystkie pliki `*_test.dart` w katalogu `test/`. Można też wskazać konkretne pliki lub katalogi: `dart test test/kalkulator_test.dart`.

**Składnia:** `dart test [arguments] [files or directories]`

**`dart test` to nakładka na pakiet `package:test`.** SDK zawiera tylko „uruchamiacz”, który odpala plik wykonywalny `test` z pakietu `test` (to samo robi `dart run test:test`). Wszystkie flagi pochodzą z wersji `package:test` wpisanej w `dev_dependencies` projektu:

```yaml
# pubspec.yaml
dev_dependencies:
  test: ^1.25.6
```

Szablony `dart create` (`console`, `cli`, `package`, `server-shelf`) dodają tę zależność automatycznie. Widać to nawet w pomocy SDK:

```console
$ dart help test
Usage: dart test [arguments]

Note: flags and options for this command are provided by the project's package:test dependency.
If package:test is not included as a dev_dependency in the project's pubspec.yaml, no flags or options will be listed.
```

Pełną listę opcji zobaczysz dopiero w projekcie z `package:test`: `dart test --help`.

### Brak `package:test`

```console
$ dart test
Could not find package `test` or file `test:test`
You need to add a dev_dependency on package:test.
Try running `dart pub add --dev test`.
$ echo $?
65
```

Naprawa: `dart pub add --dev test` (albo równoważnie `dart pub add dev:test`).

### Anatomia testu

```dart
import 'package:test/test.dart';

void main() {
  group('kalkulator', () {                                 // grupa = prefiks nazwy
    test('dodawanie', () => expect(2 + 2, equals(4)));     // pełna nazwa: "kalkulator dodawanie"
    test('odejmowanie', () => expect(5 - 3, equals(2)));
  });
}
```

Testy uruchamiane przez `dart test` mają **włączone asercje** (`assert`) — inaczej niż zwykłe `dart run`.

### Najważniejsze opcje `package:test`

| Opcja | Forma skrócona | Opis |
|-------|----------------|------|
| `--name` | `-n` | Uruchamia testy, których pełna nazwa pasuje do **wyrażenia regularnego** (zwykły tekst działa jak podłańcuch). Użyta kilka razy — nazwa musi pasować do wszystkich. |
| `--plain-name` | `-N` | Jak `-n`, ale tekst jest traktowany dosłownie (bez wyrażeń regularnych). |
| `--tags` | `-t` | Uruchamia tylko testy z podanymi tagami; obsługuje wyrażenia logiczne, np. `-t "szybkie && !siec"`. |
| `--exclude-tags` | `-x` | Pomija testy z podanymi tagami. |
| `--concurrency` | `-j` | Liczba plików testowych uruchamianych równolegle. Domyślnie **połowa liczby rdzeni procesora** (np. `3` na maszynie 6-rdzeniowej — sprawdzisz w `dart test --help`). |
| `--reporter` | `-r` | Sposób wypisywania wyników: `expanded` (domyślny), `compact`, `failures-only`, `github` (domyślny w GitHub Actions), `json`, `silent`. |
| `--timeout` | — | Domyślny limit czasu testu, np. `15s`, `2x`, `none` (domyślnie `30s`). |
| `--coverage-path=<plik>` | — | Zbiera pokrycie kodu i zapisuje raport w formacie LCOV. |
| `--run-skipped` | — | Uruchamia także testy oznaczone jako pominięte (`skip:`). |
| `--total-shards`, `--shard-index` | — | Dzieli testy między kilka maszyn CI (sharding). |

Testy **wewnątrz jednego pliku** wykonują się sekwencyjnie; `-j` decyduje, ile **plików** działa naraz. Testy, które współdzielą zasoby (port, plik, bazę), mogą wymagać `-j 1`.

### Tagi i `dart_test.yaml`

Tag dodaje się parametrem `tags:` (dla pojedynczego testu lub grupy) albo adnotacją `@Tags([...])` na początku pliku. Tagi należy zadeklarować w pliku `dart_test.yaml` w katalogu głównym projektu — można tam też ustawić konfigurację dla tagu:

```yaml
# dart_test.yaml
tags:
  szybkie:
  integracja:
    timeout: 2x     # testy integracyjne mają dwa razy dłuższy limit czasu
```

Niezadeklarowany tag działa, ale `dart test` wypisze ostrzeżenie.

---

## Przykłady użycia

### Przykład 1 — wszystkie testy

```console
$ dart test
00:00 +0: loading test/kalkulator_test.dart
00:00 +0: test/kalkulator_test.dart: kalkulator dodawanie
00:00 +1: test/kalkulator_test.dart: kalkulator odejmowanie
00:00 +2: All tests passed!
$ echo $?
0
```

Format wiersza: `czas +zaliczone -niezaliczone: aktualny test`. Każdy wiersz pokazuje stan **przed** zakończeniem wymienionego testu, dlatego licznik rośnie o jeden wiersz „z opóźnieniem”.

### Przykład 2 — wybór po nazwie

```console
$ dart test -n dodawanie
00:00 +0: loading test/kalkulator_test.dart
00:00 +0: test/kalkulator_test.dart: kalkulator dodawanie
00:00 +1: All tests passed!
```

Nazwa testu obejmuje nazwy grup, więc `-n kalkulator` uruchomi oba testy, a `-n "^kalkulator dod"` (wyrażenie regularne) — tylko pierwszy.

### Przykład 3 — niezaliczony test

Po zmianie asercji na `expect(2 + 2, equals(5))`:

```console
$ dart test
00:00 +0: loading test/kalkulator_test.dart
00:00 +0: test/kalkulator_test.dart: kalkulator dodawanie
00:00 +0 -1: test/kalkulator_test.dart: kalkulator dodawanie [E]
  Expected: <5>
    Actual: <4>

  package:matcher                 expect
  test/kalkulator_test.dart 5:29  main.<fn>.<fn>

00:00 +0 -1: test/kalkulator_test.dart: kalkulator odejmowanie
00:00 +1 -1: Some tests failed.

Failing tests:
  test/kalkulator_test.dart: kalkulator dodawanie

Consider enabling the flag chain-stack-traces to receive more detailed exceptions.
For example, 'dart test --chain-stack-traces'.
$ echo $?
1
```

Jak to czytać:

- `[E]` przy nazwie testu oznacza porażkę; pod spodem jest oczekiwana (`Expected`) i rzeczywista (`Actual`) wartość.
- Ślad stosu wskazuje miejsce w Twoim kodzie: `test/kalkulator_test.dart 5:29`.
- Niezaliczony test **nie zatrzymuje** pozostałych — `odejmowanie` wykonał się i przeszedł, stąd podsumowanie `+1 -1`.
- Na końcu jest lista `Failing tests:`, a kod wyjścia `1` informuje CI o porażce.

### Przykład 4 — tagi

```dart
// test/tagi_test.dart
import 'package:test/test.dart';

void main() {
  test('szybki test', () => expect(1, 1), tags: 'szybkie');
  test('wolny test integracyjny', () async {
    await Future<void>.delayed(const Duration(milliseconds: 200));
    expect(true, isTrue);
  }, tags: ['integracja']);
}
```

Bez pliku `dart_test.yaml`:

```console
$ dart test -t szybkie test/tagi_test.dart
00:00 +0: loading test/tagi_test.dart
Warning: A tag was used that wasn't specified in dart_test.yaml.
  integracja was used in the test "wolny test integracyjny"

00:00 +0: szybki test
00:00 +1: All tests passed!
```

Po dodaniu `dart_test.yaml` z sekcji wyjaśniającej ostrzeżenie znika. Pominięcie testów integracyjnych:

```console
$ dart test -x integracja test/tagi_test.dart
00:00 +0: loading test/tagi_test.dart
00:00 +0: szybki test
00:00 +1: All tests passed!
```

### Przykład 5 — zwięzły reporter

```console
$ dart test -r failures-only
+4: All tests passed!
```

Reporter `failures-only` nie wypisuje zaliczonych testów — wygodny przy dużych zestawach.

---

## Typowe pułapki

- **Plik bez sufiksu `_test.dart`.** `test/kalkulator.dart` nie zostanie znaleziony przez `dart test` bez argumentów.
- **Testy zależne od kolejności.** Test, który przechodzi tylko po innym teście, to błąd w testach. Wykryjesz go, losując kolejność: `dart test --test-randomize-ordering-seed=random`.
- **Testy współdzielące zasoby.** Przy domyślnej współbieżności dwa pliki testowe mogą jednocześnie używać tego samego portu lub pliku. Użyj osobnych zasobów albo `-j 1`.
- **Logika w `bin/`.** Testy importują kod przez `package:<nazwa>/...`, a to działa tylko dla `lib/` (moduł 2.1).

---

## Podsumowanie

### Kluczowe wnioski

1. `dart test` uruchamia testy z `test/*_test.dart`, a jego opcje pochodzą z `package:test` w `dev_dependencies`; bez tej zależności kończy się błędem (kod `65`).
2. Licznik `+N -M` pokazuje zaliczone i niezaliczone testy; porażka jednego testu nie zatrzymuje pozostałych, a kod wyjścia `1` sygnalizuje niepowodzenie.
3. Testy wybiera się po pliku, nazwie (`-n` — wyrażenie regularne, `-N` — tekst dosłowny) i tagach (`-t`, `-x`); tagi deklaruje się w `dart_test.yaml`.
4. `-j` (domyślnie połowa rdzeni) steruje liczbą równolegle uruchamianych plików, `-r` — reporterem, `--coverage-path` zbiera pokrycie kodu.

---

**Następny moduł:** [dart migrate — migracja do nowszej wersji SDK](05-dart-migrate.md)
**Poprzedni moduł:** [dart fix — automatyczne poprawki](03-dart-fix.md)
