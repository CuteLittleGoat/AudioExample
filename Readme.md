# AudioExample

# 🇬🇧 User instructions (EN)

## What AudioExample is for

**AudioExample** is a sample audio repository prepared for the **Audio** module from **WnG_Tools**.

It is meant to show how the Audio app works with an external set of sound files and a prepared `AudioManifest.xlsx` file.

Main Audio app:

`https://cutelittlegoat.github.io/WnG_Tools/Audio/index.html?admin=1`

## What this repository contains

This repository contains example audio files and an example manifest for testing and demonstrating the Audio module.

The sample files come from:

`https://sounds.spriters-resource.com/pc_computer/warhammer40000boltgun/`

Source page:

**The Sounds Resource — Warhammer 40,000: Boltgun — PC / Computer**

The files are used here only as example/demo material for showing how the application loads, filters, groups, and plays sounds.

## How to open the Audio module

- Admin view:  
  `https://cutelittlegoat.github.io/WnG_Tools/Audio/index.html?admin=1`

- User view:  
  `https://cutelittlegoat.github.io/WnG_Tools/Audio/index.html`

The admin view lets you load the manifest, browse sound effects, create favorite lists, rename visible samples with aliases, and prepare the main user view.

The user view is intended for playing already prepared sounds during a session.

## How the manifest works

The Audio app reads data from:

`AudioManifest.xlsx`

The manifest should contain these columns:

- `NazwaSampla` – display name of the sound sample.
- `NazwaPliku` – exact audio filename.
- `LinkDoFolderu` – folder URL/path where the audio file is located.

The app combines `LinkDoFolderu` and `NazwaPliku` to build the final audio file path.

## Folder and tag behavior

The Audio app uses the folder path from `LinkDoFolderu` to create tags and filters.

This means that a folder structure such as:

`Sound Effects / Weapons / Bolter`

can become a visible tag hierarchy in the admin panel.

The tag filters help narrow down long sound lists by category.

## Grouping variants

If several samples have similar names ending with numbers, the app can group them as variants of one base sound.

Example:

- `Explosion 1`
- `Explosion 2`
- `Explosion 3`

may be displayed as one grouped entry with several possible variants.

When played, the app can choose one of the available variants.

## Step-by-step workflow

1. Open the Audio app in admin mode.
2. Click **Load manifest**.
3. The app reads `AudioManifest.xlsx`.
4. Browse the loaded sound list.
5. Use search and tag filters to find useful sounds.
6. Play samples directly from the admin panel.
7. Optionally enter aliases for clearer display names.
8. Add selected sounds to the **Main View** or to custom favorite lists.
9. Open the user view to play the prepared sounds during a session.

## Example use

This repository is intended as a practical example for people who want to prepare their own audio set.

You can copy the structure, replace the example files with your own audio files, and prepare your own `AudioManifest.xlsx`.

Recommended workflow:

1. Create folders for your sound categories.
2. Put audio files into those folders.
3. Add every sound to `AudioManifest.xlsx`.
4. Make sure every row has:
   - sample name,
   - filename,
   - folder path or URL.
5. Open the Audio app and load the manifest.
6. Check whether all sounds play correctly.

## Important rights notice

The example audio files are not original assets of this repository.

They were downloaded from The Sounds Resource page listed above and are included only to demonstrate application behavior.

This repository does not grant any rights, licenses, or permissions to the original audio assets.

All rights to the original game audio, names, brands, and related intellectual property remain with their respective owners.

Do not treat these files as free, public-domain, or commercially reusable assets.

Before using, redistributing, modifying, or publishing any audio files, check the source website rules and the rights of the original copyright holders.

## Replacing the example files

For real projects, replace the example sounds with files you own, created yourself, or are allowed to use.

After replacing files:

1. Update `AudioManifest.xlsx`.
2. Check all filenames.
3. Check all folder links.
4. Load the manifest in the Audio app.
5. Test playback in both admin and user views.

## Notes for maintainers

This repository is only an example data source for the Audio module.

The actual application code lives in:

`WnG_Tools/Audio/`

The sample repository should stay simple and focused on:

- example audio files,
- folder structure,
- `AudioManifest.xlsx`,
- this README file.


# 🇵🇱 Instrukcja dla użytkownika (PL)

## Do czego służy AudioExample

**AudioExample** to przykładowe repozytorium audio przygotowane dla modułu **Audio** z projektu **WnG_Tools**.

Repozytorium ma pokazać, jak aplikacja Audio działa z zewnętrznym zestawem plików dźwiękowych oraz przygotowanym plikiem `AudioManifest.xlsx`.

Główna aplikacja Audio:

`https://cutelittlegoat.github.io/WnG_Tools/Audio/index.html?admin=1`

## Co zawiera to repozytorium

Repozytorium zawiera przykładowe pliki audio oraz przykładowy manifest do testowania i prezentowania działania modułu Audio.

Pliki przykładowe pochodzą ze strony:

`https://sounds.spriters-resource.com/pc_computer/warhammer40000boltgun/`

Strona źródłowa:

**The Sounds Resource — Warhammer 40,000: Boltgun — PC / Computer**

Pliki są użyte tutaj wyłącznie jako materiał przykładowy/demo, żeby pokazać, jak aplikacja ładuje, filtruje, grupuje i odtwarza dźwięki.

