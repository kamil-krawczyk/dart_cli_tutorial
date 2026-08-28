---
id: "5.3"
title: "Globalne narzędzia — dart pub global, install, installed, uninstall"
difficulty: "advanced"
section: "05-pakiety"
prerequisites:
  - "dart pub — podstawy zarządzania pakietami"
  - "Budowanie aplikacji — dart build"
---

# 5.3 Globalne narzędzia — dart pub global, install, installed, uninstall

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [dart pub — podstawy zarządzania pakietami](01-dart-pub-podstawy.md), [Budowanie aplikacji — dart build](../03-uruchamianie-kompilacja/03-dart-build.md)
- **Cele nauki:**
  1. Zarządzać globalnymi narzędziami za pomocą `dart pub global` (`activate`, `deactivate`, `list`, `run`).
  2. Instalować, wypisywać i usuwać narzędzia komendami `dart install`, `dart installed` i `dart uninstall`.
  3. Rozumieć, czym technicznie różnią się oba mechanizmy i kiedy wybrać który.
  4. Wskazywać źródło pakietu: pub.dev, git, ścieżka lokalna.
  5. Rozumieć rolę zmiennej `PATH` i naprawiać błąd `command not found`.
  6. Przygotować własny pakiet tak, by dało się go zainstalować jako narzędzie (sekcja `executables`).

> Komendy i wyjście zweryfikowano na **Dart SDK 3.14.0** (macOS). Przykłady używają lokalnego pakietu `powitaj`, żeby można je było odtworzyć bez sieci; dla pakietów z pub.dev polecenia działają tak samo.

---

## Sekcja wyjaśniająca

Globalne narzędzia to pakiety z plikami wykonywalnymi, które chcesz uruchamiać z **dowolnego katalogu**, a nie tylko w jednym projekcie — np. generatory kodu, narzędzia do analizy czy własne skrypty firmowe. Dart oferuje dwa mechanizmy:

| | `dart pub global activate` | `dart install` |
|---|---|---|
| Co trafia na `PATH` | mały skrypt powłoki wywołujący `dart pub global run` | samodzielny plik wykonywalny skompilowany AOT (przez `dart build cli`) |
| Czy potrzebny Dart SDK do uruchomienia | tak | nie |
| Szybkość startu | wolniejsza (VM + snapshot) | natychmiastowa |
| Katalog plików wykonywalnych (macOS/Linux) | `~/.pub-cache/bin` | macOS: `~/Library/Application Support/Dart/install/bin` |
| Zależność od wersji SDK | po aktualizacji SDK narzędzie jest automatycznie przekompilowywane | skompilowane raz; zaktualizujesz ponownym `dart install` |
| Obsługa zasobów kodu (kod natywny) | nie | tak (dzięki `dart build`) |

`dart install` to nowszy mechanizm i zalecany sposób instalowania narzędzi CLI. `dart pub global` wciąż jest przydatny, np. do szybkiego uruchamiania narzędzi przez `dart pub global run` bez modyfikowania `PATH`.

### Jak przygotować pakiet-narzędzie

Pliki wykonywalne pakietu to pliki `.dart` w katalogu `bin/`. Które z nich trafią na `PATH`, decyduje sekcja `executables` w `pubspec.yaml`:

```yaml
name: powitaj
version: 1.0.0
environment:
  sdk: ^3.14.0
executables:
  powitaj:              # komenda "powitaj" uruchamia bin/powitaj.dart
  # pw: powitaj         # komenda "pw" uruchamiałaby bin/powitaj.dart
```

```dart
// bin/powitaj.dart
void main(List<String> args) => print('Czesc, ${args.isEmpty ? "swiecie" : args.first}!');
```

Bez sekcji `executables` `dart install` instaluje wszystkie pliki `bin/*.dart`, a `dart pub global activate` nie umieszcza na `PATH` niczego (narzędzie da się wtedy uruchomić tylko przez `dart pub global run`).

### `dart pub global`

