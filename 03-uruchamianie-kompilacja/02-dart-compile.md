---
id: "3.2"
title: "dart compile — kompilacja do różnych formatów"
difficulty: "intermediate"
section: "03-uruchamianie-kompilacja"
prerequisites:
  - "dart run — uruchamianie programów"
---

# 3.2 dart compile — kompilacja do różnych formatów

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [dart run — uruchamianie programów](01-dart-run.md)
- **Cele nauki:**
  1. Rozumieć różnicę między kompilacją JIT a AOT i jej praktyczne konsekwencje.
  2. Znać sześć podkomend (`exe`, `aot-snapshot`, `jit-snapshot`, `kernel`, `js`, `wasm`), ich pliki wynikowe i zastosowania.
  3. Przewidywać nazwę i położenie pliku wynikowego oraz sterować nimi opcją `-o`.
  4. Kompilować na inny system operacyjny (`--target-os`, `--target-arch`) i rozumieć ograniczenia tej funkcji.
  5. Rozpoznawać pliki wynikowe kompilacji do JavaScriptu i WebAssembly.

> Komendy i wyjście zweryfikowano na **Dart SDK 3.14.0** (macOS arm64). Ścieżki skrócono do `/sciezka/...`, a rozmiary plików zależą od platformy i wersji SDK.

---

## Sekcja wyjaśniająca

`dart compile` zamienia kod Dart w gotowy artefakt — od samodzielnego pliku wykonywalnego, przez snapshoty dla maszyny wirtualnej, po JavaScript i WebAssembly.

**Składnia:**

```text
dart compile <subcommand> [arguments] <dart entry point>
```

### JIT czy AOT?

| | JIT (just-in-time) | AOT (ahead-of-time) |
|---|---|---|
| Kiedy powstaje kod maszynowy | w trakcie działania programu | przed uruchomieniem, podczas kompilacji |
| Gdzie używany | `dart run`, `jit-snapshot`, `kernel` | `exe`, `aot-snapshot` |
| Start programu | wolniejszy (trzeba kompilować) | niemal natychmiastowy |
| Wymaga Dart SDK na maszynie docelowej | tak | nie (`exe`) / tylko małe środowisko `dartaotruntime` (`aot-snapshot`) |
| Do czego | programowanie, hot reload, debugowanie | dystrybucja, serwery, narzędzia CLI |

Kompilacja AOT ma ograniczenie: kompilator musi znać cały program z góry, dlatego w AOT nie działa np. `dart:mirrors` (refleksja w czasie działania).

### Podkomendy

| Podkomenda | Wynik (domyślna nazwa dla `witaj.dart`) | Samodzielny? | Jak uruchomić | Zastosowanie |
|------------|------------------------------------------|--------------|---------------|--------------|
| `exe` | natywny plik wykonywalny `witaj.exe` | **tak** | `./witaj.exe` | dystrybucja narzędzia CLI użytkownikom bez Darta |
| `aot-snapshot` | `witaj.aot` | nie | `dartaotruntime witaj.aot` | wiele programów współdzielących jedno środowisko |
| `jit-snapshot` | `witaj.jit` | nie | `dart run witaj.jit` | szybszy start programu uruchamianego przez Dart VM |
| `kernel` | `witaj.dill` | nie | `dart run witaj.dill` | przenośny kod pośredni, wejście dla innych narzędzi |
| `js` | `out.js` (+ `out.js.map`, `out.js.deps`) | nie | przeglądarka / Node.js | logika Dart w przeglądarce |
| `wasm` | `witaj.wasm` + `witaj.mjs` (+ `witaj.support.js`, `witaj.wasm.map`) | nie | przeglądarka z obsługą WasmGC | szybki kod Dart w przeglądarce |

Kilka szczegółów wartych zapamiętania:

- **`exe` dodaje `.exe` na każdej platformie** — także na Linuksie i macOS, mimo że te systemy nie używają rozszerzeń dla plików wykonywalnych. Aby tego uniknąć, podaj nazwę opcją `-o`.
- **Plik wynikowy trafia obok pliku źródłowego**, a nie do bieżącego katalogu: `dart compile exe bin/main.dart` utworzy `bin/main.exe`. Wyjątkiem jest `js`, który domyślnie zapisuje `out.js` w katalogu bieżącym.
- **`jit-snapshot` uruchamia Twój program podczas kompilacji** (tzw. *training run*), żeby „rozgrzać” JIT i zapisać skompilowany kod. Argumenty po nazwie pliku trafiają do tego przebiegu treningowego. Uważaj więc, jeśli program ma skutki uboczne (np. usuwa pliki).
- **`kernel`** domyślnie dołącza bibliotekę platformy (`--link-platform`), dlatego plik `.dill` jest duży.
- **`aot-snapshot`** wymaga programu `dartaotruntime`, który znajduje się w katalogu `bin/` Dart SDK (w instalacji Fluttera: `flutter/bin/cache/dart-sdk/bin/`).

