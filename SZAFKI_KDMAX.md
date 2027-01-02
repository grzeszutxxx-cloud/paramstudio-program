# Gotowe szafki w KD Max: instrukcja

Biblioteka z 2027-01-02 (wersja 2027-01-02): 279 szafek, słupków i paneli w katalogu KD Max.

**Nowe w tej wersji:** blat barowy wyspy z płytą tylną i nogami w jednym elemencie (rozdział 10).

- **Szuflady Blum MERIVOBOX** (57): szafki stojące, zlewowe, słupki i Space Tower, w zwykłym układzie z uchwytami.
- **Listwy GTV Vello** (198): szafki bez uchwytów, z listwą wpuszczoną w wycięcia w bokach. Dolne, narożne, słupki, wysokie do blatu,
  wiszące z profilem GLAX i LED, panele pod wiszące: prosty, L i U, tył wyspy i Space Tower. Szuflady w nich to te same MERIVOBOX.
- **Cargo i Tandem Peka** (6): cargo podblatowe, cargo wysokie i szafka Tandem, każda z uchwytem i z listwą Vello.
  Zestaw koszy dobiera się sam z szerokości szafki.
- **Okapowe, narożne, tył wyspy i blat barowy FORNIX** (11): szafki wiszące na okap teleskopowy i podszafkowy, narożne z blendą, zwykły tył wyspy,
  blat barowy z nogami i łącznik do ustawiania szafek plecami do siebie.
- **Panele podszafkowe z LED** (3): zwykły panel 18 pod szafki wiszące, prosty, L i U, z profilem LED wpuszczonym od spodu albo bez.
- **Drzwi wsuwane Blum REVEGO** (2): zabudowa z drzwiami, które po otwarciu chowają się w kieszeniach. W środek wstawiasz zwykłe szafki.
- **Drzwi otwierane do wewnątrz** (2): przejście do spiżarni schowane w ciągu szafek wysokich.

Dla KD Max V6 PL ze standardową biblioteką.

## 1. Pobranie

1. Zamknij KD Max (cały program, nie tylko projekt).
2. Otwórz ParamStudio i kliknij **„Biblioteka”**.
3. Na górze okna kliknij **„Pobierz wszystkie do KD Max”** i potwierdź.
4. Poczekaj na napis **„✓ WGRANE do KD Max”** i uruchom KD Max.

Jeden przycisk pobiera wszystko naraz (ok. 17 MB). Program dopisuje szafki do Twojej biblioteki, a to, co już masz, zostaje.
KD Max w innym folderze niż `C:\KDMax`: ustaw go w ParamStudio w „Ustawienia”, pole „Folder KD Max”.

## 2. Gdzie są szafki w KD Max

| czego szukasz | gałąź katalogu |
| --- | --- |
| szafki szufladowe MERIVOBOX | 08: Szafki stojące (Param) / 02: Szuflady, pozycje z dopiskiem MERIVOBOX |
| szafki zlewowe MERIVOBOX | 08: Szafki stojące (Param) / 04: Zlewowe |
| słupki MERIVOBOX | 11: Szafki kominowe (Param): zwykłe, na piekarnik, na mikrofalę, na oba |
| szafka z jedną wysoką szufladą | 08: Szafki stojące (Param) / 02: Szuflady / 01: 1 Szuflada |
| Space Tower | 11: Szafki kominowe (Param) / 09: Szafa na zapasy |
| same szuflady | 35. BLUM - MERIVOBOX |
| cargo podblatowe z uchwytem | 08: Szafki stojące (Param) / 10: Kosz cargo |
| cargo wysokie i Tandem z uchwytem | 11: Szafki kominowe (Param) / 07: Kosz cargo i 08: Tandem |
| szafki na okap | 09: Szafki wiszące (Param) / 01: Drzwi oraz 02: Uchylne, pozycje z dopiskiem FORNIX |
| narożne z uchwytem | 08: Szafki stojące (Param) / 03: Narożne oraz 09: Szafki wiszące (Param) / 04: Narożne, z dopiskiem FORNIX |
| zwykły tył wyspy, blat barowy i łącznik wyspy | 08: Szafki stojące (Param) / 09: Blenda i panel / 04: Tył wyspy |
| zwykłe panele podszafkowe z LED | 09: Szafki wiszące (Param) / 07: Blenda i panel / 01: Blenda i panel / Panel podszafkowy |
| drzwi do przejścia otwierane do wewnątrz | 11: Szafki kominowe (Param) / 10: Drzwi do wewnątrz |
| drzwi wsuwane REVEGO | 11: Szafki kominowe (Param) / 21: Drzwi wsuwane do kieszeni |
| wszystko z listwami Vello | 36b. Listwy GTV Vello |

