# Wyspa Przygód — PS4

Projekt gry 2D platformowej z kolorową oprawą low-poly 3D, przygotowywany jako homebrew dla PS4 z użyciem OpenOrbis Toolchain i SDL2-PS4.

## Status

- Przygotowany pakiet źródłowy: v45 (35 plików).
- Lokalne testy źródeł i logiki: 27/27 testów rozgrywki/renderera zaliczonych.
- Kontrole workflow, składni skryptów, metadanych i konfiguracji kontenera zaliczone.
- Kontrole używają mock SDK tam, gdzie jest to wymagane; nie oznacza to kompilacji dla PS4.
- Rzeczywisty plik `EBOOT.BIN` ani `PKG` nie został jeszcze zbudowany ani zweryfikowany.

## Jak uruchomić pełny build

1. Pobierz archiwum [Wyspa_Przygod_GitHub_RepoRoot_v45.zip](https://github.com/lukaszrembisz-glitch/Wyspa-Przygod-PS4/releases) (lub z rozmowy ChatGPT).
2. Wgraj plik o dokładnej nazwie `Wyspa_Przygod_GitHub_RepoRoot_v45.zip` do katalogu głównego tego repozytorium.
3. Po dodaniu archiwum workflow **Import and build Wyspa Przygód PS4** uruchomi się automatycznie. Można go też uruchomić ręcznie w zakładce Actions.

Workflow sprawdzi archiwum, rozpakowuje pełne źródła, uruchomi testy, zbuduje środowisko OpenOrbis w Dockerze i spróbuje utworzyć EBOOT oraz PKG. Wyniki i logi pojawią się w sekcji Artifacts.

## Ważne

Na tę chwilę repozytorium zawiera plik README i workflow przygotowawczy. Pełne źródła v45 nadal trzeba wgrać jako archiwum ZIP. Nie należy traktować konfiguracji CI ani testów mock jako dowodu na działający build PS4.