## Jak otworzyć moduł Audio

- Widok admina:  
  `https://cutelittlegoat.github.io/WnG_Tools/Audio/index.html?admin=1`

- Widok użytkownika:  
  `https://cutelittlegoat.github.io/WnG_Tools/Audio/index.html`

Widok admina pozwala wczytać manifest, przeglądać efekty dźwiękowe, tworzyć listy ulubionych, nadawać aliasy widocznym próbkom i przygotować główny widok użytkownika.

Widok użytkownika służy do odtwarzania wcześniej przygotowanych dźwięków podczas sesji.

## Jak działa manifest

Aplikacja Audio czyta dane z pliku:

`AudioManifest.xlsx`

Manifest powinien zawierać następujące kolumny:

- `NazwaSampla` – nazwa próbki dźwięku widoczna w aplikacji.
- `NazwaPliku` – dokładna nazwa pliku audio.
- `LinkDoFolderu` – adres lub ścieżka folderu, w którym znajduje się plik audio.

Aplikacja łączy `LinkDoFolderu` i `NazwaPliku`, żeby zbudować końcową ścieżkę do pliku audio.

## Foldery i tagi

Aplikacja Audio używa ścieżki folderu z kolumny `LinkDoFolderu` do tworzenia tagów i filtrów.

Oznacza to, że struktura folderów taka jak:

`Sound Effects / Weapons / Bolter`

może stać się widoczną hierarchią tagów w panelu admina.

Filtry tagów pomagają zawęzić długą listę dźwięków według kategorii.

## Grupowanie wariantów

Jeżeli kilka próbek ma podobne nazwy kończące się numerami, aplikacja może zgrupować je jako warianty jednego dźwięku bazowego.

Przykład:

- `Explosion 1`
- `Explosion 2`
- `Explosion 3`

mogą zostać pokazane jako jedna pozycja z kilkoma wariantami.

Przy odtwarzaniu aplikacja może wybrać jeden z dostępnych wariantów.

## Jak pracować krok po kroku

1. Otwórz aplikację Audio w trybie admina.
2. Kliknij **Wczytaj manifest**.
3. Aplikacja odczyta `AudioManifest.xlsx`.
4. Przejrzyj załadowaną listę dźwięków.
5. Użyj wyszukiwarki i filtrów tagów, żeby znaleźć potrzebne dźwięki.
6. Odtwarzaj próbki bezpośrednio z panelu admina.
7. Opcjonalnie wpisz aliasy, żeby nazwy były czytelniejsze.
8. Dodaj wybrane dźwięki do **Widoku Głównego** albo do własnych list ulubionych.
9. Otwórz widok użytkownika, żeby odtwarzać przygotowane dźwięki podczas sesji.

## Przykładowe użycie

To repozytorium ma być praktycznym przykładem dla osób, które chcą przygotować własny zestaw audio.

Możesz skopiować strukturę, zastąpić przykładowe pliki własnymi dźwiękami i przygotować własny plik `AudioManifest.xlsx`.

Zalecany sposób pracy:

1. Utwórz foldery dla kategorii dźwięków.
2. Umieść pliki audio w tych folderach.
3. Dodaj każdy dźwięk do `AudioManifest.xlsx`.
4. Upewnij się, że każdy wiersz zawiera:
   - nazwę próbki,
   - nazwę pliku,
   - ścieżkę lub adres folderu.
5. Otwórz aplikację Audio i wczytaj manifest.
6. Sprawdź, czy wszystkie dźwięki odtwarzają się poprawnie.

## Ważna informacja o prawach

Przykładowe pliki audio nie są oryginalnymi zasobami tego repozytorium.

Zostały pobrane ze wskazanej wyżej strony The Sounds Resource i są użyte wyłącznie do pokazania działania aplikacji.

To repozytorium nie udziela żadnych praw, licencji ani pozwoleń dotyczących oryginalnych plików audio.

Wszystkie prawa do oryginalnych dźwięków z gry, nazw, marek i powiązanej własności intelektualnej pozostają przy ich właścicielach.

Nie traktuj tych plików jako darmowych, public-domain ani przeznaczonych do użycia komercyjnego.

Przed użyciem, dalszym udostępnianiem, modyfikowaniem albo publikowaniem plików audio sprawdź zasady strony źródłowej oraz prawa pierwotnych właścicieli.

## Podmiana przykładowych plików

W prawdziwych projektach zastąp przykładowe dźwięki plikami, które należą do ciebie, zostały przez ciebie stworzone albo masz prawo ich używać.

Po podmianie plików:

1. Zaktualizuj `AudioManifest.xlsx`.
2. Sprawdź wszystkie nazwy plików.
3. Sprawdź wszystkie linki do folderów.
4. Wczytaj manifest w aplikacji Audio.
5. Przetestuj odtwarzanie w widoku admina i użytkownika.

## Uwagi dla opiekunów repozytorium

To repozytorium jest wyłącznie przykładowym źródłem danych dla modułu Audio.

Właściwy kod aplikacji znajduje się w:

`WnG_Tools/Audio/`

Repozytorium przykładowe powinno pozostać proste i skupione na:

- przykładowych plikach audio,
- strukturze folderów,
- pliku `AudioManifest.xlsx`,
- tym pliku README.