W gałęzi **36b**:

| numer | co tam jest |
| --- | --- |
| 01 do 04 | szufladowe, zlewowe, z drzwiami, front zmywarki |
| 06, 07 | narożne (z blendą i L-kształtna), pod piekarnik |
| 08 do 11 | słupki z listwą pionową |
| 12 | sama listwa pionowa: podwójna i końcowa |
| 13 | wiszące z profilem GLAX i panele z LED: prosty, L, U |
| 14 | front lodówki podblatowej |
| 15 do 18 | wysokie, z dolną częścią do poziomu blatu |
| 19 | lodówka w wysokiej zabudowie |
| 20 | blenda do ściany i blenda wysoka |
| 21 | cargo podblatowe i wysokie |
| 22 | Tandem |
| 23 | tył wyspy z listwą |
| 24 | Space Tower z listwą pionową |

**Drzwi lewe albo prawe.** Szafka, która w katalogu jest tylko lewa, ma w oknie parametrów pole **„Drzwi”** (Lewe / Prawe).
Używaj tego pola, a nie „zamień stronę”, bo po „zamień stronę” KD Max przy następnej zmianie szafki wraca do lewych.

| szafka | strona okna z polem „Drzwi” |
| --- | --- |
| na okap, Tandem z uchwytem | pierwsza |
| pozostałe | ostatnia |

Listwa pionowa nie zmienia strony razem z drzwiami: ustaw ją osobno na tej samej stronie okna.

## 3. Wybór szuflad

Wstaw szafkę i otwórz okno jej parametrów. Szuflady są na innej stronie zależnie od szafki:

| szafka | strona okna |
| --- | --- |
| zlewowa | druga |
| szufladowa, słupek i wysoka z uchwytami | ostatnia |
| szufladowa, słupek i wysoka z listwami Vello | przedostatnia (na ostatniej są listwy) |

Każda szuflada ma swoją listę:

- **Auto (jak program FORNIX)**: najwyższa szuflada, która mieści się za frontem. Na start tak jest wszędzie.
- **N 68,5 / M 91 / K 129**: niższe boki.
- **E z relingiem / E BOXCOVER (szkło) / E BOXCAP**: najwyższe.

Długość szuflady dobiera się sama z głębokości szafki. Dno i tył szuflady mają kolor z wiersza „Szuflada” w stylu KD Max.

**Szuflada wewnętrzna**: lista „Wewn.” (Brak, M, K, E z relingiem, E ze szkłem), tylko w szafkach z wysokim frontem.

**Wkład na sztućce**: lista „Sztućce” (Brak, Stal, Drewnopodobny), w szafkach z górną szufladą 140. Pokazuje się w szufladzie
M albo K, w szafce od 400 szerokości i 471 głębokości.

**Zlewowa z atrapą**: na trzeciej stronie lista „W miejscu atrapy”:

- Atrapa,
- Szuflada M z wycięciem na syfon,
- Wewnętrzna M z wycięciem (tylko w szafkach MERIVOBOX z uchwytami).

Gotowy układ, atrapa i pod nią szuflada z wycięciem, to pozycja z dopiskiem „syfon”.

### Szafka z jedną wysoką szufladą i Space Tower

![Szafka z jednym wysokim frontem, ta sama szafka bez frontu i Space Tower bez drzwi](zrzuty/szafki_szuflady.png)

**Szafka z jedną wysoką szufladą** ma jeden front na całą wysokość. Za nim stoi zwykła szuflada, a nad nią możesz dodać dwie wewnętrzne:

