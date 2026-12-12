# AudioExample

# 🇬🇧 User instructions (EN)

## What AudioExample is for

**AudioExample** is a sample audio repository prepared for the **Audio** module from **WnG_Tools**.

It is meant to show how the Audio app works with external sets of sound files and a prepared `AudioManifest.xlsx` file.

Main Audio app:

https://cutelittlegoat.github.io/WnG_Tools/Audio/index.html?admin=1

## What this repository contains

This repository contains example audio files and a manifest for testing and demonstrating the Audio module.

The audio files are organized into separate directories according to their sources.

### Audio sources

| Directory | Source |
|---|---|
| `WH40k_Boltgun` | The Sounds Resource — Warhammer 40,000: Boltgun |
| `Steam_stevencortez` | Steam Community — Workshop |

#### WH40k_Boltgun

Audio files obtained from The Sounds Resource — Warhammer 40,000: Boltgun — PC / Computer.

Source page:

https://sounds.spriters-resource.com/pc_computer/warhammer40000boltgun/

#### Steam_stevencortez

Audio files obtained from a Steam Community Workshop publication.

Source page:

https://steamcommunity.com/sharedfiles/filedetails/?id=2932499382

The files are included as example/demo material for showing how the application loads, filters, groups, and plays sounds.

## Repository structure

- `WH40k_Boltgun/` — audio files from Warhammer 40,000: Boltgun.
- `Steam_stevencortez/` — audio files obtained from Steam Community Workshop.
- `AudioManifest.xlsx` — manifest containing audio file metadata.
- `Readme.md` — repository documentation and user instructions.

Each audio directory may contain multiple nested subdirectories used to organize sound effects into categories and groups.

## How to open the Audio module

- **Admin view:**  
  https://cutelittlegoat.github.io/WnG_Tools/Audio/index.html?admin=1

- **User view:**  
  https://cutelittlegoat.github.io/WnG_Tools/Audio/index.html

The admin view lets you load the manifest, browse sound effects, create favorite lists, rename visible samples with aliases, and prepare the main user view.

The user view is intended for playing already prepared sounds during a session.

## How the manifest works

The Audio app reads data from:

`AudioManifest.xlsx`

The manifest should contain the following columns:

| Column | Description |
|---|---|
| `NazwaSampla` | Display name of the sound sample. |
| `NazwaPliku` | Exact audio filename, including its extension. |
| `LinkDoFolderu` | Folder URL or path where the audio file is located. |

The app combines `LinkDoFolderu` and `NazwaPliku` to build the final audio file path.

Only audio files included in the manifest are available through the application.

Adding new audio files to the repository requires updating the manifest accordingly.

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

These samples may be displayed as one grouped entry with several possible variants.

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

This repository is intended as a practical example for people who want to prepare their own audio sets.

You can copy the structure, replace the example files with your own audio files, and prepare your own `AudioManifest.xlsx`.

Recommended workflow:

1. Create folders for your sound categories.
2. Put audio files into those folders.
3. Add every sound to `AudioManifest.xlsx`.
4. Make sure every row contains:
   - sample name,
   - filename,
   - folder path or URL.
5. Open the Audio app and load the manifest.
6. Check whether all sounds play correctly.

## Adding new audio collections

Additional audio collections can be added to the repository as separate directories.

When adding a new collection:

1. Create a dedicated directory for the collection.
2. Preserve or organize its internal folder structure.
3. Upload the audio files.
4. Add the corresponding entries to `AudioManifest.xlsx`.
5. Document the original source in the **Audio sources** section of this README.
6. Verify all filenames and folder URLs.
7. Test audio playback in the application.

## Important rights notice

The example audio files are not original assets created by the author of this repository.

They were obtained from the external sources listed in the **Audio sources** section and are included for demonstration purposes.

This repository does not grant any rights, licenses, or permissions to the original audio assets.

All rights to the original audio files, music, sound effects, game assets, names, brands, and related intellectual property remain with their respective copyright holders.

The availability of these files in this repository does not mean that they are public-domain, freely redistributable, or commercially reusable assets.

Attribution and non-commercial use do not replace any permissions required from the original copyright holders.

Before using, redistributing, modifying, or publishing any audio files, check the original source, its applicable terms of use, and the rights of the respective copyright holders.

## Replacing the example files

For real projects, replace the example sounds with files you own, created yourself, or are allowed to use.

After replacing files:

1. Update `AudioManifest.xlsx`.
2. Check all filenames.
3. Check all folder links.
4. Load the manifest in the Audio app.
5. Test playback in both admin and user views.

