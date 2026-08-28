---
id: "6.2"
title: "Narzędzia diagnostyczne — dart info i dart devtools"
difficulty: "intermediate"
section: "06-narzedzia-deweloperskie"
prerequisites:
  - "dart run — uruchamianie programów"
---

# 6.2 Narzędzia diagnostyczne — dart info i dart devtools

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [dart run — uruchamianie programów](../03-uruchamianie-kompilacja/01-dart-run.md)
- **Cele nauki:**
  1. Zbierać informacje diagnostyczne komendą `dart info` i rozumieć jej podkomendy `dump` i `record-performance`.
  2. Bezpiecznie udostępniać wyjście `dart info` (maskowanie ścieżek, przegląd danych).
  3. Uruchamiać DevTools komendą `dart devtools` i stosować jej opcje (`--port`, `--[no-]launch-browser`, `--machine`, `--version`).
  4. Podłączać DevTools do działającego programu uruchomionego z `--observe`.

> Komendy i wyjście zweryfikowano na **Dart SDK 3.14.0** (macOS arm64, DevTools 2.61.0).

---

## Sekcja wyjaśniająca — `dart info`

`dart info` wypisuje **informacje diagnostyczne o zainstalowanych narzędziach**: wersję SDK, system operacyjny, ustawienia regionalne, dane bieżącego projektu (ograniczenie SDK, zależności) oraz listę działających procesów narzędzi Dart z ich zużyciem pamięci. Główne zastosowanie: dołączanie do zgłoszeń błędów (np. w repozytorium `dart-lang/sdk`), żeby osoba analizująca problem znała Twoje środowisko.

**Składnia:** `dart info [<subcommand>] [arguments]`

| Podkomenda | Opis |
|------------|------|
| `dump` *(domyślna)* | Wypisuje informacje diagnostyczne. `dart info` ≡ `dart info dump`. |
| `record-performance` | Nagrywa dane o wydajności działających procesów narzędzi Dart (np. serwera analizy używanego przez edytor). Służy do diagnozowania wolnego działania samych narzędzi — wynik dołącza się do zgłoszenia błędu. |

Opcja `dump`:

| Flaga | Opis | Wartość domyślna |
|-------|------|------------------|
| `--[no-]remove-file-paths` | Zastępuje ścieżki plików w liście procesów symbolem `<path>`. | włączona |

> ⚠️ **Prywatność.** Mimo maskowania ścieżek wyjście `dart info` może zawierać nazwy projektów, listę zależności, wersję systemu, ustawienia regionalne i argumenty uruchomionych procesów. **Zanim opublikujesz wyjście, przejrzyj je i usuń to, czego nie chcesz ujawniać.** Komenda przypomina o tym w pierwszych wierszach.

---

## Sekcja wyjaśniająca — `dart devtools`

**DevTools** to zestaw narzędzi w przeglądarce do analizy działającej aplikacji Dart (i Fluttera): debugger, profiler CPU, analiza pamięci, inspektor sieci, logi. DevTools łączy się z aplikacją przez **VM Service** — usługę, którą maszyna wirtualna udostępnia po uruchomieniu programu z `dart run --observe` (moduł 3.1).

**Składnia:** `dart devtools [arguments] [service protocol uri]`

Ostatni argument (opcjonalny) to adres VM Service działającej aplikacji. Bez niego DevTools startuje bez połączenia — adres można wtedy wkleić w interfejsie.

| Flaga | Opis | Wartość domyślna |
|-------|------|------------------|
| `--host=<host>` | Nazwa hosta, na którym serwowane jest DevTools. | `localhost` |
| `--port=<port>` | Port serwera; `0` = dowolny wolny port. | `9100` |
| `--[no-]launch-browser` | Czy automatycznie otworzyć przeglądarkę. | włączone (wyłączone w trybie `--machine`) |
| `--machine` | Komunikaty w formacie JSON — dla innych narzędzi (np. wtyczek edytorów). | wyłączone |
| `--version` | Wypisuje wersję DevTools. | — |

Więcej opcji (np. `--record-memory-profile`) pokazuje `dart devtools --help`.

---

## Przykłady użycia

### Przykład 1 — `dart info` w katalogu projektu

```console
$ dart info
If providing this information as part of reporting a bug, please review the information
below to ensure it only contains things you're comfortable posting publicly.

#### General info

- Dart 3.14.0 (stable) (Wed Nov 4 16:28:39 2026 -0800) on "macos_arm64"
- on macos / Version 27.2.1 (Build 26B131)
- locale is en-PL

#### Project info

- sdk constraint: '^3.14.0'
- dependencies: path
- dev_dependencies: lints, test

#### Process info

No Dart processes found.
```