1. W polu **„Wewn.1”** wybierz niższą szufladę, w **„Wewn.2”** wyższą (Brak, M, K, E z relingiem, E ze szkłem). Na start obie są na „Brak”.
2. **„Wys.W1”** i **„Wys.W2”** to ich wysokość nad wieńcem dolnym. Na start mieści się każda szuflada z listy, więc możesz ich nie ruszać.

**Space Tower** to szafka wysoka z 5 szufladami wewnętrznymi za jednymi drzwiami i półką stałą nad nimi:

| pole | co ustawiasz |
| --- | --- |
| Szufl.1 do Szufl.5 | rodzaj każdej szuflady, licząc od dołu. „Brak” usuwa szufladę |
| Wys.1 do Wys.5 | wysokość szuflady nad wieńcem dolnym |
| Półka | wysokość półki stałej, od spodu szafki do osi półki |
| Półki | ile półek nad półką stałą |
| Drzwi | Lewe albo Prawe |

Najwyższa szuflada mieści się na start tylko jako **M**. Na K albo E obniż ją polem „Wys.5” albo podnieś półkę polem „Półka”.
Między szufladami zostaw miejsce. Następna może stać wyżej o co najmniej 106, gdy pod nią jest M, 144, gdy K, i 207, gdy E.
Przy otwieraniu w KD Max wyższe szuflady wysuwają się krócej niż dolne, żeby było je widać. To tylko wygląd.

## 4. Szafki dolne z listwami Vello

Korpus ma **776** wysokości i stoi na cokole **100**. Wtedy pod listwę wchodzi zmywarka 820.
W jednym ciągu nie mieszaj ich z szafkami 720 ani 770, bo blat wyjdzie na dwóch wysokościach.

Na **ostatniej** stronie okna parametrów:

| pole | co wybierasz |
| --- | --- |
| Lewy, Prawy | „Z wycięciem”, gdy obok stoi następna szafka. „Pełny (skrajny)”, gdy bok widać na końcu ciągu. „Z panelem i listwą L”, gdy na końcu ma być panel w kolorze frontów |
| Kolor | aluminium, stal szczotkowana, biały, czarny mat (na start), jasne złoto |
| Listwy | „Górna i między frontami” albo „Tylko górna, reszta na dotyk” |

Kolor ustawiasz w każdej szafce osobno. Pole „Listwy” mają szafki szufladowe i zlewowe z więcej niż jednym frontem.

Chcesz tylko listwę pod blatem? Wstaw od razu pozycję z dopiskiem **„tylko górna, reszta na dotyk”**, bo ma już równe fronty.
Po przełączeniu listy w gotowej szafce wysokości frontów popraw ręcznie.

- **Zmywarka i lodówka podblatowa**: „Front zmywarki” i „Front lodówki” to front z listwą, bez korpusu.
- **Pod piekarnik**: pole „Piekarnik” wstawia albo ukrywa model piekarnika. ⚠ Od przegrody do spodu listwy jest 576,
  więc sprawdź wymiary skrzyni na karcie swojego piekarnika.
- **Narożna**: w rogu listwy łączy łącznik, jest już w szafce.
- **Do ściany**: blenda z gałęzi 20, z listwą L na całą szerokość.

### Skrajny bok z panelem

![Trzy rodzaje boku: z wycięciem, pełny oraz z panelem i listwą L](zrzuty/szafki_panel.png)

Przy „Z panelem i listwą L” na boku korpusu stoi ramka z listew dystansowych 24 × 18, a na niej panel 18 w kolorze frontów. Listwa Vello
skręca na panel pod 45°. Panel wystaje 42 poza szafkę, a fronty są z tej strony same dłuższe o 24.

| pole | co wybierasz |
| --- | --- |
| Dół | „Z cokołem” (panel kończy się tak jak fronty) albo „Do podłogi” |
| Cokół | wysokość cokołu, liczy się tylko przy „Do podłogi” |
| Tył | „Do ściany” w zwykłym ciągu. Pozostałe są do wysp, patrz rozdział 10 |
| Ściana | o ile panel jest dłuższy od szafki przy „Do ściany”, na start 65. Wpisz 0, gdy ma być równo z szafką |