| Podkomenda | Składnia | Przeznaczenie |
|------------|----------|---------------|
| `activate` | `dart pub global activate <pakiet> [ograniczenie]` | Aktywuje pakiet globalnie i tworzy skrypty w `~/.pub-cache/bin`. |
| `deactivate` | `dart pub global deactivate <pakiet>` | Usuwa aktywowany pakiet i jego skrypty. |
| `list` | `dart pub global list` | Wypisuje aktywowane pakiety i ich wersje. |
| `run` | `dart pub global run <pakiet>[:<plik>] [args]` | Uruchamia plik wykonywalny aktywowanego pakietu — nie wymaga `PATH`. |

Źródło dla `activate` wybiera się flagą `-s`/`--source`: `hosted` (domyślnie, pub.dev), `git` (z `--git-path`, `--git-ref`) lub `path`. Inne flagi: `-x <plik>` (umieść na `PATH` tylko wskazane pliki), `--no-executables`, `--overwrite`.

### `dart install`, `dart installed`, `dart uninstall`

| Komenda | Składnia | Przeznaczenie |
|---------|----------|---------------|
| `install` | `dart install <pakiet>[@<deskryptor>]` | Kompiluje i instaluje narzędzie; ponowna instalacja tego samego pakietu je nadpisuje (tak się aktualizuje narzędzie). |
| `installed` | `dart installed [-a]` | Wypisuje zainstalowane narzędzia; `-a`/`--all` także nieaktywne (ich pliki są na dysku, ale nie na `PATH`). |
| `uninstall` | `dart uninstall <pakiet>` | Usuwa wszystkie zainstalowane wersje pakietu i jego pliki wykonywalne. |

Flaga `--overwrite` w `dart install` pozwala nadpisać plik wykonywalny o tej samej nazwie, który należy do **innego** pakietu (bez niej taki konflikt nie zostanie rozstrzygnięty).

Deskryptor po `@` ma tę samą składnię co w `dart run` i `dart pub add`:

```text
dart install <pkg>
dart install <pkg>@^3.0.0
dart install '<pkg>@{hosted: https://pub.dev, version: ^3.0.0}'
dart install '<pkg>@{git: {url: https://github.com/<owner>/<repo>, path: <path>}}'
dart install '<pkg>@{path: /path/to/<pkg>}'
```

### Zmienna `PATH`

Powłoka szuka komend w katalogach wymienionych w zmiennej `PATH`. Jeśli katalogu z narzędziami tam nie ma, Dart wypisze po instalacji ostrzeżenie, a wywołanie narzędzia po nazwie zakończy się błędem `command not found`. Rozwiązanie — dopisanie katalogu w pliku konfiguracyjnym powłoki (`~/.zshrc`, `~/.bashrc`), np.:

```sh
export PATH="$PATH":"$HOME/.pub-cache/bin"
export PATH="$PATH":"$HOME/Library/Application Support/Dart/install/bin"
```

Po zmianie otwórz nowy terminal (albo wykonaj `source ~/.zshrc`). Sprawdzisz efekt komendą `which powitaj`.

---

## Przykłady użycia

### Przykład 1 — `dart pub global activate` z lokalnej ścieżki

```console
$ dart pub global activate --source path ./powitaj
Resolving dependencies in `./powitaj`...
Downloading packages...
Got dependencies in `./powitaj`!
Installed executable powitaj.
Warning: Pub installs executables into $HOME/.pub-cache/bin, which is not on your path.
You can fix that by adding this to your shell's config file (.zshrc, .bashrc, .bash_profile, etc.):

  export PATH="$PATH":"$HOME/.pub-cache/bin"

Activated powitaj 1.0.0 at path "/sciezka/powitaj".

$ dart pub global list
powitaj 1.0.0 at path "/sciezka/powitaj"
```

Uruchomienie bez względu na `PATH`:

```console
$ dart pub global run powitaj Ala
Czesc, Ala!
```

Zajrzyjmy, co faktycznie trafiło do `~/.pub-cache/bin`:

```console
$ tail -5 ~/.pub-cache/bin/powitaj
# Package: powitaj
# Version: 1.0.0
# Executable: powitaj
# Script: powitaj
dart pub global run powitaj:powitaj "$@"
```

To tylko skrypt, który woła `dart pub global run` — dlatego do działania potrzebny jest zainstalowany Dart. Pakiet z pub.dev aktywujesz analogicznie: `dart pub global activate <pakiet>`.

```console
$ dart pub global deactivate powitaj
Deactivated package powitaj 1.0.0 at path "/sciezka/powitaj".
```

