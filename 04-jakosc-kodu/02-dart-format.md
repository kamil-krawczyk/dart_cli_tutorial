---
id: "4.2"
title: "dart format — formatowanie kodu"
difficulty: "intermediate"
section: "04-jakosc-kodu"
prerequisites:
  - "dart analyze — analiza statyczna kodu"
---

# 4.2 dart format — formatowanie kodu

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [dart analyze — analiza statyczna kodu](01-dart-analyze.md)
- **Cele nauki:**
  1. Rozumieć, dlaczego Dart ma jeden, nieskonfigurowalny w szczegółach styl formatowania.
  2. Stosować flagi `-o`/`--output`, `--set-exit-if-changed` oraz opcje ukryte (`--page-width`, `--trailing-commas`, `--language-version`).
  3. Rozumieć zasady „wysokiego” stylu formatowania (*tall style*), w tym automatyczne przecinki końcowe.
  4. Konfigurować formater dla całego projektu w `analysis_options.yaml`.
  5. Wymuszać formatowanie w CI.

> Komendy i wyjście zweryfikowano na **Dart SDK 3.14.0** (formater `dart_style` 3.1.14).

---

## Sekcja wyjaśniająca

`dart format` doprowadza kod do kanonicznej postaci zgodnej z oficjalnym stylem Dart. Filozofia formatera jest prosta: **styl nie podlega dyskusji**. Formater ma bardzo mało opcji, więc wszyscy programiści Darta czytają kod sformatowany tak samo, a w code review nikt nie dyskutuje o wcięciach. Wynik jest deterministyczny — ten sam kod zawsze daje identyczną postać.

**Składnia:**

```text
dart format [options...] <files or directories...>
```

Katalogi są przeszukiwane rekurencyjnie (`dart format .` formatuje cały projekt; katalogi ukryte, np. `.dart_tool/`, są pomijane).

### Co robi formater

1. **Wcięcia** — dwie spacje na poziom zagnieżdżenia, nigdy tabulatory.
2. **Odstępy** — spacje wokół operatorów i po przecinkach, pusta linia między deklaracjami najwyższego poziomu.
3. **Łamanie długich linii** — wiersze dłuższe niż szerokość strony (domyślnie 80 znaków) są dzielone.
4. **Przecinki końcowe** — od Dart 3.7 formater używa stylu „wysokiego” (*tall style*): gdy dzieli listę argumentów, parametrów czy elementów kolekcji na osobne wiersze, **sam dodaje przecinek po ostatnim elemencie**, a gdy lista zmieści się w jednym wierszu — **sam go usuwa**.

Formater zmienia tylko białe znaki i przecinki końcowe — nigdy nie zmienia znaczenia kodu.

> **Wersja języka ma znaczenie.** Styl formatowania zależy od wersji języka pakietu (ograniczenia `sdk:` w `pubspec.yaml`). Kod pakietu z wersją języka starszą niż 3.7 jest formatowany starszym stylem, w którym to programista decydował o przecinkach końcowych, a wiersze kontynuacji miały wcięcie czterech spacji. Ten sam kod w pakiecie z `sdk: ^3.6.0`:
>
> ```dart
> obliczCos(
>     pierwszyArgument: 1, drugiArgument: 2, trzeciArgument: 3, czwarty: 4);
> ```
>
> i w pakiecie z `sdk: ^3.14.0`:
>
> ```dart
> obliczCos(
>   pierwszyArgument: 1,
>   drugiArgument: 2,
>   trzeciArgument: 3,
>   czwarty: 4,
> );
> ```
>
> Dlatego po podniesieniu SDK (moduł 4.5) formatowanie projektu może się zmienić.

### Tabela flag

| Flaga | Forma skrócona | Opis | Wartość domyślna |
|-------|----------------|------|------------------|
| `--output` | `-o` | Gdzie zapisać wynik: `write` (nadpisz pliki), `show` (wypisz w terminalu), `json`, `none` (odrzuć). | `write` |
| `--set-exit-if-changed` | — | Zwraca kod `1`, jeśli formatowanie zmieniłoby którykolwiek plik. | wyłączona |
| `--verbose` | `-v` | Razem z `--help` pokazuje wszystkie opcje. | — |
| `--page-width=<n>` | — | Szerokość strony (opcja ukryta). | `80` |
| `--trailing-commas=<tryb>` | — | `automate` (formater sam dodaje i usuwa przecinki końcowe) lub `preserve` (istniejący przecinek końcowy wymusza podział — nie jest usuwany). Opcja ukryta. | `automate` |
| `--language-version=<wersja>` | — | Wersja języka używana do formatowania (`latest` = najnowsza); bez niej formater odczytuje ją z pakietu. Opcja ukryta. | z pakietu |

### Konfiguracja dla całego projektu

Zamiast podawać flagi przy każdym wywołaniu (i liczyć, że cały zespół o nich pamięta), umieść je w `analysis_options.yaml` — `dart format` i edytory odczytają je automatycznie:

```yaml
# analysis_options.yaml
include: package:lints/recommended.yaml

formatter:
  page_width: 100
  trailing_commas: preserve
```

### `--set-exit-if-changed` w CI

Domyślnie `dart format` kończy się kodem `0`, nawet gdy coś zmienił. W CI chcemy, by krok **nie przeszedł**, gdy ktoś zacommitował niesformatowany kod, i nie chcemy niczego zmieniać na maszynie budującej:

```console
$ dart format -o none --set-exit-if-changed .
```

---