## Notes for maintainers

This repository is an example data source for the Audio module.

The actual application code lives in:

`WnG_Tools/Audio/`

Main project repository:

https://github.com/CuteLittleGoat/WnG_Tools

The sample repository should remain focused on:

- example audio collections,
- organized folder structures,
- `AudioManifest.xlsx`,
- documentation of audio sources,
- this README file.

---

# 🇵🇱 Instrukcja dla użytkownika (PL)

## Do czego służy AudioExample

**AudioExample** to przykładowe repozytorium audio przygotowane dla modułu **Audio** z projektu **WnG_Tools**.

Repozytorium ma pokazać, jak aplikacja Audio działa z zewnętrznymi zestawami plików dźwiękowych oraz przygotowanym plikiem `AudioManifest.xlsx`.

Główna aplikacja Audio:

https://cutelittlegoat.github.io/WnG_Tools/Audio/index.html?admin=1

## Co zawiera to repozytorium

Repozytorium zawiera przykładowe pliki audio oraz manifest do testowania i prezentowania działania modułu Audio.

Pliki dźwiękowe zostały uporządkowane w osobnych katalogach według źródeł ich pochodzenia.

### Źródła plików dźwiękowych

| Katalog | Źródło |
|---|---|
| `WH40k_Boltgun` | The Sounds Resource — Warhammer 40,000: Boltgun |
| `Steam_stevencortez` | Steam Community — Warsztat Steam |

#### WH40k_Boltgun

Pliki dźwiękowe pozyskane ze strony The Sounds Resource — Warhammer 40,000: Boltgun — PC / Computer.

Strona źródłowa:

https://sounds.spriters-resource.com/pc_computer/warhammer40000boltgun/

#### Steam_stevencortez

Pliki dźwiękowe pozyskane z publikacji udostępnionej w Warsztacie Społeczności Steam.

Strona źródłowa:

https://steamcommunity.com/sharedfiles/filedetails/?id=2932499382

Pliki zostały zamieszczone jako materiał przykładowy i demonstracyjny, pokazujący, jak aplikacja ładuje, filtruje, grupuje i odtwarza dźwięki.

## Struktura repozytorium

- `WH40k_Boltgun/` — pliki dźwiękowe z gry Warhammer 40,000: Boltgun.
- `Steam_stevencortez/` — pliki dźwiękowe pozyskane z Warsztatu Społeczności Steam.
- `AudioManifest.xlsx` — manifest zawierający metadane plików dźwiękowych.
- `Readme.md` — dokumentacja repozytorium i instrukcja użytkownika.

Każdy katalog audio może zawierać wiele zagnieżdżonych podkatalogów służących do organizowania efektów dźwiękowych według kategorii i grup.

## Jak otworzyć moduł Audio

- **Widok administratora:**  
  https://cutelittlegoat.github.io/WnG_Tools/Audio/index.html?admin=1

- **Widok użytkownika:**  
  https://cutelittlegoat.github.io/WnG_Tools/Audio/index.html

Widok administratora pozwala wczytać manifest, przeglądać efekty dźwiękowe, tworzyć listy ulubionych, nadawać aliasy widocznym próbkom i przygotować główny widok użytkownika.

Widok użytkownika służy do odtwarzania wcześniej przygotowanych dźwięków podczas sesji.

## Jak działa manifest

Aplikacja Audio czyta dane z pliku:

`AudioManifest.xlsx`

Manifest powinien zawierać następujące kolumny:

| Kolumna | Opis |
|---|---|
| `NazwaSampla` | Nazwa próbki dźwięku widoczna w aplikacji. |
| `NazwaPliku` | Dokładna nazwa pliku audio wraz z rozszerzeniem. |
| `LinkDoFolderu` | Adres URL lub ścieżka folderu, w którym znajduje się plik audio. |

Aplikacja łączy `LinkDoFolderu` i `NazwaPliku`, żeby zbudować końcową ścieżkę do pliku audio.

W aplikacji dostępne są wyłącznie pliki dźwiękowe uwzględnione w manifeście.

Dodanie nowych plików audio do repozytorium wymaga odpowiedniej aktualizacji manifestu.

## Foldery i tagi

Aplikacja Audio używa ścieżki folderu z kolumny `LinkDoFolderu` do tworzenia tagów i filtrów.

Oznacza to, że struktura folderów taka jak:

`Sound Effects / Weapons / Bolter`

może stać się widoczną hierarchią tagów w panelu administratora.