### Najważniejsze opcje

| Opcja | Dotyczy | Opis |
|-------|---------|------|
| `-o`, `--output=<plik>` | wszystkie | nazwa/ścieżka pliku wynikowego |
| `-D`, `--define=<klucz=wartość>` | wszystkie | stałe kompilacyjne (jak w `dart run`); kilka: `-Da=1,b=2` lub powtórzone `-D` |
| `--enable-asserts` | `exe`, `aot-snapshot`, `jit-snapshot`, `wasm` | wkompilowuje asercje (domyślnie pomijane) |
| `-S`, `--save-debugging-info=<plik>` | `exe`, `aot-snapshot` | usuwa informacje debugowe z wyniku (mniejszy plik) i zapisuje je osobno — przydatne do odczytywania śladów stosu z produkcji |
| `--target-os`, `--target-arch` | `exe`, `aot-snapshot` | kompilacja na inny system/architekturę |
| `-O0` … `-O4` | `js` | poziom optymalizacji (domyślnie `-O1`; `-O2` to bezpieczna minifikacja do produkcji) |
| `--[no-]source-maps` | `wasm` | generowanie mapy źródeł (domyślnie włączone) |

### Kompilacja na inny system (cross-compilation)

Opcje `--target-os` i `--target-arch` pozwalają np. na Macu zbudować plik wykonywalny dla serwera z Linuksem:

```console
$ dart compile exe --target-os=linux --target-arch=x64 bin/main.dart -o main_linux
```

Obsługiwanymi celami są wyłącznie platformy **linuksowe**. Próba kompilacji np. na Windows kończy się błędem (kod wyjścia `128`), który od razu podaje listę dozwolonych celów:

```console
$ dart compile exe --target-os=windows --target-arch=x64 witaj.dart
Unsupported target platform windows_x64.
Supported target platforms: linux_arm, linux_arm64, linux_riscv64, linux_x64
```

Pliku dla innego systemu nie uruchomisz lokalnie — trzeba go skopiować na maszynę docelową. Pliki dla macOS i Windows buduje się na tych systemach (np. w CI na odpowiednich maszynach).

---

## Przykłady użycia

Wszystkie przykłady używają programu:

```dart
// witaj.dart
void main() {
  print('Witaj z natywnego pliku wykonywalnego!');
}
```

### Przykład 1 — samodzielny plik wykonywalny (`exe`)

```console
$ dart compile exe witaj.dart
Generated: /sciezka/witaj.exe
$ ./witaj.exe
Witaj z natywnego pliku wykonywalnego!
```

Komunikat `Generated:` zawsze podaje ścieżkę bezwzględną. Plik ma ok. 5–6 MB, bo zawiera skompilowany program **oraz** środowisko uruchomieniowe Dart (m.in. odśmiecacz pamięci). Można go skopiować na inny komputer z tym samym systemem i architekturą i uruchomić bez instalowania Darta.

### Przykład 2 — opcja `-o` i położenie wyniku

```console
$ dart compile exe witaj.dart -o witaj
Generated: /sciezka/witaj

$ dart compile exe bin/moja_apka.dart
Generated: /sciezka/moja_apka/bin/moja_apka.exe
```

Z `-o` nazwa jest dokładnie taka, jak podana (bez dopisanego `.exe`). Bez `-o` plik trafia do katalogu pliku źródłowego — tu `bin/`.

### Przykład 3 — snapshot AOT

```console
$ dart compile aot-snapshot witaj.dart
Generated: /sciezka/witaj.aot
$ dartaotruntime witaj.aot
Witaj z natywnego pliku wykonywalnego!
```

Ten sam kod maszynowy co w `exe`, ale bez wbudowanego środowiska — plik ma poniżej 1 MB.

### Przykład 4 — snapshot JIT i kernel

```console
$ dart compile jit-snapshot witaj.dart
Compiling witaj.dart to jit-snapshot file witaj.jit.
Witaj z natywnego pliku wykonywalnego!
$ dart run witaj.jit
Witaj z natywnego pliku wykonywalnego!

$ dart compile kernel witaj.dart
Compiling witaj.dart to kernel file witaj.dill.
$ dart run witaj.dill
Witaj z natywnego pliku wykonywalnego!
```