## Przykłady użycia

### Przykład 1 — formatowanie pliku w miejscu

```dart
// sample.dart (przed formatowaniem)
void main(){var list=[1,2,3];for(var i in list){print(i);}}
```

```console
$ dart format sample.dart
Formatted sample.dart
Formatted 1 file (1 changed) in 0.00 seconds.
```

```dart
// sample.dart (po formatowaniu)
void main() {
  var list = [1, 2, 3];
  for (var i in list) {
    print(i);
  }
}
```

Ponowne uruchomienie niczego nie zmienia:

```console
$ dart format sample.dart
Formatted 1 file (0 changed) in 0.00 seconds.
```

### Przykład 2 — podgląd bez zapisu (`-o show`)

```console
$ dart format -o show sample.dart
void main() {
  var list = [1, 2, 3];
  for (var i in list) {
    print(i);
  }
}
Formatted 1 file (1 changed) in 0.00 seconds.
```

Plik na dysku pozostał niezmieniony.

### Przykład 3 — automatyczne przecinki końcowe (tall style)

```dart
// long.dart (przed)
void main() {
  final wynik = obliczCos(pierwszyArgument: 1, drugiArgument: 2, trzeciArgument: 3);
  print(wynik);
}
int obliczCos({required int pierwszyArgument, required int drugiArgument, required int trzeciArgument}) => pierwszyArgument + drugiArgument + trzeciArgument;
```

```console
$ dart format -o show long.dart
void main() {
  final wynik = obliczCos(
    pierwszyArgument: 1,
    drugiArgument: 2,
    trzeciArgument: 3,
  );
  print(wynik);
}

int obliczCos({
  required int pierwszyArgument,
  required int drugiArgument,
  required int trzeciArgument,
}) => pierwszyArgument + drugiArgument + trzeciArgument;
Formatted 1 file (1 changed) in 0.00 seconds.
```

Wywołanie przekraczało 80 znaków, więc formater rozłożył argumenty po jednym w wierszu i **dodał przecinek po ostatnim**. Dzięki temu dopisanie kolejnego argumentu w przyszłości zmieni w diffie tylko jeden wiersz.

Działa to także w drugą stronę — przecinek końcowy w krótkiej liście zostanie usunięty:

```dart
void f() {
  g(
    1,
    2,
  );
}
```

```console
$ dart format -o show tc.dart
void f() {
  g(1, 2);
}
...
```

Z `trailing_commas: preserve` w `analysis_options.yaml` ten sam kod zostanie podzielony tak jak w oryginale — przecinek końcowy działa wtedy jak „ręczne” wymuszenie podziału (styl znany z kodu Fluttera).

### Przykład 4 — szerokość strony

Z `page_width: 100` w `analysis_options.yaml` wywołanie z przykładu 3 (84 znaki) mieści się w jednym wierszu:

```console
$ dart format -o show long.dart
void main() {
  final wynik = obliczCos(pierwszyArgument: 1, drugiArgument: 2, trzeciArgument: 3);
  print(wynik);
}
...
```

### Przykład 5 — sprawdzenie w CI

```console
$ dart format -o none --set-exit-if-changed .
Changed sample.dart
Formatted 4 files (1 changed) in 0.00 seconds.
$ echo $?
1
```

Komunikat wymienia pliki wymagające formatowania (`Changed ...`), a kod `1` przerywa potok. Programista uruchamia lokalnie `dart format .` i commituje wynik. Gdy wszystko jest sformatowane:

```console
$ dart format -o none --set-exit-if-changed .
Formatted 4 files (0 changed) in 0.00 seconds.
$ echo $?
0
```

---

## Typowe pułapki

- **Różne wyniki u różnych osób.** Najczęściej ktoś ma inną wersję SDK albo podaje `--page-width` ręcznie. Trzymaj konfigurację w `analysis_options.yaml` i tę samą wersję SDK w CI.
- **„Formater usunął mój przecinek!”** To zamierzone zachowanie stylu tall (`automate`). Jeśli wolisz decydować sam, ustaw `trailing_commas: preserve`.
- **Formatowanie a błędy składni.** Formater nie sformatuje pliku z błędem składniowym — wypisze `Could not format because the source could not be parsed:` z listą błędów i zakończy się kodem `65`. Najpierw napraw kod (pomoże `dart analyze`).
- **Masowe formatowanie istniejącego projektu.** Pierwsze `dart format .` w starym projekcie może zmienić setki plików. Zrób to w osobnym commicie, żeby nie mieszać zmian stylu ze zmianami logiki.

---

## Podsumowanie

### Kluczowe wnioski

1. `dart format` doprowadza kod do jednego, kanonicznego stylu: dwuspacjowe wcięcia, spacje wokół operatorów, łamanie wierszy dłuższych niż 80 znaków.
2. Styl tall (od wersji języka 3.7) automatycznie dodaje przecinki końcowe przy dzieleniu list i usuwa je przy łączeniu.
3. `-o` steruje wyjściem (`write` domyślnie, `show` do podglądu, `none` do samego sprawdzenia).
4. Szerokość strony i obsługę przecinków konfiguruje się w `analysis_options.yaml` (sekcja `formatter:`).
5. `dart format -o none --set-exit-if-changed .` to standardowy krok CI — kod `1` oznacza niesformatowany kod.

---

**Następny moduł:** [dart fix — automatyczne poprawki](03-dart-fix.md)
**Poprzedni moduł:** [dart analyze — analiza statyczna kodu](01-dart-analyze.md)
