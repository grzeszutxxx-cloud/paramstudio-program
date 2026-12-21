# ParamStudio

**Edytor obiektów parametrycznych (szafek) dla programu KD Max.** Darmowy program dla Windows.

⬇ **[Pobierz ParamStudio](https://github.com/grzeszutxxx-cloud/paramstudio-program/releases)**
(Windows, nic nie trzeba instalować). Obecna wersja: **0.6.1**. Pobierz plik `ParamStudio.exe` z najnowszego
wydania i uruchom.

Szafkę składa się z klocków: płyta pionowa (jak bok), pozioma (jak dno, półka), frontalna (jak HDF), front.
Klocki przesuwa się i przykleja na rysunku do krawędzi szafki i innych płyt, a program sam pisze z tego wzory
płyt dla KD Max, bez ręcznego wpisywania wzorów w edytorze parametrycznym. Gotowa szafka trafia do **kopii**
biblioteki i katalogu KD Max, a stamtąd, po zamknięciu KD Max, do Twojego KD Max. Na dole okna na bieżąco widać
listę formatek (wymiary, sztuki, okleina) z sumą (m² płyty, metry okleiny) i rysunkiem formatki, na którym okleinę
włącza się klikiem w krawędź. Przycisk „3D” pokazuje szafkę w 3D, obracaną myszą.

Front szuflady może dostać **szufladę systemową**: najpierw system, potem rodzaj szuflady. Blum Tandembox Antaro
i Blum Legrabox (z Twojej biblioteki KD Max) albo GTV AXIS PRO (szuflada A, B, C, D z dnem i tyłem z płyty 16
i modelami boków). Długość szuflady KD Max dobiera sam z głębokości szafki. Gdy szuflada nie mieści się za frontem
(wchodzi w trawers, wieniec, półkę albo w szufladę wyżej), program ostrzega: „ma kolizję, za wysoka o … mm”.
Skrzynkę szuflady widać na rysunkach i w 3D tuż za frontem (zielona przerywana ramka, długość jak w KD Max).

Szafkę można też **wczytać z Blum e-services**: eksport „*.bxf2” (paczka `.zip`) otwierasz przyciskiem
„Otwórz z Blum…”. Płyty i okucia (np. AVENTOS) stają jak w Blum, okucia trafiają do KD Max jako modele 3D,
a front liczy się z Twoich luzów z Ustawień. Opis krok po kroku: [Szafka z Blum e-services](#szafka-z-blum-e-services).

![Główne okno ParamStudio: szafka dolna z jedną półką, zaznaczona półka](zrzuty/glowne_okno.png)

## Jak zacząć

To samo, z większą ilością szczegółów, jest w programie: **„Pomoc” → „Jak zacząć”** na pasku u góry (przy
pierwszym uruchomieniu okno otwiera się samo).

1. **Uruchom** `ParamStudio.exe`. Gdy Windows pokaże niebieskie okno ochrony: „Więcej informacji”, potem
   „Uruchom mimo to” (napisy mogą się trochę różnić w zależności od wersji Windows).
2. **Ustawienia** (zębatka): Folder KD Max, zwykle `C:\KDMax`; pod polem musi być „✓ biblioteka i katalog KD Max
   znalezione w kitdat”. Wpisz też dopisek do kodu szafki, np. nazwę firmy. „Zapisz”.
3. **Nowa szafka**: rodzaj, wymiary, plecy, drzwi albo szuflady, półki, „Utwórz”. Albo „Z KD Max”: gotowa
   szafka z Twojej biblioteki.
4. **Popraw na rysunku**: przeciągnij płytę, kliknij liczbę wymiaru, żeby ją wpisać. Prawy przycisk na płycie:
   kółko z „Wyśrodkuj w poziomie”, „Wyśrodkuj w pionie” i przy froncie „Podziel front…”.
5. **Kosz, szuflada, sprzęt**: kafelek „Obiekt z KD Max”, wyszukaj, „Wstaw”. Szuflada staje sama za frontem
   szuflady, przyklejona do niego, i wysuwa się z nim.
6. **Formatki** na dole okna: sprawdź wymiary i okleinę.
7. **Zapisz plik**: plik roboczy `.json` do dalszej pracy.
8. **Zapisz do KD Max**: kod, nazwa, katalog (4 poziomy), „Zapisz”. Powstaje kopia, KD Max się nie zmienia.
9. **Zamknij KD Max** i kliknij „Wgraj do KD Max”. Program robi kopię zapasową i pisze WGRANE.
10. **W KD Max** znajdź szafkę w wybranym katalogu, wstaw ją i zmień wymiary.

Przy prawie każdym przycisku w programie jest mały „?” z opisem (F2 chowa znaki „?”, opis zostaje w dymku).
Każdą zmianę cofa Ctrl+Z, Ctrl+S zapisuje plik. Całą instrukcję programu, ze zrzutami okien, otwiera
**„Pomoc” → „Instrukcja”** albo klawisz F1, a listę skrótów „Pomoc” → „Skróty klawiszowe”.

### Szafki rozmową z AI

ParamStudio ma wbudowany serwer MCP: program AI może robić z nim szafki rozmową, np. „zrób szafkę stojącą
800 × 720 × 528 z dwojgiem drzwi i dwiema półkami i pokaż formatki”. AI zapisuje tylko do kopii; do KD Max
wgrywasz sam. Podłączenie: „Ustawienia”, część „Połączenie z AI”:

- **Claude Desktop**: przycisk „Podłącz do Claude Desktop”, potem zamknij Claude Desktop całkowicie i otwórz znowu.
- **ChatGPT na komputerze z Windows**: przycisk „Kopiuj dla ChatGPT”, w ChatGPT Ustawienia → MCP servers →
  Add server, rodzaj STDIO, wpisz nazwę, polecenie i argument ze skopiowanego tekstu, Save i Restart.
  ChatGPT w przeglądarce i na telefonie programu z komputera nie uruchomi.

### Nowa wersja

Od wersji 0.4.0 program sam sprawdza przy starcie, czy jest nowsza wersja (napis na dole okna z linkiem
„Pobierz”; ręcznie: „O programie”, „Sprawdź aktualizację”). Niczego sam nie pobiera ani nie instaluje.
Pobrany nowy `ParamStudio.exe` trafia do folderu Pobrane obok starego
(przeglądarka może nazwać go `ParamStudio (1).exe`). Zamknij ParamStudio i zastąp stary plik nowym. Ustawienia,
szafki `.json` i kopie zostają, bo leżą poza programem.

## Szafka z Blum e-services

ParamStudio wczytuje szafkę zaprojektowaną w [Blum e-services](https://e-services.blum.com) razem z okuciami.
Płyty i okucia stają tak jak w Blum, a **front liczy się z Twoich luzów** z Ustawień ParamStudio. Okucia trafiają
do KD Max jako modele 3D, więc widać je w szafce.

**1. Projekt w Blum e-services**

- Zaprojektuj **jedną szafkę** z okuciami (np. AVENTOS, szuflady, zawiasy). Jedna paczka = jedna szafka.
- Wymiary szafki i grubość płyt ustaw w Blum tak, jak ma być w KD Max: ParamStudio bierze je stamtąd.

**2. Pobranie paczki `.bxf2`**

- W Blum wybierz eksport (pobranie) projektu i z listy formatów weź **dowolny „… (*.bxf2)”**, np.
  „PRO100 (*.bxf2)”.
- Przyjdzie plik `.zip`, np. `1-wiszacy-gorny.zip`. **Nie rozpakowuj go**: ParamStudio czyta zip. W środku jest
  plik `.bxf2` (płyty, okucia i ich położenie) i folder `cadData` z modelami 3D okuć.

**3. Plik SketchUp (`.dae`): niepotrzebny, tylko dla wyglądu zaślepek**

Sama paczka `.bxf2` wystarcza. Drugiego pobrania nie trzeba.

- **Co jest w paczce `.bxf2`:** wszystkie płyty z wymiarami, położenie każdego okucia i modele 3D okuć
  (siłowniki, zawiasy, prowadnice, szuflady). Z tego powstaje cała szafka: formatki, front i okucia na miejscu.
- **Czego w niej brakuje:** modeli niektórych drobnych części z tworzywa. Na sprawdzonych szafkach były to tylko
  **zaślepki siłownika AVENTOS HK top** (numer części ABD-KG, dwie na szafkę). Szafka z szufladami i zawiasami
  miała w paczce wszystkie modele.
- **Co to zmienia:** nic w formatkach, w froncie ani w położeniu okuć. Siłownik stoi w KD Max na swoim miejscu,
  tylko na rysunku 3D nie ma na nim plastikowej osłonki. Program wypisze w uwagach po otwarciu, np.
  „komponent ABD-KG …: w paczce Blum nie ma jego modelu, pominięty ⚠”. Tę uwagę można pominąć.
- **Jeśli chcesz widzieć zaślepki w KD Max:** pobierz ten sam projekt drugi raz, w formacie
  **„SketchUp (*.dae)”**. Oba pliki zostaw osobno, tak jak przyszły z Blum, **w jednym folderze i pod tą samą
  nazwą**, np. w Pobranych:

  ```
  Pobrane\
     1-wiszacy-gorny.zip    ← paczka .bxf2 z Blum, nierozpakowana
     1-wiszacy-gorny.dae    ← drugie pobranie, „SketchUp (*.dae)”
  ```

  Niczego nie pakujesz ani nie rozpakowujesz, a pliku `.dae` nigdzie w programie nie wskazujesz. Przy
  „Otwórz z Blum…” wybierasz tylko `.zip`. ParamStudio sam zajrzy do tego folderu, znajdzie `.dae` o tej samej
  nazwie i weźmie z niego brakujące modele; wtedy uwagi o zaślepkach nie będzie.
  Gdy przeglądarka zapisze plik jako `1-wiszacy-gorny (1).dae`, usuń z nazwy „ (1)”, inaczej program go nie
  znajdzie.

**4. Otwarcie w ParamStudio**

1. Kliknij małą **strzałkę obok przycisku „Otwórz”** i wybierz **„Otwórz z Blum…”**.
2. Wskaż paczkę `.zip`.
3. Wybierz rodzaj szafki: **stojąca**, **wisząca** albo **wysoka**. Od tego zależy górny luz frontu (do blatu albo
   do blendy górnej).
4. Okno z uwagami pokazuje, co program zrobił inaczej niż Blum, np. „front z Blum 672 × 359, wg Ustawień
   672 × 360”, i czego brakuje.

**5. Co dostajesz**

- **Płyty** (boki, wieńce, plecy, półki) w miejscach z Blum, przyklejone do krawędzi szafki. Szafka dalej zmienia
  się z wymiarami W, D, H w KD Max.
- **Front** z luzów z Ustawień. Front stoi przy korpusie (w Blum bywa odsunięty o 1,5 mm). Okucia przykręcone do
  frontu przesuwają się razem z nim. Otwieranie: AVENTOS = do góry, szuflady = szuflada.
- **Okucia** w zakładce „Wyposażenie” w prawym panelu, każde z modelem 3D (`.mrm`) i obrazkiem podglądu.
  Modele leżą w `Dokumenty\ParamStudio\modele_blum`. Ta sama część obrócona inaczej to osobny model, bo KD Max nie
  obraca akcesoriów.

**6. Zapis do KD Max**

- Sprawdź formatki na dole okna, popraw, co trzeba, i kliknij **„Zapisz do KD Max”** jak przy każdej szafce.
- Modele okuć trafiają do kopii razem z szafką: pliki do `kitproduct\asse\BLUM`, pozycje do katalogu KD Max
  w gałęzi **Blum e-services / Okucia / nazwa systemu** (np. „AVENTOS HK - top”). Modele, które już są w KD Max,
  nie dopisują się drugi raz.
- Zamknij KD Max i kliknij **„Wgraj do KD Max”**. Dopiero to zmienia pliki KD Max. Sam „Zapisz” robi tylko kopię:
  napis „Zapisane do kopii, jeszcze NIE wgrane” i przy „Sprawdź wgranie” „Czeka na wgranie” znaczą, że trzeba
  jeszcze kliknąć „Wgraj do KD Max”.

**Dobrze wiedzieć**

- Sprawdzone w KD Max na szafce wiszącej z AVENTOS HK top. Inne okucia Blum otwierają się tak samo, ale nie
  każde było oglądane w KD Max: obejrzyj szafkę po wstawieniu.
- Płyty o grubości, dla której Twój zestaw oklejania nie ma reguły (np. plecy 18 mm z Blum), dostają ⚠ przy
  okleinie: ustaw ją ręcznie w tabeli formatek.
- Gdy po „Otwórz z Blum…” pojawi się komunikat o zablokowanym zapisie, to zwykle Windows Defender
  („Kontrolowany dostęp do folderów”) nie pozwala programowi zapisywać w Dokumentach. Komunikat mówi, gdzie
  zezwolić aplikacji, albo wybierz w Ustawieniach folder kopii poza Dokumentami.
- Modele okuć pochodzą z Twojej paczki z Blum e-services i powstają na Twoim komputerze: ParamStudio nie ma ich
  w sobie.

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