Zwróć uwagę: podczas `jit-snapshot` komunikat programu pojawił się **już w trakcie kompilacji** — to przebieg treningowy.

### Przykład 5 — porównanie rozmiarów

Wynik `ls -l` po wszystkich powyższych kompilacjach (macOS arm64):

```text
witaj.exe    5,7 MB   kod AOT + środowisko uruchomieniowe
witaj.aot    0,9 MB   sam kod AOT
witaj.jit    6,1 MB   snapshot JIT
witaj.dill   8,5 MB   kernel z dołączoną biblioteką platformy
```

### Przykład 6 — JavaScript i WebAssembly

```console
$ dart compile js witaj.dart
Compiled 10,860,694 input bytes (5,379,004 characters source) to 12,123 characters JavaScript in 0.17 seconds
```

Powstają `out.js` (właściwy kod), `out.js.map` (mapa źródeł do debugowania w przeglądarce) i `out.js.deps` (lista plików wejściowych). Wejście jest duże, bo analizowana jest cała biblioteka standardowa — kompilator usuwa jednak nieużywany kod (*tree shaking*), więc wynik ma ok. 12 KB. Do produkcji użyj `dart compile js -O2 -o main.js witaj.dart`.

```console
$ dart compile wasm witaj.dart
Generated wasm module 'witaj.wasm', and JS init file 'witaj.mjs'.
```

Komunikat wymienia dwa najważniejsze pliki, ale powstają cztery: `witaj.wasm` (moduł WasmGC), `witaj.mjs` (moduł JavaScript, który ładuje i inicjalizuje moduł Wasm), `witaj.support.js` (kod pomocniczy) i `witaj.wasm.map` (mapa źródeł; wyłączysz ją flagą `--no-source-maps`). Na stronie HTML ładuje się `witaj.mjs`, a nie bezpośrednio `.wasm`, bo przeglądarka potrzebuje kodu JS, który połączy moduł Wasm z API przeglądarki.

### Przykład 7 — kompilacja na Linuksa z Maca

```console
$ dart compile exe --target-os=linux --target-arch=x64 bin/moja_apka.dart -o moja_apka_linux
Generated: /sciezka/moja_apka/moja_apka_linux
$ file moja_apka_linux
moja_apka_linux: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 2.6.32, ... stripped
```

`file` potwierdza, że powstał plik ELF dla Linuksa x86-64 — gotowy do skopiowania np. na serwer albo do obrazu Dockera.

---

## Typowe pułapki

- **„Nie mogę znaleźć skompilowanego pliku”.** Szukaj obok pliku źródłowego (`bin/`), nie w katalogu bieżącym.
- **`.exe` na Linuksie/macOS.** To nie błąd, tylko konwencja `dart compile`; używaj `-o`.
- **Skompilowany program zachowuje się inaczej niż `dart run`.** Najczęstsze przyczyny: asercje (w `exe` domyślnie wyłączone), stałe `-D` (wkompilowane podczas kompilacji, a nie odczytywane przy uruchomieniu) oraz `dart:mirrors` (niedostępne w AOT).
- **Kopiowanie `exe` na inny system.** Plik z macOS nie zadziała na Linuksie ani odwrotnie — użyj `--target-os` lub skompiluj na systemie docelowym.

---

## Podsumowanie

### Kluczowe wnioski

1. AOT (`exe`, `aot-snapshot`) daje szybki start i niezależność od SDK; JIT (`dart run`, `jit-snapshot`, `kernel`) — szybki cykl programowania.
2. Tylko `exe` jest samodzielny: zawiera środowisko uruchomieniowe, stąd rozmiar kilku MB.
3. `exe` dodaje `.exe` na każdej platformie i zapisuje wynik obok pliku źródłowego; `-o` ustawia dokładną nazwę.
4. `jit-snapshot` uruchamia program podczas kompilacji (przebieg treningowy).
5. `--target-os=linux` pozwala skompilować program na Linuksa z innego systemu (inne systemy docelowe nie są obsługiwane).
6. `js` tworzy `out.js` z mapą źródeł; `wasm` tworzy moduł `.wasm` i ładujący go plik `.mjs` (oraz pliki pomocnicze).

---

**Następny moduł:** [Budowanie aplikacji — dart build](03-dart-build.md)
**Poprzedni moduł:** [dart run — uruchamianie programów](01-dart-run.md)