- Wybór mają szafki szufladowe, zlewowe z szufladami i szafki z jednymi drzwiami. Szafki z 2 drzwiami go nie mają.
- W szafce z drzwiami panel może stać tylko po stronie bez zawiasów, bo dłuższe drzwi uderzyłyby w niego przy otwieraniu.
- ⚠ Fronty szuflad są dłuższe tylko z jednej strony, więc nawierty liczone od krawędzi przesuwają się od strony panelu o 24.
- Blat i cokół rysuj automatycznie dopiero po ustawieniu panelu. Obejmą go same.

## 5. Słupki i szafki wysokie z listwą pionową

Na **ostatniej** stronie okna wybierasz osobno lewą i prawą stronę:

| wybór | kiedy |
| --- | --- |
| Bez listwy | przy tej krawędzi nie ma listwy |
| Podwójna (dalej słupek) | listwa między dwoma słupkami |
| Końcowa (dalej panel) | po drugiej stronie listwy stoi panel albo blenda |
| Listwa od sąsiada | listwę wstawia słupek obok, tu tylko skraca się bok |

Między dwoma słupkami listwę wstawia **tylko jeden** z nich: w jednym „Podwójna”, w drugim „Listwa od sąsiada”.
Listwa ma 32,4 szerokości i wystaje poza szerokość szafki. Następny słupek dosuwa się do listwy sam.

![Rzut z góry: blenda, dwa słupki i listwy pionowe](zrzuty/szafki_slupki.png)

Za listwą „Podwójna” stoją dwie listwy dystansowe z płyty 18 w materiale korpusu, jedna z przodu, druga z tyłu. Łączą oba korpusy.

**Blenda wysoka** (gałąź 20) zakrywa miejsce między szafką wysoką a ścianą. W polu „Szafka” wybierz, z której strony blendy stoi szafka, a potem:

| w blendzie „Listwa” | w szafce z tej strony |
| --- | --- |
| Od sąsiada | „Końcowa (dalej panel)” |
| Podwójna | „Listwa od sąsiada” |

Szuflady w słupkach otwierają się na dotyk.

**Wysokie do blatu** (gałęzie 15 do 18) mają podział frontów na poziomie blatu sąsiednich szafek i pole „Listwy”:
poziome między frontami, jedna na poziomie blatu albo pionowa. Przy skrajnej szafce wybierz „Skrajny pełny bok”.

## 6. Szafki wiszące z profilem GLAX

1. Wstaw szafki z gałęzi 13. Skrajnym ustaw na ostatniej stronie okna bok „Skrajny (dłuższy o 20)”: zakryje koniec profilu.
2. Wstaw **„Panel z profilem GLAX”**, jeden na cały ciąg. Długość to suma szerokości szafek bez grubości skrajnych boków.
3. Spód panelu ustaw **20 niżej** niż spód szafek. Fronty są dłuższe i zakrywają profil.
4. Kolor profilu (srebrny, czarny, biały, inox) wybierasz w panelu na ostatniej stronie okna.

**Szafki na dwóch albo trzech ścianach:** wstaw jeden **„Panel L…”** albo **„Panel U…”** zamiast kilku prostych.
Płyty i profil łączą się w nim w rogu same, profil na ucios 45°.

| panel | pola |
| --- | --- |
| L | „Dł.” główna ściana od rogu, „Dł.2” druga ściana od rogu, „Róg” (po której stronie jest druga ściana), „Gł.” i „Gł.2” głębokość szafek z frontem na obu ścianach |
| U | „Dł.” środkowa ściana od ściany do ściany, „Dł.L” i „Dł.P” boczne ściany od rogu, „Gł.”, „Gł.L”, „Gł.P” głębokość szafek z frontem |

Długości licz tak jak w panelu prostym: bez grubości skrajnych boków. ⚠ Paneli L i U nikt jeszcze nie sprawdził na
gotowej kuchni, więc obejrzyj róg w 3D i porównaj formatki.

