# Samouczek narzędzia `dart` (CLI)

Praktyczny samouczek **narzędzia wiersza poleceń `dart`** dostarczanego z Dart SDK: opcje globalne, wszystkie komendy i ich najważniejsze podkomendy — od utworzenia projektu, przez testy i kontrolę jakości, po kompilację, publikację i instalację narzędzi.

> **Wersja SDK:** Wszystkie komendy, flagi i przykłady wyjścia odnoszą się do **Dart SDK 3.14** i zostały zweryfikowane przez faktyczne uruchomienie na wersji **3.14.0** (macOS arm64). Przy innej wersji SDK lub innym systemie wyjście może się nieznacznie różnić (numery wersji pakietów, ścieżki, dodatkowe flagi). W razie wątpliwości sprawdź `dart help <komenda>`.

## Jak korzystać z samouczka

- Moduły są ułożone tak, że każdy korzysta tylko z wiedzy z wcześniejszych. Najlepiej przechodzić je po kolei, wpisując komendy samodzielnie w terminalu.
- Każdy moduł ma tę samą strukturę: **cele nauki → wyjaśnienie → przykłady z prawdziwym wyjściem → typowe pułapki → podsumowanie**.
- Przykładowe wyjścia są prawdziwe; ścieżki zastąpiono `/sciezka/...`, a tokeny `<TOKEN>`.
- Moduł 7.1 łączy wszystko w jeden projekt — możesz zajrzeć do niego na początku, żeby zobaczyć, dokąd zmierzasz.

# Spis treści

## 1. Wprowadzenie

- **1.1** [Wprowadzenie i opcje globalne](01-wprowadzenie/01-wprowadzenie-opcje-globalne.md) — _beginner_ — Składnia wywołań `dart`, sześć opcji globalnych, `dart --version`, `dart help` i ukryte flagi (`dart help -v`), kody wyjścia.

## 2. Projekty

- **2.1** [Tworzenie projektów — dart create](02-projekty/01-dart-create.md) — _beginner_ — Struktura projektu i rola każdego pliku, wzorzec „cienki `bin/`, gruby `lib/`”, pięć szablonów, `--force` i `--[no-]pub`.

## 3. Uruchamianie, kompilacja i budowanie

- **3.1** [dart run — uruchamianie programów](03-uruchamianie-kompilacja/01-dart-run.md) — _intermediate_ — JIT, uruchamianie plików i pakietów (lokalnych i zdalnych), asercje, `-D`, `-e`, `--observe`, kody wyjścia 254/255.
- **3.2** [dart compile — kompilacja do różnych formatów](03-uruchamianie-kompilacja/02-dart-compile.md) — _intermediate_ — JIT vs AOT, sześć formatów wyjściowych z porównaniem rozmiarów, nazwy i położenie wyników, kompilacja na Linuksa (`--target-os`).
- **3.3** [Budowanie aplikacji — dart build](03-uruchamianie-kompilacja/03-dart-build.md) — _intermediate_ — Zasoby kodu i haki budowania (`hook/build.dart`), `dart build cli`, paczka `bundle/`, różnice względem `dart compile`.

## 4. Jakość kodu

- **4.1** [dart analyze — analiza statyczna kodu](04-jakosc-kodu/01-dart-analyze.md) — _intermediate_ — Poziomy ważności, kody wyjścia 0–3, konfiguracja `analysis_options.yaml`, `// ignore:`, `--format=json|machine` dla CI.
- **4.2** [dart format — formatowanie kodu](04-jakosc-kodu/02-dart-format.md) — _intermediate_ — Styl tall i automatyczne przecinki końcowe, wpływ wersji języka, konfiguracja `formatter:`, sprawdzanie w CI.
- **4.3** [dart fix — automatyczne poprawki](04-jakosc-kodu/03-dart-fix.md) — _intermediate_ — `--dry-run`, `--apply`, `--code`, wpływ konfiguracji lintów, bezpieczny przepływ masowych poprawek.
- **4.4** [dart test — uruchamianie testów](04-jakosc-kodu/04-dart-test.md) — _intermediate_ — Czytanie wyników, wybór testów po nazwie i tagach, `dart_test.yaml`, współbieżność, reportery, pokrycie kodu.
- **4.5** [dart migrate — migracja do nowszej wersji SDK](04-jakosc-kodu/05-dart-migrate.md) — _intermediate_ — **Nowość w 3.14.** Wersja języka pakietu, kroki `prepare`/`bump`/`cleanup`, `--target-sdk`.

## 5. Pakiety

- **5.1** [dart pub — podstawy zarządzania pakietami](05-pakiety/01-dart-pub-podstawy.md) — _intermediate_ — Wersjonowanie semantyczne i ograniczenia, `pubspec.yaml` vs `pubspec.lock`, zależności przechodnie, `get`/`add`/`upgrade`/`outdated`/`deps`, `--enforce-lockfile`.
- **5.2** [dart pub — zaawansowane podkomendy](05-pakiety/02-dart-pub-zaawansowane.md) — _advanced_ — Pamięć podręczna, publikacja i `.pubignore`, `bump`, `unpack`, uwierzytelnianie (`login`, `token`), przestrzenie robocze (monorepo).
- **5.3** [Globalne narzędzia — dart pub global, install, installed, uninstall](05-pakiety/03-globalne-narzedzia.md) — _advanced_ — Dwa mechanizmy instalacji i ich techniczne różnice, sekcja `executables`, deskryptory źródeł, `PATH`.

## 6. Narzędzia deweloperskie

- **6.1** [dart doc — generowanie dokumentacji API](06-narzedzia-deweloperskie/01-dart-doc.md) — _intermediate_ — Komentarze `///` i odwołania `[Nazwa]`, publiczne API, ostrzeżenia, `--dry-run`, `--validate-links`.
- **6.2** [Narzędzia diagnostyczne — dart info i dart devtools](06-narzedzia-deweloperskie/02-dart-info-devtools.md) — _intermediate_ — `dart info` i maskowanie danych, DevTools, łączenie z programem przez VM Service.

## 7. Projekt końcowy

- **7.1** [Projekt końcowy — pełny cykl życia narzędzia CLI](07-projekt-koncowy/01-projekt-koncowy.md) — _intermediate_ — Narzędzie `slowa` od `dart create` do `dart install`: testy, bramka jakości, dokumentacja, kompilacja, potok CI oraz ściągawka komend.
