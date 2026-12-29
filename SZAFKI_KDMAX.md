# Gotowe szafki w KD Max: instrukcja

Biblioteka z 2026-12-29 (wersja 2026-12-29): 266 szafek, słupków i paneli w katalogu KD Max.

- **Szuflady Blum MERIVOBOX** (55): szafki stojące, zlewowe i słupki, w zwykłym układzie z uchwytami.
- **Listwy GTV Vello** (194): szafki bez uchwytów, z listwą wpuszczoną w wycięcia w bokach. Dolne, narożne, słupki, wysokie do blatu,
  wiszące z profilem GLAX i LED, panele pod wiszące: prosty, L i U. Szuflady w nich to te same MERIVOBOX.
- **Cargo i Tandem Peka** (6): cargo podblatowe, cargo wysokie i szafka Tandem, każda z uchwytem i z listwą Vello.
  Zestaw koszy dobiera się sam z szerokości szafki.
- **Okapowe i narożne FORNIX** (8): szafki wiszące na okap teleskopowy i podszafkowy oraz narożne z blendą, z uchwytami.
- **Panele podszafkowe z LED** (3): zwykły panel 18 pod szafki wiszące, prosty, L i U, z profilem LED wpuszczonym od spodu albo bez.

Dla KD Max V6 PL ze standardową biblioteką.

## 1. Pobranie

1. Zamknij KD Max (cały program, nie tylko projekt).
2. Otwórz ParamStudio i kliknij **„Biblioteka”**.
3. Na górze okna kliknij **„Pobierz wszystkie do KD Max”** i potwierdź.
4. Poczekaj na napis **„✓ WGRANE do KD Max”** i uruchom KD Max.

Jeden przycisk pobiera wszystko naraz (ok. 9 MB). Program dopisuje szafki do Twojej biblioteki, a to, co już masz, zostaje.
KD Max w innym folderze niż `C:\KDMax`: ustaw go w ParamStudio w „Ustawienia”, pole „Folder KD Max”.

## 2. Gdzie są szafki w KD Max

| czego szukasz | gałąź katalogu |
| --- | --- |
| szafki szufladowe MERIVOBOX | 08: Szafki stojące (Param) / 02: Szuflady, pozycje z dopiskiem MERIVOBOX |
| szafki zlewowe MERIVOBOX | 08: Szafki stojące (Param) / 04: Zlewowe |
| słupki MERIVOBOX | 11: Szafki kominowe (Param): zwykłe, na piekarnik, na mikrofalę, na oba |
| same szuflady | 35. BLUM - MERIVOBOX |
| cargo podblatowe z uchwytem | 08: Szafki stojące (Param) / 10: Kosz cargo |
| cargo wysokie i Tandem z uchwytem | 11: Szafki kominowe (Param) / 07: Kosz cargo i 08: Tandem |
| szafki na okap | 09: Szafki wiszące (Param) / 01: Drzwi oraz 02: Uchylne, pozycje z dopiskiem FORNIX |
| narożne z uchwytem | 08: Szafki stojące (Param) / 03: Narożne oraz 09: Szafki wiszące (Param) / 04: Narożne, z dopiskiem FORNIX |
| zwykłe panele podszafkowe z LED | 09: Szafki wiszące (Param) / 07: Blenda i panel / 01: Blenda i panel / Panel podszafkowy |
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
| 20 | blenda do ściany |
| 21 | cargo podblatowe i wysokie |
| 22 | Tandem |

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

Długość szuflady dobiera się sama z głębokości szafki.

**Szuflada wewnętrzna**: lista „Wewn.” (Brak, M, K, E z relingiem, E ze szkłem), tylko w szafkach z wysokim frontem.

**Wkład na sztućce**: lista „Sztućce” (Brak, Stal, Drewnopodobny), w szafkach z górną szufladą 140. Pokazuje się w szufladzie
M albo K, w szafce od 400 szerokości i 471 głębokości.

**Zlewowa z atrapą**: na trzeciej stronie lista „W miejscu atrapy”:

- Atrapa,
- Szuflada M z wycięciem na syfon,
- Wewnętrzna M z wycięciem (tylko w szafkach MERIVOBOX z uchwytami).

Gotowy układ, atrapa i pod nią szuflada z wycięciem, to pozycja z dopiskiem „syfon”.

## 4. Szafki dolne z listwami Vello

Korpus ma **776** wysokości i stoi na cokole **100**. Wtedy pod listwę wchodzi zmywarka 820.
W jednym ciągu nie mieszaj ich z szafkami 720 ani 770, bo blat wyjdzie na dwóch wysokościach.

Na **ostatniej** stronie okna parametrów:

| pole | co wybierasz |
| --- | --- |
| Lewy, Prawy | „Z wycięciem”, gdy obok stoi następna szafka. „Pełny (skrajny)”, gdy bok widać na końcu ciągu |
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

## 10. Aktualizacja

Gdy wyjdzie nowsza biblioteka, na dole okna ParamStudio pojawi się przycisk. W oknie „Biblioteka” przycisk nazywa się wtedy
**„Aktualizuj szafki”**. Zamknij KD Max i kliknij.

- Zmienione szafki zostaną podmienione, a nowe dopisane.
- Szafki z biblioteki, które sam przerobiłeś w KD Max, zostają Twoje. Program napisze, które.
- Szafki już wstawione w projekcie się nie zmieniają. Żeby mieć nową wersję, wstaw je jeszcze raz.

## 11. Powrót do stanu sprzed wgrania

1. Zamknij KD Max.
2. W folderze KD Max otwórz folder `kopia_przed_szafkami_<data>`.
3. Kliknij dwa razy `przywroc.bat`.

Kopia to stan z chwili wgrania. Szafki dodane do biblioteki KD Max później znikną, więc przywracaj od razu, a nie po tygodniach.

## 12. Gdy coś nie działa

| co widzisz | co zrobić |
| --- | --- |
| „KD Max jest otwarty” | zamknij cały KD Max i kliknij jeszcze raz |
| „Te szafki już masz” | nic, wszystko jest wgrane |
| „są już obiekty o tych samych nazwach, ale inne” | masz takie szafki z innego źródła; program ich nie nadpisuje i niczego nie zmienia |
| „brakuje obiektów, na których stoją te szafki” | biblioteka KD Max różni się od standardowej V6 PL, nic nie zostało zmienione |
| „nie ma … modeli wyposażenia” | szafki działają, na rysunku brakuje tylko np. wkładu na sztućce |

Przed produkcją sprawdź wymiary w KD Max na swoim projekcie.

Modele 3D szuflad i koszy należą do ich producentów (Blum, Peka). Używaj ich w swoich projektach, nie rozdawaj dalej.