**Dwa proste panele w rogu** zamiast jednego L. Końce wybierasz w polach „Lewy” i „Prawy”:

1. Pierwszy panel wstaw do samego rogu, a jego koniec w rogu ustaw na **„W rogu, płyta do ściany”**. Bez tego drugi panel się nie przyklei.
2. W drugim panelu ustaw koniec w rogu na **„W rogu, płyta do drugiego panelu”**. Jego „Dł.” liczysz od przodu pierwszego panelu, nie od ściany.
3. W obu wpisz „Gł.2”, czyli głębokość szafek z frontem na drugiej ścianie.
4. Dosuń drugi panel do przodu pierwszego, przy samej ścianie. Przyklei się, a profil sam połączy się pod 45°.

## 7. Zwykłe panele podszafkowe z LED

Panel 18 na całą głębokość szafek z frontem, bez profilu GLAX od przodu. Wierzch panelu ma być na spodzie szafek.

| pole | co wybierasz |
| --- | --- |
| LED | „Bez LED” albo profil GTV GLAX wpuszczany od spodu (22 × 6,2): srebrny, czarny, biały, szampan |
| Miejsce LED | „Na środku” głębokości albo „Od przodu” |
| Od przodu | odległość od przedniej krawędzi panelu do profilu, liczy się tylko przy „Od przodu” |

Długości i głębokości w panelach L i U oraz dwa proste panele w rogu ustawia się tak samo jak w panelach GLAX (rozdział 6), tylko nic nie odejmuje się na skrajne boki.

## 8. Cargo i Tandem Peka

Wpisz szerokość szafki, a KD Max sam wstawi największy zestaw, który się w niej mieści.

| szafka | zestawy |
| --- | --- |
| cargo podblatowe | 150, 200 i 300: SNELLO Fioro, 250: Slim Arena |
| cargo wysokie | 300 i 400: Dispensa Arena |
| Tandem (szerokość z listy: 500, 550, 600) | 500 (także w szafce 550) i 600: Tandem III Arena |

Szafka węższa niż najmniejszy zestaw zostaje z samym frontem. Głębokość z frontem to 528.

**Wysokość cargo wysokiego i Tandema** możesz wpisać większą, niż potrzebują kosze. Nad koszami pojawia się wtedy półka stała:

- w Tandemie od wysokości szafki 1904, w cargo wysokim od 1937, spód półki jest na 1718,
- wyżej dochodzą zwykłe półki, gdy między nimi zostaje co najmniej 250.

**Otwieranie w KD Max:** w oknie „Otwórz drzwi lub szufladę” wpisz „Odległość wysunięcia”:

| szafka | odległość |
| --- | --- |
| Tandem 500 i 550 | 206 |
| Tandem 600 | 200 |
| cargo wysokie | 440 |

- W Tandemie jest mały ukryty front 20 × 20, na którym wyjeżdżają tylne kosze. Nie kasuj go i nie zamawiaj.
- W cargo podblatowym prowadnice wysuwają się na rysunku razem z koszem. To tylko wygląd.
- Wymiary do montażu i wiercenia bierz z karty Peki, nie z modelu 3D.

## 9. Szafki na okap i narożne

- **Okap teleskopowy**: „Szafka wisząca, Okapowa…”, z drzwiami albo z frontem uchylnym. Wpisujesz wysokość listwy okapu
  i wysokość całego okapu, a szerokość na rurę w szafce z drzwiami.
- **Okap podszafkowy**: „Szafka wisząca, Okap podszafkowy…”. Przy okapie montowanym od spodu zostaw listwę na 0.
- **Narożne**: „Głębokość sąsiedniej szafki z frontem” i „Szerokość blendy” ustawiają front i blendę w rogu.

Wymiary okapu bierz z jego karty.

## 10. Wyspa

Wyspę możesz zrobić na cztery sposoby:

