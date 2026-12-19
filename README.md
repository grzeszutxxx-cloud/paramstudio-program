# ParamStudio

**Edytor obiektów parametrycznych (szafek) dla programu KD Max.** Darmowy program dla Windows.

⬇ **[Pobierz ParamStudio](https://github.com/grzeszutxxx-cloud/paramstudio-program/releases)**
(Windows, nic nie trzeba instalować). Obecna wersja: **0.4.4**. Pobierz plik `ParamStudio.exe` z najnowszego
wydania i uruchom.

Szafkę składa się z klocków: płyta pionowa (jak bok), pozioma (jak dno, półka), frontalna (jak HDF), front.
Klocki przesuwa się i przykleja na rysunku do krawędzi szafki i innych płyt, a program sam pisze z tego wzory
płyt dla KD Max, bez ręcznego wpisywania wzorów w edytorze parametrycznym. Gotowa szafka trafia do **kopii**
biblioteki i katalogu KD Max, a stamtąd, po zamknięciu KD Max, do Twojego KD Max. Na dole okna na bieżąco widać
listę formatek (wymiary, sztuki, okleina).

Front szuflady może dostać **szufladę systemową**: Blum Tandembox Antaro (z Twojej biblioteki KD Max) albo
GTV AXIS PRO (szuflada A, B, C, D z dnem i tyłem z płyty 16 i modelami boków). Długość szuflady KD Max dobiera sam
z głębokości szafki.

Szafkę można też **wczytać z Blum e-services**: eksport „*.bxf2” (paczka `.zip`) otwierasz przyciskiem
„Otwórz z Blum…”. Płyty i okucia (np. AVENTOS) stają jak w Blum, okucia trafiają do KD Max jako modele 3D,
a front liczy się z Twoich luzów z Ustawień.

![Główne okno ParamStudio: szafka dolna z jedną półką, zaznaczona półka](zrzuty/glowne_okno.png)

## Jak zacząć

To samo, z większą ilością szczegółów, jest w programie: przycisk **„Jak zacząć”** na pasku u góry (przy
pierwszym uruchomieniu okno otwiera się samo).

1. **Uruchom** `ParamStudio.exe`. Gdy Windows pokaże niebieskie okno ochrony: „Więcej informacji”, potem
   „Uruchom mimo to” (napisy mogą się trochę różnić w zależności od wersji Windows).
2. **Ustawienia** (zębatka): Folder KD Max, zwykle `C:\KDMax`; pod polem musi być „✓ biblioteka i katalog KD Max
   znalezione w kitdat”. Wpisz też dopisek do kodu szafki, np. nazwę firmy. „Zapisz”.
3. **Nowa szafka**: rodzaj, wymiary, plecy, drzwi albo szuflady, półki, „Utwórz”. Albo „Z KD Max”: gotowa
   szafka z Twojej biblioteki.
4. **Popraw na rysunku**: przeciągnij płytę, kliknij liczbę wymiaru, żeby ją wpisać. Prawy przycisk na płycie:
   kółko z „Wyśrodkuj w poziomie”, „Wyśrodkuj w pionie” i przy froncie „Podziel front…”.
5. **Kosz, szuflada, sprzęt**: kafelek „Obiekt z KD Max”, wyszukaj, „Wstaw”.
6. **Formatki** na dole okna: sprawdź wymiary i okleinę.
7. **Zapisz plik**: plik roboczy `.json` do dalszej pracy.
8. **Zapisz do KD Max**: kod, nazwa, katalog (4 poziomy), „Zapisz”. Powstaje kopia, KD Max się nie zmienia.
9. **Zamknij KD Max** i kliknij „Wgraj do KD Max”. Program robi kopię zapasową i pisze WGRANE.
10. **W KD Max** znajdź szafkę w wybranym katalogu, wstaw ją i zmień wymiary.

Przy prawie każdym przycisku w programie jest mały „?” z opisem. Każdą zmianę cofa Ctrl+Z.

### Nowa wersja

Od wersji 0.4.0 program sam sprawdza przy starcie, czy jest nowsza wersja (napis na dole okna z linkiem
„Pobierz”; ręcznie: „O programie”, „Sprawdź aktualizację”). Niczego sam nie pobiera ani nie instaluje.
Pobrany nowy `ParamStudio.exe` trafia do folderu Pobrane obok starego
(przeglądarka może nazwać go `ParamStudio (1).exe`). Zamknij ParamStudio i zastąp stary plik nowym. Ustawienia,
szafki `.json` i kopie zostają, bo leżą poza programem.

## Ważne: to nie jest program producenta KD Max

- ParamStudio to **niezależny program**. Nie jest produktem producenta ani dystrybutora KD Max i nie jest przez
  nich wspierany.
- Program **nie zawiera żadnych plików z instalacji KD Max** (bibliotek, katalogów, modeli, ikon). Dołączone
  modele boków szuflad GTV AXIS PRO są zrobione przez autora z plików STEP producenta szuflad.
- Do działania potrzebna jest **własna, legalna instalacja KD Max**.

## Wymagania

- **Windows** (10 albo 11).
- **KD Max V6, wersja polska**: na niej program jest sprawdzony. ⚠ Inne wersje nie były sprawdzane.

## Licencja

Program jest darmowy, ale nie jest open source: wolno go używać, nie wolno go przerabiać, sprzedawać ani
rozpowszechniać zmienionych kopii. Pełny tekst: [LICENCJA.txt](LICENCJA.txt).

## Autor

Grzegorz Rzeszut  
FORNIX  
[www.fornix.pl](https://www.fornix.pl)

Copyright © 2026 Grzegorz Rzeszut. Wszelkie prawa zastrzeżone.