Wynik jest w Markdownie — można go wkleić bezpośrednio do zgłoszenia na GitHubie. Sekcja „Project info” pojawia się tylko w katalogu pakietu.

### Przykład 2 — działające procesy i maskowanie ścieżek

Gdy w tle działa program Dart (np. `dart run czekaj.dart`), pojawia się on w tabeli procesów:

```console
$ dart info
...
#### Process info

| Memory |  CPU | Elapsed time | Command line                                                                            |
| -----: | ---: | -----------: | --------------------------------------------------------------------------------------- |
| 168 MB | 0.0% |        00:03 | dartvm --resolved_executable_name=<path>/dart --executable_name=<path>/dart czekaj.dart |
```

Ścieżki zastąpiono `<path>`. Z `--no-remove-file-paths` zobaczysz pełne ścieżki (np. `/opt/homebrew/share/flutter/bin/cache/dart-sdk/bin/dartvm ...`) — przydatne lokalnie, ale nie do publikowania. Widać też ciekawostkę: program uruchomiony przez `dart run` działa w procesie `dartvm`. Jeśli otwarty jest edytor, w tabeli zobaczysz również serwer analizy (`dart language-server`), który często zużywa najwięcej pamięci.

### Przykład 3 — DevTools na własnym porcie, bez przeglądarki

```console
$ dart devtools --port 8080 --no-launch-browser
Serving DevTools at http://127.0.0.1:8080.

          Hit ctrl-c to terminate the server.
```

Serwer działa, dopóki go nie przerwiesz (Ctrl+C). Adres otwórz ręcznie w przeglądarce.

### Przykład 4 — tryb maszynowy

```console
$ dart devtools --machine --port 0
{"event":"server.dtdStarted","params":{"uri":"ws://127.0.0.1:51979/<TOKEN>="}}
{"event":"server.started","method":"server.started","params":{"host":"127.0.0.1","port":51981,"pid":28089,"protocolVersion":"1.2.0"}}
```

Każdy wiersz to zdarzenie JSON. `--port 0` wybrał losowy wolny port (`51981`), a zdarzenie `server.started` informuje o nim program nadrzędny — tak edytory uruchamiają DevTools w tle.

### Przykład 5 — podłączenie DevTools do programu

W pierwszym terminalu:

```console
$ dart run --observe dlugi.dart
The Dart VM service is listening on http://127.0.0.1:8181/<TOKEN>=/
The Dart DevTools debugger and profiler is available at: http://127.0.0.1:8181/<TOKEN>=/devtools/?uri=ws://127.0.0.1:8181/<TOKEN>=/ws
...
```

Najprościej otworzyć drugi adres — VM Service sam serwuje DevTools. Alternatywnie w drugim terminalu:

```console
$ dart devtools http://127.0.0.1:8181/<TOKEN>=/
```

DevTools otworzy się już połączony z programem. Dzięki temu, że `--observe` wstrzymuje program przy wyjściu, zdążysz obejrzeć np. profil pamięci nawet krótko działającego programu.

### Przykład 6 — wersja DevTools

```console
$ dart devtools --version
Dart DevTools version 2.61.0
```

---

## Typowe pułapki

- **Wklejanie `dart info --no-remove-file-paths` do publicznego zgłoszenia.** Pełne ścieżki mogą ujawnić nazwę użytkownika i strukturę katalogów. Domyślne maskowanie jest włączone nie bez powodu.
- **„DevTools nie widzi mojego programu”.** Program musi być uruchomiony z `--observe` (lub `--enable-vm-service`), a adres musi zawierać token uwierzytelniający z komunikatu VM Service.
- **Port zajęty.** Jeśli `9100` lub `8181` jest zajęty, podaj inny (`--port`, `--observe=<port>`) lub `0` dla DevTools.

---

## Podsumowanie

### Kluczowe wnioski

1. `dart info` (domyślnie `dump`) wypisuje w Markdownie informacje o SDK, systemie, projekcie i procesach Dart; `record-performance` nagrywa dane o wydajności narzędzi.
2. Ścieżki są domyślnie maskowane (`--[no-]remove-file-paths`), ale przed publikacją wyjście i tak trzeba przejrzeć.
3. `dart devtools` uruchamia DevTools (domyślnie port `9100`); `--no-launch-browser` nie otwiera przeglądarki, `--machine` wypisuje zdarzenia JSON, `--version` podaje wersję.
4. DevTools łączy się z programem przez VM Service, które włącza `dart run --observe`.

---

**Następny moduł:** [Projekt końcowy — pełny cykl życia narzędzia CLI](../07-projekt-koncowy/01-projekt-koncowy.md)
**Poprzedni moduł:** [dart doc — generowanie dokumentacji API](01-dart-doc.md)
