---
id: "4.5"
title: "dart migrate — migracja do nowszej wersji SDK"
difficulty: "intermediate"
section: "04-jakosc-kodu"
prerequisites:
  - "dart fix — automatyczne poprawki"
---

# 4.5 dart migrate — migracja do nowszej wersji SDK

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [dart fix — automatyczne poprawki](03-dart-fix.md)
- **Cele nauki:**
  1. Zrozumieć, czym jest wersja języka (*language version*) pakietu i dlaczego podniesienie ograniczenia SDK to coś więcej niż edycja jednej liczby.
  2. Znać trzy kroki migracji (`prepare`, `bump`, `cleanup`) i sposób ich wyboru flagą `--step`.
  3. Stosować flagi `--dry-run`, `--apply` i `--target-sdk`.
  4. Bezpiecznie przeprowadzać migrację projektu o kilka wersji SDK.

> Komenda `dart migrate` jest **nowością w Dart SDK 3.14**. Opis i wyjście zweryfikowano na wersji 3.14.0. Nie myl jej ze starym narzędziem `dart migrate` do migracji na null safety, które zostało usunięte w Dart 3.0.

---

## Sekcja wyjaśniająca

### Wersja języka pakietu

Ograniczenie SDK w `pubspec.yaml` pełni dwie role:

```yaml
environment:
  sdk: ^3.12.0
```

1. Określa, jakie wersje SDK mogą używać pakietu (tu: `>=3.12.0 <4.0.0`).
2. Wyznacza **wersję języka** pakietu — dolna granica (`3.12`). Nawet jeśli masz zainstalowany Dart 3.14, kod tego pakietu jest analizowany i kompilowany według reguł języka w wersji 3.12. Nowe funkcje języka z 3.13 i 3.14 nie są dostępne, a zachowania zmienione w nowszych wersjach (np. styl formatowania — moduł 4.2) działają po staremu.

Dzięki temu aktualizacja SDK nigdy nie psuje istniejących pakietów. Ale żeby skorzystać z nowości, trzeba podnieść dolną granicę — a nowa wersja języka czasem wymaga drobnych zmian w kodzie. Do tego służy `dart migrate`.

### Trzy kroki migracji

Migracja przebiega **po jednej wersji minor** (3.12 → 3.13 → 3.14) i dla każdej wersji składa się z kroków:

| Krok | Co robi | Domyślnie |
|------|---------|-----------|
| `prepare` | Stosuje poprawki potrzebne, by kod działał tak samo w nowej wersji języka. | tak |
| `bump` | Podnosi dolną granicę `sdk:` w `pubspec.yaml`. Nie wykona się, dopóki są niezastosowane poprawki z `prepare`. | tak |
| `cleanup` | Stosuje **opcjonalne** poprawki, które wprowadzają do kodu nowe funkcje języka. | nie |

`--step=all` uruchamia wszystkie trzy kroki. Krok `cleanup` jest opcjonalny, bo zmienia styl kodu, a nie jego poprawność — warto go przejrzeć osobno.

### Tabela flag

| Flaga | Forma skrócona | Opis | Wartość domyślna |
|-------|----------------|------|------------------|
| `--dry-run` | `-n` | Pokazuje proponowane zmiany bez modyfikowania plików. | — |
| `--apply` | — | Wprowadza zmiany. | — |
| `--target-sdk=<wersja>` | — | Docelowa wersja SDK, np. `3.14.0`. Nie może być wyższa niż zainstalowany SDK. | o jedną wersję minor wyżej |
| `--step=<krok>` | — | Kroki do wykonania: `prepare`, `bump`, `cleanup`, `all`. | `prepare` + `bump` |

Jak w `dart fix`, jedna z flag `--dry-run` albo `--apply` jest wymagana.

---

## Przykłady użycia

Przykłady dotyczą pakietu `moja_lib` z ograniczeniem `sdk: ^3.12.0`, pracującego z zainstalowanym Dart 3.14.0.

### Przykład 1 — brak trybu

```console
$ dart migrate
Must specify either --apply or --dry-run.

Usage: dart migrate [arguments]
...
$ echo $?
64
```

### Przykład 2 — podgląd jednego kroku

```console
$ dart migrate --dry-run
Migrating package moja_lib (dry run)...
Migrating package moja_lib (dry run): moja_lib: 3.12.0 -> 3.13.0 (prepare)...
Migrating package moja_lib (dry run): moja_lib: 3.12.0 -> 3.13.0 (bump)...
Migrating package moja_lib (dry run): moja_lib: 3.13.0 (checking for optional cleanup)...
moja_lib:
  3.12.0 -> 3.13.0:
    Preparatory changes:
      0 changes would be made in 0 files.

    SDK constraint:
      Would bump ^3.12.0 -> ^3.13.0

To apply the proposed changes, run:
  dart migrate --apply
```

Bez `--target-sdk` migracja przesuwa pakiet tylko o **jedną** wersję minor (3.12 → 3.13), mimo że zainstalowany jest Dart 3.14. Taki mały krok łatwiej przejrzeć i przetestować.

