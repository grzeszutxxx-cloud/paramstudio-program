# ParamStudio

**Edytor obiektów parametrycznych (szafek) dla programu KD Max.** Darmowy program dla Windows.

⬇ **[Pobierz ParamStudio](https://github.com/grzeszutxxx-cloud/paramstudio-program/releases)**
(Windows, nic nie trzeba instalować). Obecna wersja: **0.9.1**. Pobierz plik `ParamStudio.exe` z najnowszego
wydania i uruchom.

Windows ostrzega przy uruchomieniu? Zobacz: [Czy to bezpieczne?](#czy-to-bezpieczne)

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

Przycisk **„Pobierz obiekt”** zbiera w jednym oknie wszystko, co można wziąć z zewnątrz: szafkę z Twojego KD Max,
całą szafkę z Blum e-services i pojedyncze elementy (Peka, GTV, Hettich albo plik z dysku).

![Okno Pobierz obiekt: sześć kafelków](zrzuty/pobierz_obiekt.png)

**Cała szafka z Blum e-services** (eksport „*.bxf2”, paczka `.zip`): płyty i okucia (np. AVENTOS, szuflady) stają jak
w Blum, okucia trafiają do KD Max jako modele 3D w kolorach z Blum, a front liczy się z Twoich luzów z Ustawień.
Szufladę program rozpoznaje sam: wysuwa się cała, razem z szynami prowadnic. Opis krok po kroku: [Szafka z Blum e-services](#szafka-z-blum-e-services).

**Akcesoria producentów** (Peka, GTV, Hettich, Rejs i inni) dodasz z pobranego modelu 3D: kosze, cargo, szuflady, z kolorami
i prowadnicami, które zostają w szafce. Kosze Tandem z Peki program ustawia sam. Opis krok po kroku:
[Akcesoria Peka, GTV i innych producentów](#akcesoria-peka-gtv-i-innych-producentów).

**Gotowe szafki do KD Max.** Przycisk **„Biblioteka”** pobiera jednym kliknięciem 278 szafek, słupków i paneli i dopisuje je do
Twojego KD Max: szuflady Blum MERIVOBOX, listwy GTV Vello z profilem GLAX, cargo i Tandem Peka, szafki na okap i narożne, wyspy, panele podszafkowe z LED, drzwi wsuwane Blum REVEGO.
Opis: [Gotowe szafki do KD Max](#gotowe-szafki-do-kd-max). W tym samym oknie są przykłady do obejrzenia i przerobienia:
lamele, kosze Peka, szafki na okap.

![Główne okno ParamStudio: szafka dolna z jedną półką, zaznaczona półka](zrzuty/glowne_okno.png)

## Czy to bezpieczne?

**Dlaczego Windows ostrzega?** Plik `ParamStudio.exe` nie ma płatnego podpisu cyfrowego, więc Windows nie rozpoznaje
wydawcy i pokazuje niebieskie okno. Samo ostrzeżenie nie znaczy, że Windows znalazł wirusa. Program robi FORNIX,
stolarnia: [fornix.pl](https://fornix.pl).

**Pobieraj tylko z tej strony.** Pliku z innego miejsca nie uruchamiaj.

**Co program zmienia w KD Max?** Nic, dopóki sam nie wgrasz szafki przyciskiem „Wgraj do KD Max” albo plikiem
`wgraj.bat`, albo nie klikniesz „Pobierz wszystkie do KD Max” w oknie „Biblioteka”. Wtedy zmienia dwa pliki, bibliotekę i katalog (`SelfParamUnit.lib` i `YF_Catalog.Lib`), i dokłada
brakujące modele 3D. Przed wgraniem zapisuje oba pliki w folderze `przed_wgraniem`, obok kopii szafki, a przy gotowych
szafkach w folderze KD Max, w `kopia_przed_szafkami_<data>`. Gdy KD Max
jest otwarty, niczego nie wgrywa. ⚠ Wersje starsze niż 0.8.1 nie rozpoznawały otwartego KD Max V6.1: pobierz nową,
a pliku `wgraj.bat` zapisanego starszą wersją używaj tylko przy zamkniętym KD Max.

**Co jeszcze zapisuje?**

- ustawienia, listę ostatnich szafek i dziennik błędów w `%APPDATA%\ParamStudio`,
- kopie dla KD Max w `Dokumenty\ParamStudio` (folder zmienisz w Ustawieniach),
- szafki `.json` tam, gdzie wskażesz,
- wpis w ustawieniach Claude Desktop, tylko gdy klikniesz „Podłącz do Claude Desktop”.

**Czy łączy się z internetem?** Tylko z GitHubem: przy starcie i po kliknięciu „Sprawdź aktualizację” pyta o numer
najnowszej wersji programu, a gdy masz gotowe szafki, także o ich wersję. W oknie „Biblioteka” czyta, jakie szafki są do
pobrania, i po kliknięciu pobiera plik z szafkami. Wysyła nazwę programu i numer swojej wersji. Nie wysyła Twoich szafek, ustawień ani
plików. Strony producentów i inne linki otwiera w Twojej przeglądarce, a pliki pobierasz sam. W folderze Pobrane
program niczego nie zapisuje: czeka tam na plik, który pobierasz, i szuka paczki Blum do poprawienia starszej szafki.
Błędów też sam nie wysyła: „Zgłoś błąd” otwiera wypełnione zgłoszenie w przeglądarce, a wysyłasz je Ty.

**Czy pobrany plik jest oryginalny?** Uruchom PowerShell i wklej:

```powershell
Get-FileHash "$HOME\Downloads\ParamStudio.exe"
```

Wynik w polu „Hash” porównaj z SHA-256 w opisie wydania, z którego pobrałeś plik. Wielkość liter nie ma znaczenia.
Inny wynik: usuń plik i pobierz jeszcze raz.

## Jak zacząć

To samo, z większą ilością szczegółów, jest w programie: **„Pomoc” → „Jak zacząć”** na pasku u góry (przy
pierwszym uruchomieniu okno otwiera się samo).

1. **Uruchom** `ParamStudio.exe`. Gdy Windows pokaże niebieskie okno ochrony: „Więcej informacji”, potem
   „Uruchom mimo to” (napisy mogą się trochę różnić w zależności od wersji Windows).
2. **Ustawienia** (zębatka): Folder KD Max, zwykle `C:\KDMax`; pod polem musi być „✓ biblioteka i katalog KD Max
   znalezione w kitdat”. Wpisz też dopisek do kodu szafki, np. nazwę firmy. „Zapisz”.
3. **Nowa szafka**: rodzaj, wymiary, plecy, drzwi albo szuflady, półki, „Utwórz”. Albo „Pobierz obiekt”:
   gotowa szafka z Twojego KD Max albo z Blum e-services.
4. **Popraw na rysunku**: przeciągnij płytę, kliknij liczbę wymiaru, żeby ją wpisać. Prawy przycisk na płycie:
   kółko z „Wyśrodkuj w poziomie”, „Wyśrodkuj w pionie”, „Powiel”, „Usuń”, a przy froncie „Podziel front…”
   i „Ukryj front”.
5. **Kosz, szuflada, sprzęt**: kafelek „Obiekt z KD Max”, wyszukaj, „Wstaw”. Szuflada staje sama za frontem
   szuflady, przyklejona do niego, i wysuwa się z nim. Nie ma tego w KD Max? „Pobierz obiekt” i kafelek
   producenta.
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

## Gotowe szafki do KD Max

1. Zamknij KD Max (cały program).
2. W ParamStudio kliknij **„Biblioteka”**, a na górze okna **„Pobierz wszystkie do KD Max”**.
3. Poczekaj na „✓ WGRANE do KD Max” i uruchom KD Max.

Jeden przycisk pobiera wszystko (ok. 17 MB). Twoje szafki zostają bez zmian. Gdy wyjdzie nowsza wersja szafek, ten sam przycisk
je aktualizuje.

| Co | Ile | Gdzie w katalogu KD Max |
| --- | --- | --- |
| Szafki i słupki z szufladami Blum MERIVOBOX, Space Tower | 57 | „08: Szafki stojące (Param)” i „11: Szafki kominowe (Param)” |
| Szafki z listwami GTV Vello i profilem GLAX, panele GLAX prosty, L i U, tył wyspy | 198 | „36b. Listwy GTV Vello” |
| Cargo podblatowe, cargo wysokie i Tandem Peka, z uchwytem i z listwą Vello | 6 | „08”, „11” i „36b” |
| Szafki na okap i narożne z uchwytami, zwykły tył wyspy i łącznik wyspy | 10 | „08” i „09: Szafki wiszące (Param)” |
| Zwykłe panele podszafkowe z LED: prosty, L i U | 3 | „09” / „07: Blenda i panel” |
| Drzwi wsuwane do kieszeni Blum REVEGO: uno, duo i oba razem | 2 | „11” / „21: Drzwi wsuwane do kieszeni” |
| Drzwi do przejścia otwierane do wewnątrz | 2 | „11” / „10: Drzwi do wewnątrz” |

![Tył wyspy z listwą Vello za szafkami i gotowa wyspa](zrzuty/szafki_tyl.png)

Jak wybierać szuflady, listwy, stronę drzwi i kosze, jak zrobić bok z panelem i wyspę: **[Instrukcja szafek z obrazkami](SZAFKI_KDMAX.md)**.
Ta sama jest w programie pod przyciskiem „Instrukcja” w oknie „Biblioteka” (od wersji 0.9.1). Dla KD Max V6 PL ze standardową biblioteką. Modele 3D szuflad i koszy należą do ich
producentów (Blum, Peka): używaj ich w swoich projektach, nie rozdawaj dalej.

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

  Niczego nie pakujesz ani nie rozpakowujesz, a pliku `.dae` nigdzie w programie nie wskazujesz, wybierasz
  tylko `.zip`. ParamStudio sam zajrzy do tego folderu, znajdzie `.dae` o tej samej
  nazwie i weźmie z niego brakujące modele; wtedy uwagi o zaślepkach nie będzie.
  Gdy przeglądarka zapisze plik jako `1-wiszacy-gorny (1).dae`, usuń z nazwy „ (1)”, inaczej program go nie
  znajdzie.

**4. Otwarcie w ParamStudio**

1. Kliknij u góry **„Pobierz obiekt”** i kafelek **„Pobierz całą szafkę z okuciami z BLUM e-services”**. Program
   otworzy stronę Blum i napisze, jaki plik pobrać. Kartka z tym napisem zostaje na wierzchu, także nad
   przeglądarką.
2. Pobraną paczkę z folderu Pobrane program otworzy sam. Paczkę, którą już masz, wskażesz przyciskiem
   **„Mam już paczkę, wskażę plik…”**.
3. Wybierz rodzaj szafki: **stojąca**, **wisząca** albo **wysoka**. Od tego zależy górny luz frontu (do blatu albo
   do blendy górnej).
4. Okno z uwagami pokazuje, co program zrobił inaczej niż Blum, np. „front z Blum 672 × 359, wg Ustawień
   672 × 360”, i czego brakuje.

**5. Co dostajesz**

- **Płyty** (boki, wieńce, plecy, półki) w miejscach z Blum, przyklejone do krawędzi szafki. Szafka dalej zmienia
  się z wymiarami W, D, H w KD Max.
- **Front** z luzów z Ustawień. Front stoi przy korpusie (w Blum bywa odsunięty o 1,5 mm). Okucia przykręcone do
  frontu przesuwają się razem z nim. Otwieranie: AVENTOS = do góry, szuflady = szuflada.
- **Szuflady** wysuwają się w KD Max w całości: z frontem jedzie dno, ścianka tylna, boki, mocowania, zaślepki
  i szyny prowadnic. Profile przykręcone do boków zostają w szafce. Uwagi po otwarciu wypisują, co jedzie, a co stoi.
  Szuflada wewnętrzna jedzie na małym froncie 20 × 20 × 1 schowanym w jej ściance tylnej: KD Max może go pokazać
  na liście frontów, nie zamawiaj go.
- **Okucia** w zakładce „Wyposażenie” w prawym panelu, każde z modelem 3D (`.mrm`), kolorami z Blum
  i obrazkiem podglądu. Płyty i fronty dostają kolor w KD Max.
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

- **Otwieranie szuflady w KD Max:** w oknie „Otwórz drzwi lub szufladę” wpisz „Odległość wysunięcia” trochę mniejszą
  niż długość prowadnicy, np. 390 przy prowadnicy 400. Przy większej liczbie szyna odjedzie od profilu w szafce.
- **Szafka z Blum zapisana wersją starszą niż 0.8.0:** otwórz jej plik `.json`, a program sam poprawi szuflady, szyny
  i kolory okuć. Potrzebuje do tego paczki `.zip` z Blum, najlepiej w folderze Pobrane. Twoje zmiany zostają. Potem
  zapisz szafkę do KD Max pod nowym kodem i wstaw ją do projektu na nowo.
- Sprawdzone w KD Max: szafka wisząca z AVENTOS HK top i szafka pod piekarnik z szufladą LEGRABOX.
  ⚠ Szuflada wewnętrzna z LEGRABOX lub MERIVOBOX nie była jeszcze oglądana w KD Max. Inne okucia Blum otwierają się
  tak samo, ale nie każde było oglądane: obejrzyj szafkę po wstawieniu.
- Płyty o grubości, dla której Twój zestaw oklejania nie ma reguły (np. plecy 18 mm z Blum), dostają ⚠ przy
  okleinie: ustaw ją ręcznie w tabeli formatek.
- Gdy pojawi się komunikat o zablokowanym zapisie, to zwykle Windows Defender
  („Kontrolowany dostęp do folderów”) nie pozwala programowi zapisywać w Dokumentach. Komunikat mówi, gdzie
  zezwolić aplikacji, albo wybierz w Ustawieniach folder kopii poza Dokumentami.
- Modele okuć pochodzą z Twojej paczki z Blum e-services i powstają na Twoim komputerze: ParamStudio nie ma ich
  w sobie.

## Akcesoria Peka, GTV i innych producentów

Kosz, szufladę, cargo albo inne akcesorium, którego nie ma w Twoim KD Max, dodasz z modelu 3D ze strony producenta.
Plik pobierasz sam w przeglądarce (strony producentów nie pozwalają na to programom), resztę robi ParamStudio.

**Jaki plik pobrać**

| Producent | Pobierz | Uwagi |
| --- | --- | --- |
| Peka | **OBJ**, „Model zamknięty” | „Model otwarty” nie jest potrzebny |
| GTV | **STP** | ma kolory i jednostki; za pierwszym razem GTV prosi o wypełnienie formularza |
| Hettich | **STEP AP214 (3D)** | w sklepie Hettich: „Hettich CAD”, „CAD”, „Dodaj formaty CAD”; paczka DWG/DXF się nie nadaje |
| Rejs i inni | **STP** albo **OBJ**, może być też DAE | wybierz model zamknięty |

Program czyta **STEP (STP), IGES (IGS), OBJ, DAE, 3DS, STL, GLB, GLTF, 3MF** i paczkę **ZIP** z takim plikiem:

| Format | Kolory | Jednostka |
| --- | --- | --- |
| STP / STEP, DAE | tak, jeśli są w pliku | z pliku |
| GLB / GLTF, 3MF | tak, jeśli są w pliku | z pliku |
| OBJ, 3DS | OBJ z plikiem `.mtl`, 3DS tak | sprawdzasz wymiar |
| IGS / IGES | nie, kolorujesz sam | z pliku |
| STL | nie, kolorujesz sam | sprawdzasz wymiar |

Nie czyta DWG, DXF, X_T, SKP ani FBX. Gdy masz wybór, bierz STEP. ⚠ IGES, 3DS, STL, GLB i 3MF nie były jeszcze
sprawdzone w samym KD Max.

**Krok po kroku (każdy producent)**

1. **Przygotuj szafkę.** „Nowa szafka” albo „Otwórz”. Ustaw wymiary i drzwi albo front szuflady. Półki, które będą
   przeszkadzać koszowi, od razu daj na 0.
2. Z lewej strony kliknij kafelek **„Obiekt z KD Max”**. W polu „Szukaj” wpisz, czego szukasz, np. `cargo 150`.
   Jeśli KD Max to ma, kliknij pozycję i „Wstaw”: plik od producenta nie jest potrzebny.
3. Gdy w KD Max tego nie ma, kliknij u góry **„Pobierz obiekt”** i wybierz kafelek producenta. Program otworzy stronę
   i napisze, jaki plik pobrać:
   - **Peka**: wejdź w produkt, otwórz „Modele 3D” i przy „Model zamknięty” kliknij „pobierz” w wierszu **OBJ**.
   - **GTV**: otworzy się strona z bryłami. Rozwiń kategorię (Ctrl+F szuka na stronie) i pobierz plik **STP**.
   - **Hettich**: otworzy się sklep. Znajdź produkt, kliknij „Hettich CAD”, potem „CAD” i „Dodaj formaty CAD”,
     wybierz **STEP AP214 (3D)** i pobierz.
   - **inny producent**: znajdź model na jego stronie, pobierz go i kliknij kafelek **„Inny z pliku”**.

   Te same przyciski są w oknie „Obiekt z KD Max” pod drzewem. „Szukaj w Peka” szuka tam od razu słów z pola „Szukaj”.
4. Okno „Pobierz obiekt” **zostaw otwarte**. Program zauważy nowy plik w folderze Pobrane i sam go otworzy w oknie
   **„Model z pliku”**. Plik pobrany wcześniej otwierasz kafelkiem „Inny z pliku”.
5. **Sprawdź wymiar** (szerokość × głębokość × wysokość) z kartą produktu. Pliki OBJ, 3DS i STL nie
   mówią, w jakiej są jednostce, więc program ją zgaduje. Gdy wymiar jest zły, zmień „Jednostka w pliku”.
6. **Ustaw przodem.** Przeciągnięcie myszą obraca tylko podgląd. Gdy model stoi źle, użyj przycisków „Obróć”,
   „Przewróć” i „Na bok”.
7. **Kolory.** STP i DAE zwykle mają kolory, OBJ zwykle nie, STL i IGES nigdy. Kliknij część (Ctrl+klik dodaje następną, „Zaznacz
   wszystko” bierze cały model) i kliknij kolor. Przezroczystość do KD Max nie przechodzi.
8. **„Wysuwa się”**, jak akcesorium ma się ruszać:
   - **„nie, stoi w szafce”**: np. wkład, kosz stały,
   - **„z frontem …”**: cargo i szuflady. Model staje za frontem na dnie szafki i jedzie z nim. Gdy front jest
     drzwiami, program ustawi mu Otwieranie: szuflada,
   - **„obraca się z drzwiami …”**: kosze wiszące na drzwiach.
9. **Prowadnice.** Zaznacz części przykręcone do szafki i kliknij **„Zostaje w szafce”** (zrobią się zielone).
   Suwakiem **„Wysuń”** sprawdź, co pojedzie. Środkowa szyna nie wysuwa się do połowy jak prawdziwa: albo zostaje,
   albo jedzie cała. Gdy w paczce ZIP jest model zamknięty i wysunięty (Peka: `…_Z` i `…_W`), program bierze
   zamknięty, ustawia go przodem i sam zaznacza prowadnice.
10. Kliknij **„Dodaj do szafki”**. Położenie popraw na rysunku, np. cargo z prowadnicą przy boku dosuń do boku.
11. **Sprawdź ⚠.** „nachodzi na …” znaczy, że model wchodzi w płytę: usuń półkę, powiększ szafkę albo przesuń model.
12. **„Zapisz do KD Max”**, zamknij KD Max i kliknij **„Wgraj do KD Max”**. Model trafia do KD Max razem z szafką,
    do katalogu ParamStudio / Modele z pliku.

**Kosze Tandem z Peki**

Tandem ma kosze na drzwiach i kosze w szafce, które wyjeżdżają po otwarciu drzwi. Program ustawia go sam.

1. Na stronie Peki pobierz **OBJ** z części **„Model zamknięty”**. W nazwie pliku musi być słowo **„tandem”**, bo po
   nim program go poznaje. Gdy go nie ma, zmień nazwę, np. na `TANDEM_600.obj`.
2. Zrób szafkę z **jednymi drzwiami na zawiasach** (nie z szufladą) i **0 półek**. Wymiary, przy których sprawdzone
   modele mieszczą się w szafce z płyty 18 (głębokość z frontem 18):

   | Model | Szerokość szafki | Głębokość od | Wysokość od | „Odległość wysunięcia” |
   | --- | --- | --- | --- | --- |
   | Tandem III Classic 450 / 1700 | 450 | 517 | 1728 | 206 |
   | Tandem III Classic 600 / 1700 | 600 | 511 | 1728 | 201 |
   | Tandem Arena Style 600 / 1700 | 600 | 500 | 1686 | 187 |

   Liczby są z modeli 3D. Wymiary do montażu bierz z karty Peki.
3. Dodaj plik jak wyżej. W oknie „Model z pliku” ma się pojawić **„To Tandem: kosze z przodu obracają się
   z drzwiami…”**. Podział jest już zrobiony: kosze na drzwiach, kosze wyjeżdżające (niebieskie), mocowania i szyna,
   które zostają (zielone). Do drzwi lewych program odbija model sam. Sprawdź suwakiem „Wysuń”.
4. Pokoloruj części, jeśli chcesz, i kliknij **„Dodaj do szafki”**. Gdy w szafce jest półka, w którą kosze wchodzą,
   program zapyta: **„Usuń półkę”** albo „Zostaw półkę”.
5. W szafce jest też mały front 20 × 20 × 1 **„Wysuw …”**. Na nim KD Max wysuwa kosze. **Nie kasuj go i nie
   zamawiaj.** W formatkach ParamStudio go nie ma, ale KD Max może go pokazać na liście frontów.
6. Zapisz i wgraj do KD Max. Przy otwieraniu szafki w oknie „Otwórz drzwi lub szufladę” wpisz **„Odległość
   wysunięcia”** z tabeli (KD Max podpowiada 200 i nie zapamiętuje tej liczby w szafce). Wtedy przód koszy staje
   równo z przodem szafki. Dla innych modeli program podaje tę liczbę w oknie „Model z pliku” i na dole okna po dodaniu.

Kosze na drzwiach i wyjazd koszy były sprawdzone w KD Max na Tandem III Classic 450. Pozostałe dwa są sprawdzone
w ParamStudio. Gdy zobaczysz ⚠ „To wygląda na Tandem, ale nie rozpoznałem jego układu”, obróć model koszami
drzwiowymi do przodu i zaznacz części sam: „Zostaje w szafce” i „Wyjeżdża z szafki”.

**Gdy coś nie wychodzi**

- **Program nie zauważył pliku**: przeglądarka zapisała go poza folderem Pobrane. Użyj kafelka „Inny z pliku”.
- **„formatu … program nie czyta”**: pobierz ten sam model jako STP albo OBJ.
- **„Paczka z Blum”**: plik ma całą szafkę, nie jeden element. Wybierz „Otwórz całą szafkę” albo „Weź z niej jedno
  okucie”.
- **„Model jest większy niż szafka”**: sprawdź jednostkę, potem czy model nie stoi bokiem, na końcu wymiary szafki.
- **Nie ma na liście „obraca się z drzwiami”**: w szafce nie ma drzwi na zawiasach, dodaj je.

Modele są własnością producentów: używaj ich w swoich projektach i nie rozdawaj dalej. Tutaj program wczytuje
tylko plik, który sam pobierzesz. [Gotowe szafki](#gotowe-szafki-do-kd-max) mają modele Blum i Peka już w środku. Wymiary do wiercenia bierz z karty produktu, nie z modelu.

## Zgłaszanie błędów

W programie kliknij „Pomoc” → **„Zgłoś błąd”** (od wersji 0.8.2). Po błędzie taki sam przycisk pojawia się na dole okna.
Napisz, co robiłeś, krok po kroku. Program dołączy swoją wersję, wersję Windows i ostatni zapisany błąd, a potem otworzy
wypełnione zgłoszenie na tej stronie. Wysyłasz je sam, potrzebne jest darmowe konto na GitHubie.

- **Bez konta na GitHubie:** kliknij „Kopiuj opis” i wklej go do wiadomości do autora: [fornix.pl](https://fornix.pl).
- **Starsza wersja programu:** napisz zgłoszenie [na tej stronie](https://github.com/grzeszutxxx-cloud/paramstudio-program/issues)
  i podaj wersję z okna „O programie”.
- ⚠ **Zgłoszenia są publiczne.** Ścieżki i nazwy plików oraz nazwę użytkownika Windows program usuwa sam, resztę sprawdź.
  Nie dołączaj plików KD Max ani projektów klientów.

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