| wyspa | czego użyć |
| --- | --- |
| jeden rząd szafek Vello, z tyłu panel | „Tył wyspy, listwa Vello”, gałąź 36b / 23 |
| jeden rząd zwykłych szafek, z tyłu panel | „Panel dekoracyjny, tył wyspy”, gałąź 08 / 09 / 04 |
| jeden rząd szafek, z tyłu blat barowy na nogach | „Szafka stojąca, blat barowy…”, gałąź 08 / 09 / 04 |
| dwa rzędy szafek plecami do siebie | szafki Vello ze wspólnym bokiem albo „Łącznik wyspy” |

### Jeden rząd szafek Vello z tyłem

![Tył wyspy za szafkami i gotowa wyspa z listwą dookoła](zrzuty/szafki_tyl.png)

1. Ustaw rząd szafek. W pierwszej i ostatniej daj od strony końca bok **„Z panelem i listwą L”**, a pole **„Tył”** na **„45° do tyłu wyspy”**.
2. Wstaw **„Tył wyspy, listwa Vello”**. Szerokość to suma szerokości szafek, bez paneli bocznych.
3. Przeciągnij go myszą do tylnego rogu skrajnej szafki. Kursor musi być bliżej niż 100 mm od rogu. Tył sam stanie plecami do szafek.
4. Pola „Lewy” i „Prawy” ustaw na **„45° do panelu”**. Lewy i prawy patrząc na tył wyspy.
5. „Dół” ustaw tak samo jak w panelach bocznych.

**Wyspa przy ścianie (półwysep):** od strony ściany zostaw w szafce zwykły bok, a w tyle wyspy wybierz „Prosty, do ściany”.

### Jeden rząd zwykłych szafek z tyłem

To jedna płyta 18 w kolorze frontów, bez listwy. Szerokość to suma szafek **razem z panelami bocznymi**, jeśli je masz.
Przeciągnij ją do tylnego rogu skrajnej szafki, tak samo jak wyżej. W polu „Dół” wybierz „Z cokołem” albo „Do podłogi”.

### Jeden rząd szafek z blatem barowym

![Blat barowy za szafkami i gotowa wyspa od strony stołków](zrzuty/szafki_bar.png)

Płyta tylna, blat barowy i nogi to jeden element, wstawiasz go za jednym razem. Drugiego tyłu wyspy już nie dawaj.

1. Ustaw rząd szafek.
2. Wstaw **„Szafka stojąca, blat barowy z nogą i tyłem wyspy”**. Szerokość to suma szafek **razem z panelami bocznymi**, jeśli je masz. Nogi stoją na zewnątrz tego wymiaru.
3. Przeciągnij go do tylnego rogu skrajnej szafki. Sam stanie plecami do szafek.

| pole | na start | co ustawia |
| --- | --- | --- |
| Wysokość | 1100 | od podłogi do wierzchu baru |
| Szer. baru | 400 | szerokość blatu barowego |
| Nałożenie | 82 | o ile blat barowy wchodzi nad blat z szafkami |
| Lewy, Prawy | Noga | „Noga” albo „Do ściany”, patrząc od strony stołków |
| Noga | Podwójna 2 × 18 | do wyboru też „Pojedyncza 18” i „Z blatu 38” |
| Do ściany | 65 | o ile dłużej od szafek na końcu przy ścianie |
| Cokół | 100 | wpisz wysokość cokołu swoich szafek |

- **Wyspa wolnostojąca:** noga z obu stron. **Półwysep:** od strony ściany wybierz „Do ściany”.
- **Kolory** idą ze stylu: płyta tylna jak fronty, nogi z płyt 18 jak panel końcowy, blat barowy i noga z blatu 38 jak blat. Każdą część można
  pomalować osobno.

### Dwa rzędy szafek Vello z jednym bokiem

![Rzut wyspy z dwóch rzędów: jeden panel boczny na oba rzędy](zrzuty/szafki_rzedy.png)

Długi panel należy w całości do szafki z pierwszego rzędu. Szafki w KD Max nie wiedzą o sobie, więc głębokość drugiego rzędu wpisujesz w pierwszym.

