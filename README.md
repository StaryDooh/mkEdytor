# mkEdytor ✍️

**mkEdytor** to prosty w obsłudze edytor tekstu, stworzony z myślą o dzieciach klas 1-3 oraz celach edukacyjnych. Program jest idealnym narzędziem dla uczniów stawiających pierwsze kroki w nauce pisania i formatowania dokumentów na komputerze.
Pobierz: [Releases](https://github.com/StaryDooh/mkEdytor/releases/)

## ✨ Najważniejsze funkcje

* **Przyjazny interfejs:** Duże, intuicyjne ikony i przejrzysty układ menu.
* **Pełne formatowanie:**
    * Wybór czcionki i płynna zmiana rozmiaru tekstu.
    * Zmiana koloru czcionki (🎨).
    * Style tekstu: pogrubienie (Ctrl+B), pochylenie (Ctrl+I) i podkreślenie (Ctrl+U).
* **Listy i akapity:**
    * Obsługa list punktowanych i numerowanych (z poprawionym formatowaniem znaków wypunktowania).
    * Wyrównywanie tekstu: do lewej, do prawej, środkowanie oraz justowanie.
* **Własny format dokumentów `.mked`:** Praca jest zapisywana razem z całym formatowaniem w pliku `.mked`. Dzięki temu dziecko nie straci przypadkiem kolorów i pogrubień, wybierając zły format zapisu.
* **Eksport dokumentów** (menu *Plik*):
    * `.odt` (standard LibreOffice / OpenOffice)
    * `.html` (strona internetowa)
    * `.pdf` (dokument gotowy do wydruku)
* **Czyste wklejanie:** Tekst wklejony z przeglądarki lub innego programu trafia do dokumentu bez obcego formatowania (czcionek, kolorów, tła, tabel, obrazków) – przyjmuje formatowanie ustawione w mkEdytorze. Tekst kopiowany w obrębie mkEdytora zachowuje swoje formatowanie.
* **Import starszych plików:** Pliki `.html` i `.txt` (np. zapisane w wersjach 1.x) można otworzyć poleceniem *Plik → Otwórz*. Oryginał nie jest nadpisywany – po zapisaniu powstaje nowy dokument `.mked`.
* **Integracja z systemem:** mkEdytor jest domyślnym programem dla plików `.mked` – wystarczy dwukrotnie kliknąć dokument, aby go otworzyć. Jeśli pliki `.mked` otwierają się w innym programie, mkEdytor przy starcie zaproponuje naprawę (można to też zrobić w menu *Plik → Otwieraj pliki .mked w mkEdytorze*).

## 🚀 Instalacja i uruchomienie

Program jest udostępniany w formie wygodnego instalatora dla systemu Windows.

1. Przejdź do zakładki [Releases](https://github.com/StaryDooh/mkEdytor/releases/) w tym repozytorium.
2. Pobierz najnowszy plik `Setup_mkEdytor_vX.X.X.X.exe`.
3. Uruchom instalator i postępuj zgodnie z instrukcjami na ekranie (może być wymagane uruchomienie z uprawnieniami administratora).
4. Po instalacji skrót do programu pojawi się w Menu Start (oraz na pulpicie, jeśli zaznaczysz tę opcję).

**Aktualizacja z wersji 1.x:** wystarczy zainstalować nową wersję na starą. Instalator usuwa skojarzenia mkEdytora z plikami `.txt` i `.html` – będą się one znowu otwierać w programach domyślnych systemu (np. Notatniku i przeglądarce).

**Aktualizacja z wersji 2.0.9.4 lub starszej:** od wersji 2.0.9.5 program instaluje się w folderze `C:\Program Files\mkEdytor` (wcześniej `C:\Program Files (x86)\mkEdytor`). Instalator sam usuwa poprzednią instalację z folderu `(x86)`; dokumenty `.mked` nie są usuwane.

**Dla nauczycieli - instalacja nienadzorowana**

* Instalacja:

```
Setup_mkEdytor_vX.X.X.X.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART
```

* Deinstalacja:

```
"C:\Program Files\mkEdytor\unins000.exe" /VERYSILENT /SUPPRESSMSGBOXES
```

## 📄 Format pliku `.mked`

Dokument `.mked` to zwykły plik tekstowy UTF-8 w formacie JSON:

```json
{
 "format": "mkEdytor",
 "wersja_formatu": 1,
 "program": "mkEdytor 2.0.9.6",
 "tresc": "<!DOCTYPE HTML ...>"
}
```

Pole `tresc` zawiera dokument w postaci HTML (Qt Rich Text). Pole `wersja_formatu` pozwala rozwijać format w przyszłych wersjach programu bez utraty zgodności ze starszymi dokumentami.

## 💻 Wymagania systemowe

* **System operacyjny:** Windows 10 lub Windows 11 (64-bit).
* **Miejsce na dysku:** ok. 50 MB.

## 📜 Licencja

Program **mkEdytor** jest **darmowym, wolnym oprogramowaniem** udostępnianym razem z kodem źródłowym na licencji **[GNU GPL v3](https://www.gnu.org/licenses/gpl-3.0.html)** lub (według wyboru) późniejszej.

* ✅ Możesz bezpłatnie instalować i używać programu – w szkole, w domu, na zajęciach.
* ✅ Możesz kopiować i przekazywać program innym oraz zmieniać jego kod.
* 🔁 Program i jego przeróbki można rozpowszechniać tylko na tej samej licencji (GNU GPL), razem z dostępem do kodu źródłowego i z zachowaniem informacji o autorze. Zmienione wersje muszą być oznaczone jako zmienione.

Program jest dostarczany „w stanie, w jakim jest”, bez jakiejkolwiek gwarancji; w zakresie dopuszczalnym przez prawo autor nie ponosi odpowiedzialności za szkody wynikające z jego używania. Szczegóły: plik **[Licencja.txt](Licencja.txt)** i pełny tekst licencji w folderze **[licencje](licencje)**.

Program korzysta z bibliotek **PyQt6** (GPL v3), **Qt** (LGPL v3) i **Pythona** (licencja PSF) – ich licencje są dołączone w folderze `licencje`.

> Wersje do 2.0.9.5 były rozpowszechniane na wcześniejszej licencji (EULA). Od wersji 2.0.9.6 obowiązuje GNU GPL v3.


## 👤 Autor
**Krzysztof Markowski**
Jeśli masz pytania lub chcesz zgłosić błąd, możesz skontaktować się ze mną poprzez https://github.com/StaryDooh/mkEdytor/issues/ (duży zielony przycisk "New issue" lub "Otwórz zgłoszenie").

---
*Program dostarczany w stanie "takim, w jakim jest" (as is).*

_______________________
Krzysztof Markowski
https://www.youtube.com/@StaryDooh