Filtry tagów pomagają zawęzić długą listę dźwięków według kategorii.

## Grupowanie wariantów

Jeżeli kilka próbek ma podobne nazwy kończące się numerami, aplikacja może zgrupować je jako warianty jednego dźwięku bazowego.

Przykład:

- `Explosion 1`
- `Explosion 2`
- `Explosion 3`

Próbki mogą zostać pokazane jako jedna pozycja z kilkoma wariantami.

Przy odtwarzaniu aplikacja może wybrać jeden z dostępnych wariantów.

## Jak pracować krok po kroku

1. Otwórz aplikację Audio w trybie administratora.
2. Kliknij **Wczytaj manifest**.
3. Aplikacja odczyta `AudioManifest.xlsx`.
4. Przejrzyj załadowaną listę dźwięków.
5. Użyj wyszukiwarki i filtrów tagów, żeby znaleźć potrzebne dźwięki.
6. Odtwarzaj próbki bezpośrednio z panelu administratora.
7. Opcjonalnie wpisz aliasy, żeby nazwy były czytelniejsze.
8. Dodaj wybrane dźwięki do **Widoku Głównego** albo do własnych list ulubionych.
9. Otwórz widok użytkownika, żeby odtwarzać przygotowane dźwięki podczas sesji.

## Przykładowe użycie

To repozytorium ma być praktycznym przykładem dla osób, które chcą przygotować własne zestawy audio.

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

## Dodawanie nowych kolekcji audio

Kolejne kolekcje plików dźwiękowych mogą być dodawane do repozytorium jako osobne katalogi.

Podczas dodawania nowej kolekcji:

1. Utwórz osobny katalog dla kolekcji.
2. Zachowaj lub uporządkuj jej wewnętrzną strukturę folderów.
3. Prześlij pliki dźwiękowe.
4. Dodaj odpowiednie wpisy do `AudioManifest.xlsx`.
5. Udokumentuj oryginalne źródło plików w sekcji **Źródła plików dźwiękowych** niniejszego README.
6. Zweryfikuj wszystkie nazwy plików i adresy katalogów.
7. Przetestuj odtwarzanie dźwięków w aplikacji.

## Ważna informacja o prawach autorskich

Przykładowe pliki audio nie są oryginalnymi zasobami stworzonymi przez autora tego repozytorium.

Zostały pozyskane z zewnętrznych źródeł wymienionych w sekcji **Źródła plików dźwiękowych** i zamieszczone w celach demonstracyjnych.

To repozytorium nie udziela żadnych praw, licencji ani pozwoleń dotyczących oryginalnych zasobów audio.

Wszystkie prawa do oryginalnych plików dźwiękowych, muzyki, efektów dźwiękowych, zasobów gier, nazw, marek i powiązanej własności intelektualnej pozostają przy ich odpowiednich właścicielach.

Dostępność plików w tym repozytorium nie oznacza, że znajdują się one w domenie publicznej, mogą być swobodnie rozpowszechniane lub wykorzystywane komercyjnie.

Wskazanie źródła oraz niekomercyjny charakter wykorzystania nie zastępują wymaganych zgód właścicieli praw autorskich.

Przed użyciem, dalszym udostępnianiem, modyfikowaniem albo publikowaniem plików audio należy sprawdzić oryginalne źródło, obowiązujące warunki korzystania z niego oraz prawa odpowiednich właścicieli praw autorskich.

## Podmiana przykładowych plików

W prawdziwych projektach zastąp przykładowe dźwięki plikami, które należą do ciebie, zostały przez ciebie stworzone albo masz prawo ich używać.

Po podmianie plików:

1. Zaktualizuj `AudioManifest.xlsx`.
2. Sprawdź wszystkie nazwy plików.
3. Sprawdź wszystkie linki do folderów.
4. Wczytaj manifest w aplikacji Audio.
5. Przetestuj odtwarzanie w widoku administratora i użytkownika.

## Uwagi dla opiekunów repozytorium

To repozytorium jest przykładowym źródłem danych dla modułu Audio.

Właściwy kod aplikacji znajduje się w:

`WnG_Tools/Audio/`

Repozytorium głównego projektu:

https://github.com/CuteLittleGoat/WnG_Tools

Repozytorium przykładowe powinno pozostać skupione na:

- przykładowych kolekcjach plików audio,
- uporządkowanej strukturze katalogów,
- pliku `AudioManifest.xlsx`,
- dokumentacji źródeł plików dźwiękowych,
- niniejszym pliku README.