1. Ustaw pierwszy rząd. W skrajnych szafkach daj od strony końca bok **„Z panelem i listwą L”**, a „Tył” na **„Wspólny na 2 rzędy”**.
2. W tych samych szafkach w polu **„Tylny rząd”** wpisz głębokość drugiego rzędu z frontem. Panel od razu narysuje się na całą długość.
3. Wstaw pierwszą szafkę drugiego rzędu. **Zanim ją przysuniesz**, ustaw bok „Z panelem i listwą L” i „Tył” na **„Bez płyty, wspólny”**.
   Szafka będzie obrócona, więc gdy koniec wyspy jest z prawej, wybierz w niej **lewy** bok.
4. Przysuń ją do tylnego rogu ostatniej szafki pierwszego rzędu. Stanie plecami.
5. Następne szafki dosuwaj do niej z boku. W ostatniej ustaw bok od strony końca wyspy tak samo jak w punkcie 3.
6. Narysuj automatyczny blat i cokół. Mają objąć oba rzędy naraz.

| przykład | pierwszy rząd | drugi rząd | długość panelu w KD Max |
| --- | --- | --- | --- |
| oba rzędy 528 | Tylny rząd: 528 | głębokość 528 | 1056 |
| drugi rząd płytszy | Tylny rząd: 400 | głębokość 400 | 928 |

⚠ W KD Max rzędy stoją na styk, a plecy HDF wystają 3 mm z tyłu każdej szafki. Przy montażu rzędy będą więc odsunięte o 6, a wspólny panel
zamów **o 6 dłuższy**, niż pokazuje KD Max: 1062 zamiast 1056. Tak samo o 6 głębszy wychodzi blat.

### Dwa rzędy innych szafek: łącznik wyspy

![Trzy kroki: łącznik do rogu, drugi rząd do łącznika, usunięcie łącznika](zrzuty/szafki_lacznik.png)

KD Max sam nie sklei zwykłych szafek plecami. Pomaga w tym „Łącznik wyspy”, działa też z szafkami ze standardowej biblioteki.

1. Ustaw pierwszy rząd i przysuń łącznik do tylnego rogu ostatniej szafki. W polu „Róg” wybierz prawy albo lewy koniec rzędu, patrząc od frontów.
2. Pierwszą szafkę drugiego rzędu przysuń do łącznika. Stanie plecami.
3. Następne szafki dosuwaj do niej z boku.
4. **Usuń łącznik.** To nie jest część mebla, nie zamawiaj jej.

Przy takiej wyspie KD Max może narysować osobny blat i cokół dla każdego rzędu.

## 11. Drzwi wsuwane REVEGO i drzwi do wewnątrz

### Drzwi wsuwane do kieszeni Blum REVEGO

![REVEGO duo + duo, uno + duo i drzwi wsunięte w kieszenie](zrzuty/szafki_revego.png)

Szafka REVEGO to same kieszenie, przegroda na górze, fronty i okucia. W środek wstawiasz zwykłe szafki.
W katalogu są dwie pozycje: „REVEGO uno i duo” z wyborem stron i „REVEGO duo + duo” bez cokołu, z mniejszą liczbą pól.

| pole | co ustawiasz |
| --- | --- |
| Szer., Gł., Wys. | szerokość razem z kieszeniami, głębokość razem z frontem, wysokość bez cokołu |
| Lewa strona, Prawa strona | bez drzwi, uno (1 front, kieszeń 100) albo duo (2 fronty, kieszeń 150) |
| Cokół | „Bez cokołu, do podłogi” albo „Na cokole”. „Cokół mm” to wysokość cokołu sąsiednich szafek |
| Przegroda | grubość przegrody nad szafkami, tylko przy duo |
| Fronty, Front lewy | wszystkie równe albo szerokość lewych wpisana, a prawe dostają resztę |
| Drzwi | „Zamknięte” albo „Wsunięte w kieszeń” |

- **Otwieranie:** przy „Zamknięte” otwórz drzwi w KD Max na **90**. Staną w kieszeniach razem z okuciami. Po drodze przechodzą przez siebie,
  bo KD Max nie umie pokazać składania.
