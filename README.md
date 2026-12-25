# marszruta-data

Dane rozkładowe dla Marszruty, androidowej aplikacji o komunikacji miejskiej w Krakowie. Aplikacja sama pobiera je z [najnowszego wydania](https://github.com/latekvo/marszruta-data/releases/latest).

| Plik | Co zawiera |
| --- | --- |
| `manifest.json` | Wersje, zakres dat, rozmiary i sumy SHA-256 pozostałych plików |
| `timetable.bin` | Rozkład jazdy tramwajów i autobusów |
| `speedfield.ksf` | Jak pojazdy poruszają się między przystankami |

Źródło danych: [ZTP w Krakowie](https://www.ztp.krakow.pl), [gtfs.ztp.krakow.pl](https://gtfs.ztp.krakow.pl), licencja [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pl). Dane zostały zmienione: `timetable.bin` to połączone i uproszczone rozkłady GTFS zapisane w innym formacie, z uzupełnionymi dniami, dla których w źródle brakuje kursów, a `speedfield.ksf` wyliczono z pozycji pojazdów (GTFS-RT) i tego rozkładu. Pliki są dostępne na tej samej licencji. Projekt jest niezależny i nie jest powiązany z ZTP.

## English

Timetable data for Marszruta, an Android public transport app for Kraków. The app downloads it from the [latest release](https://github.com/latekvo/marszruta-data/releases/latest) by itself.

| File | What it holds |
| --- | --- |
| `manifest.json` | Versions, date range, sizes and SHA-256 sums of the other files |
| `timetable.bin` | Tram and bus timetable |
| `speedfield.ksf` | How vehicles move between stops |

Data source: [ZTP w Krakowie](https://www.ztp.krakow.pl), [gtfs.ztp.krakow.pl](https://gtfs.ztp.krakow.pl), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changes were made: `timetable.bin` is the GTFS timetables merged, simplified and stored in another format, with days that have no trips in the source filled in, and `speedfield.ksf` is computed from vehicle positions (GTFS-RT) and that timetable. The files are available under the same licence. This project is independent and not affiliated with ZTP.