### Przykład 2 — `dart install` z lokalnej ścieżki

```console
$ dart install 'powitaj@{path: /sciezka/powitaj}'
Compiling powitaj...
Generating snapshot for powitaj...
Generated: /var/folders/.../build/bundle/bin/powitaj
Installed: /Users/<user>/Library/Application Support/Dart/install/bin/powitaj
'Warning: Dart installs executables into $HOME/Library/Application Support/Dart/install/bin, which is not on your path.
You can fix that by adding this to your shell's config file (.zshrc, .bashrc, .bash_profile, etc.):

  export PATH="$PATH":"$HOME/Library/Application Support/Dart/install/bin"
```

Komunikaty `Compiling...` / `Generating snapshot...` / `Generated:` to dokładnie wyjście `dart build cli` (moduł 3.3) — `dart install` buduje paczkę w katalogu tymczasowym i kopiuje wynik. (Apostrof na początku wiersza z ostrzeżeniem to drobny błąd kosmetyczny w wyjściu SDK 3.14.0.)

Tym razem to prawdziwy plik binarny:

```console
$ file "$HOME/Library/Application Support/Dart/install/bin/powitaj"
.../powitaj: Mach-O 64-bit executable arm64
$ "$HOME/Library/Application Support/Dart/install/bin/powitaj" Kamil
Czesc, Kamil!
```

### Przykład 3 — `dart installed` i `dart uninstall`

```console
$ dart installed
powitaj 1.0.0 from "/sciezka/powitaj" at 2026-11-28 21:29:14.814319

$ dart uninstall powitaj
Deleting /Users/<user>/Library/Application Support/Dart/install/bin/powitaj
Deleting /Users/<user>/Library/Application Support/Dart/install/app-bundles/powitaj/local/

$ dart installed
No Dart CLI tools installed.

$ dart uninstall powitaj
Did not find any packages named "powitaj".
$ echo $?
255
```

Wyjście `dart uninstall` pokazuje strukturę instalacji: plik na `PATH` (`install/bin/`) i paczka aplikacji (`install/app-bundles/<pakiet>/<źródło>/`). Dla pakietów z pub.dev zamiast `local` pojawi się katalog `hosted/<wersja>`.

---

## Typowe pułapki

- **`command not found` po instalacji.** Katalog z narzędziami nie jest na `PATH` — przeczytaj ostrzeżenie wypisane po instalacji i dopisz wskazaną linię do konfiguracji powłoki.
- **Ten sam pakiet obydwoma mechanizmami.** Narzędzie aktywowane przez `pub global` i zainstalowane przez `dart install` trafia do dwóch różnych katalogów; wywoła się to, którego katalog jest wcześniej w `PATH`. Wybierz jeden mechanizm.
- **Narzędzie `dart install` nie widzi nowej wersji pakietu lokalnego.** Plik jest skompilowany w momencie instalacji — po zmianach w kodzie uruchom `dart install` ponownie.
- **Brak sekcji `executables`.** `dart pub global activate` nie umieści wtedy niczego na `PATH`.

---

## Podsumowanie

### Kluczowe wnioski

1. `dart pub global` (`activate`, `deactivate`, `list`, `run`) tworzy w `~/.pub-cache/bin` skrypty wywołujące `dart pub global run` — wymagają zainstalowanego Darta.
2. `dart install` kompiluje narzędzie przez `dart build cli` i instaluje samodzielny plik wykonywalny; `dart installed` wypisuje narzędzia, `dart uninstall` je usuwa.
3. Źródło pakietu wskazuje się deskryptorem `<pakiet>@<deskryptor>` (wersja, `hosted`, `git`, `path`) lub flagą `-s` w `pub global activate`.
4. Pliki trafiające na `PATH` określa sekcja `executables` w `pubspec.yaml`.
5. Katalog z narzędziami musi być w `PATH`, inaczej wywołanie po nazwie kończy się `command not found`; `dart pub global run` działa niezależnie od `PATH`.

---

**Następny moduł:** [dart doc — generowanie dokumentacji API](../06-narzedzia-deweloperskie/01-dart-doc.md)
**Poprzedni moduł:** [dart pub — zaawansowane podkomendy](02-dart-pub-zaawansowane.md)