- **Zakres Blum:** cała zabudowa 1155 do 3012 wysokości, od 573 głębokości. Szerokości dla każdego układu są w opisie pola „Szer.”.
- ⚠ **Przed cięciem** zrób ten sam układ w konfiguratorze Blum i porównaj formatki. Numery okuć też bierz stamtąd, bo zależą od rozmiaru.
  Samego uno, uno + uno i uno na cokole nie porównaliśmy z plikiem Blum.
- KD Max nie rysuje wręgów pod ścianki tylne ani wycięć w bokach kieszeni. Są na rysunkach z konfiguratora.
- Cokół przed kieszeniami dorysuj sam.

### Drzwi do przejścia otwierane do wewnątrz

![Dwie wersje drzwi do wewnątrz, zamknięte i otwarte](zrzuty/szafki_drzwi.png)

| szafka | na czym wiszą drzwi | zawiasy |
| --- | --- | --- |
| Regał i przejście | na wąskim regale obok przejścia | Blum CLIP top BLUMOTION 71B3750 |
| Przejście i szafka na górze | na jednym panelu, nad drzwiami stoi szafka | Blum COMPACT 38B |

| pole | co ustawiasz |
| --- | --- |
| Szer. | całość od szafki sąsiada do szafki sąsiada, najwyżej 904 z regałem i 804 z szafką na górze |
| Regał | szerokość wąskiego regału. Reszta, czyli przejście, najwyżej 702 |
| Góra, Front górny | wysokość szafki nad drzwiami i jej front: otwierany, podwójny albo podnoszony |
| Dół drzwi | „Równo z frontami” albo „Do podłogi” (10 nad podłogą) |
| Drzwi | strona zawiasów, Lewe albo Prawe |

Liczba zawiasów dobiera się sama. Wymiary do wiercenia bierz z karty Blum.

## 12. Aktualizacja

Gdy wyjdzie nowsza biblioteka, na dole okna ParamStudio pojawi się przycisk. W oknie „Biblioteka” przycisk nazywa się wtedy
**„Aktualizuj szafki”**. Zamknij KD Max i kliknij.

- Zmienione szafki zostaną podmienione, a nowe dopisane.
- Szafki z biblioteki, które sam przerobiłeś w KD Max, zostają Twoje. Program napisze, które.
- Szafki już wstawione w projekcie się nie zmieniają. Żeby mieć nową wersję, wstaw je jeszcze raz.

## 13. Powrót do stanu sprzed wgrania

1. Zamknij KD Max.
2. W folderze KD Max otwórz folder `kopia_przed_szafkami_<data>`.
3. Kliknij dwa razy `przywroc.bat`.

Kopia to stan z chwili wgrania. Szafki dodane do biblioteki KD Max później znikną, więc przywracaj od razu, a nie po tygodniach.

## 14. Gdy coś nie działa

| co widzisz | co zrobić |
| --- | --- |
| „KD Max jest otwarty” | zamknij cały KD Max i kliknij jeszcze raz |
| „Te szafki już masz” | nic, wszystko jest wgrane |
| „są już obiekty o tych samych nazwach, ale inne” | masz takie szafki z innego źródła; program ich nie nadpisuje i niczego nie zmienia |
| „brakuje obiektów, na których stoją te szafki” | biblioteka KD Max różni się od standardowej V6 PL, nic nie zostało zmienione |
| tył wyspy, blat barowy albo szafka drugiego rzędu się nie przykleja | podejdź kursorem bliżej rogu (do 100 mm). Szafkę drugiego rzędu najpierw ustaw na „Bez płyty, wspólny” |
| blat albo cokół nie obejmuje panelu | usuń go i narysuj automatyczny jeszcze raz. Szafki wstawione przed aktualizacją wstaw od nowa |
| wspólny bok wystaje poza drugi rząd albo jest za krótki | popraw pole „Tylny rząd” w szafce z pierwszego rzędu |
| „nie ma … modeli wyposażenia” | szafki działają, na rysunku brakuje tylko np. wkładu na sztućce |

Przed produkcją sprawdź wymiary w KD Max na swoim projekcie.

Modele 3D szuflad i koszy należą do ich producentów (Blum, Peka). Używaj ich w swoich projektach, nie rozdawaj dalej.
