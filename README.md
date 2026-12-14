# EGMS_ML

Analiza uczenia maszynowego (ML) danych EGMS — wykrywanie anomalii i analiza osiadania terenu. Główny artefakt to notebook [EGMS_ML.ipynb](EGMS_ML.ipynb).

## Dane

Duże pliki danych nie są trzymane w repozytorium. Pobierz je z Google Drive:

https://drive.google.com/drive/folders/1tpCLYAlr9nLz-Bh_LmRTPVKIbxHTUJPK?usp=sharing

Wymagane pliki:

| Plik | Opis |
| --- | --- |
| `EGMS_clipped_results.csv` | dane wejściowe EGMS (punkty PS) |
| `greece_kriti.gpkg` | obrysy budynków EUBUCCO v0.2 dla Krety |
| `crete_worldcover_2021.tif` | pokrycie terenu ESA WorldCover 2021 |

Plik `EGMS_results.csv` jest generowany przez notebook (wynik pośredni).

## Uruchomienie

Wszystkie ścieżki w notebooku są zastąpione placeholderem `#PATH`. Przed uruchomieniem ustaw `#PATH` na katalog, w którym znajdują się pobrane dane (np. `/content` w Google Colab lub lokalny katalog z danymi).