### Przykład 3 — migracja o kilka wersji

```console
$ dart migrate --apply --target-sdk=3.14.0
Migrating package moja_lib...
Migrating package moja_lib: moja_lib: 3.12.0 -> 3.13.0 (prepare)...
Migrating package moja_lib: moja_lib: 3.12.0 -> 3.13.0 (bump)...
Migrating package moja_lib: moja_lib: 3.13.0 -> 3.14.0 (prepare)...
Migrating package moja_lib: moja_lib: 3.13.0 -> 3.14.0 (bump)...
Migrating package moja_lib: moja_lib: 3.14.0 (checking for optional cleanup)...
moja_lib:
  3.12.0 -> 3.13.0:
    Preparatory changes:
      0 changes made in 0 files.

    SDK constraint:
      Bumped ^3.12.0 -> ^3.13.0

  3.13.0 -> 3.14.0:
    Preparatory changes:
      0 changes made in 0 files.

    SDK constraint:
      Bumped ^3.13.0 -> ^3.14.0

$ git diff pubspec.yaml
-  sdk: ^3.12.0
+  sdk: ^3.14.0
```

Nawet przy skoku o kilka wersji narzędzie przechodzi je **kolejno**, wykonując `prepare` i `bump` dla każdej z osobna.

### Przykład 4 — wersja wyższa niż zainstalowany SDK

```console
$ dart migrate --dry-run --target-sdk=3.15.0
Migrating package moja_lib (dry run)...
Can't migrate to Dart version 3.15.0. In order to migrate, the running SDK version must be the same as or greater than the version being migrated to. It's currently 3.14.0. Please either update your Dart SDK first or migrate to a version that is less than the running version.
$ echo $?
1
```

`dart migrate` nie aktualizuje samego SDK — najpierw zainstaluj nowszego Darta.

### Przykład 5 — `bump` przed `prepare`

Jeśli kod wymaga poprawek przygotowawczych, samodzielny krok `bump` odmówi działania:

```console
$ dart migrate --dry-run --step=bump
Migrating package demo (dry run)...
demo:
  3.12.0 -> 3.13.0: Failed
    Package "demo" requires pre-bump fixes before the SDK constraint can be bumped.
```

Rozwiązanie: uruchom najpierw `--step=prepare` (albo domyślne kroki razem). Zwróć uwagę, że to wywołanie kończy się kodem `0` mimo komunikatu `Failed` — w skryptach sprawdzaj wynik, a nie tylko kod wyjścia.

---

## Zalecany przepływ pracy

```console
$ git status                         # 1. czyste drzewo robocze
$ dart --version                     # 2. upewnij się, że SDK jest odpowiednio nowy
$ dart migrate --dry-run --step=all  # 3. podgląd wszystkich kroków
$ dart migrate --apply               # 4. prepare + bump
$ dart pub get                       # 5. rozwiązanie zależności dla nowego ograniczenia
$ dart analyze && dart test          # 6. weryfikacja
$ dart format .                      # 7. styl formatowania mógł się zmienić z wersją języka
$ git commit -am "Migracja na Dart 3.13"
```

Następnie powtórz dla kolejnej wersji albo zastosuj `cleanup` w osobnym commicie: `dart migrate --apply --step=cleanup`.

---

## Typowe pułapki

- **Ręczna edycja `sdk:`.** Podniesienie ograniczenia „na sztywno” pomija krok `prepare` — kod może zmienić zachowanie lub przestać się kompilować w nowej wersji języka.
- **Migracja pakietu, którego używają inni.** Podniesienie dolnej granicy SDK oznacza, że użytkownicy ze starszym Dartem nie dostaną nowej wersji Twojego pakietu. Przy publikacji (moduł 5.2) to zmiana, którą warto odnotować w `CHANGELOG.md`.
- **Migracja bez gita.** Narzędzie nie sprawdza, czy masz niezacommitowane zmiany. Commituj przed `--apply`.

---

## Podsumowanie

### Kluczowe wnioski

1. Dolna granica `sdk:` w `pubspec.yaml` wyznacza wersję języka pakietu; nowsze SDK nie zmienia zachowania starego kodu, dopóki nie podniesiesz tej granicy.
2. `dart migrate` (nowość w 3.14) przeprowadza migrację po jednej wersji minor, w krokach `prepare` → `bump` (domyślne) → `cleanup` (opcjonalny, `--step=all`).
3. Bez `--target-sdk` migracja przesuwa pakiet o jedną wersję; cel nie może przekraczać zainstalowanego SDK.
4. Bezpieczny przepływ: commit → `--dry-run` → `--apply` → `dart pub get` → `dart analyze` i `dart test` → `dart format .` → commit.

---

**Następny moduł:** [dart pub — podstawy zarządzania pakietami](../05-pakiety/01-dart-pub-podstawy.md)
**Poprzedni moduł:** [dart test — uruchamianie testów](04-dart-test.md)
