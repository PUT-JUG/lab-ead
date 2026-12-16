# Projekt Blok 2_2026
# Eksploracyjna Analiza Danych: Czy uchwała antysmogowa oczyściła powietrze w Krakowie?

---

## 1. Cel projektu

Celem projektu jest eksploracyjna i statystyczna analiza danych historycznych dotyczących:

- stężenia zanieczyszczeń powietrza (PM10, benzo(a)piren) w wybranych miastach Polski,
- warunków meteorologicznych,
- interwencji regulacyjnych ograniczających tzw. niską emisję,

w celu:

1. identyfikacji trendów czasowych i różnic pomiędzy miastami,
2. określenia czynników wpływających na poziom zanieczyszczeń (pogoda, ogrzewanie, ruch drogowy),
3. oceny, czy i w jakim stopniu zakaz palenia paliwami stałymi w Krakowie przyczynił się do poprawy jakości powietrza,
4. budowy modelu predykcyjnego wystąpienia dnia z przekroczeniem normy PM10.

Projekt realizowany jest w duchu **eksploracyjnej analizy danych (EDA)** z wykorzystaniem metod statystycznych i elementów modelowania.

Pytanie badawcze, na które należy odpowiedzieć w świetle danych:

> **Jaka część poprawy jakości powietrza w Krakowie po 1 września 2019 r. może zostać przypisana uchwale antysmogowej, a jaka wynika z innych czynników?**

---

## 2. Kontekst

### Smog i niska emisja

Pył zawieszony PM10 (cząstki o średnicy do 10 µm) oraz PM2.5 należą do zanieczyszczeń o najlepiej udokumentowanym szkodliwym wpływie na zdrowie (choroby układu oddechowego i krążenia, nowotwory). Polska od lat należy do krajów UE o najwyższych stężeniach pyłu, a głównym źródłem zanieczyszczeń w sezonie grzewczym jest tzw. **niska emisja** – spalanie węgla i drewna w domowych piecach i kotłach. Pozostałe istotne źródła to transport drogowy, przemysł oraz napływ zanieczyszczeń z innych regionów.

Szczególnie dobrym znacznikiem spalania paliw stałych jest **benzo(a)piren (BaP)** – wielopierścieniowy węglowodór aromatyczny oznaczany we frakcji PM10, powstający przy niecałkowitym spalaniu węgla i drewna.

### Normy

| Zanieczyszczenie | Okres uśredniania | Wartość | Uwagi |
|---|---|---|---|
| PM10 | 24 h | 50 µg/m³ | dopuszczalne max. 35 dni przekroczeń w roku |
| PM10 | rok | 40 µg/m³ | wytyczne WHO (2021): 15 µg/m³ |
| BaP (w PM10) | rok | 1 ng/m³ | poziom docelowy |

### Uchwała antysmogowa dla Krakowa

Na mocy uchwały Sejmiku Województwa Małopolskiego z 2016 r. od **1 września 2019 r.** na terenie Krakowa obowiązuje całkowity zakaz stosowania paliw stałych (węgla i drewna) w instalacjach grzewczych. Kraków był pierwszym dużym miastem w Polsce, które wprowadziło taki zakaz.

Zakaz nie był jednak jedyną zmianą w analizowanym okresie. W tym samym czasie (wcześniej i później) m.in.:

- miasto prowadziło od wielu lat program dopłat do wymiany pieców,
- uchwały antysmogowe (o łagodniejszym charakterze, z okresami przejściowymi) przyjęły inne województwa, m.in. małopolskie (dla pozostałej części województwa) i śląskie,
- w 2018 r. uruchomiono ogólnokrajowy program „Czyste Powietrze” i wprowadzono normy jakości paliw stałych,
- sezony grzewcze różniły się istotnie temperaturą i warunkami rozprzestrzeniania zanieczyszczeń,
- w 2020 r. wystąpiły ograniczenia związane z pandemią COVID-19.

Kluczowym wyzwaniem projektu jest więc **oddzielenie efektu interwencji od trendu ogólnokrajowego i od wpływu pogody**.

---

## 3. Źródła danych

### 3.1 Dane GIOŚ – Państwowy Monitoring Środowiska

- [Bank danych pomiarowych GIOŚ](https://powietrze.gios.gov.pl/pjp/archives) – sekcja „Przygotowane dane do pobrania”
- Pliki `.zip` z wynikami pomiarów dla każdego roku (2000–2025), w środku pliki `.xlsx` dla poszczególnych zanieczyszczeń, np.:
  - `RRRR_PM10_24g.xlsx` – stężenia dobowe PM10,
  - `RRRR_PM10_1g.xlsx` – stężenia godzinowe PM10,
  - `RRRR_BaP(PM10)_24g.xlsx` – benzo(a)piren,
  - `RRRR_PM25_24g.xlsx` – PM2.5.
- Plik **„Metadane oraz kody stacji i stanowisk pomiarowych”** – lokalizacja, typ stacji (tło / komunikacyjna / przemysłowa), daty uruchomienia i zamknięcia, stare kody stacji.
- Zakres czasowy projektu: **2012–2024** (co najmniej kilka sezonów grzewczych przed i po wprowadzeniu zakazu).
- Jednostka: stacja–dzień (lub stacja–godzina).
- Dane podawane są w czasie CET.

⚠️ **Uwaga – jakość i spójność danych:**
Format plików nie jest jednolity pomiędzy latami. Przed połączeniem danych należy sprawdzić m.in.:

- układ wierszy nagłówka (różni się w starszych i nowszych plikach),
- separator dziesiętny (w części plików jest to przecinek),
- kody stacji – stacje zmieniały kody na przestrzeni lat (mapowanie starych kodów znajduje się w metadanych),
- okres działania stacji – stacje są uruchamiane i zamykane, co zmienia skład próby, z której liczona jest np. średnia dla miasta,
- rodzaj pomiaru – pliki `_24g` zawierają dobowe pomiary manualne, a pliki `_1g` pomiary automatyczne; część stacji (np. komunikacyjnych) w niektórych latach ma tylko pomiary automatyczne, więc brak stacji w pliku `_24g` nie oznacza, że stacja nie działała,
- braki danych i ich rozkład w czasie (np. dłuższe przerwy w pomiarach).

---

### 3.2 Dane meteorologiczne IMGW-PIB

- [Dane publiczne IMGW](https://danepubliczne.imgw.pl/data/dane_pomiarowo_obserwacyjne/dane_meteorologiczne/dobowe/synop/) – dobowe dane ze stacji synoptycznych.
- Pliki `RRRR_KKK_s.zip`, gdzie `KKK` to kod stacji, np.:

| Miasto | Stacja IMGW | Kod |
|---|---|---|
| Kraków | Kraków-Balice | 566 |
| Warszawa | Warszawa-Okęcie | 375 |
| Wrocław | Wrocław | 424 |
| Poznań | Poznań | 330 |
| Łódź | Łódź-Lublinek | 465 |
| Katowice | Katowice | 560 |

- Każde archiwum zawiera dwa pliki: `s_d_KKK_RRRR.csv` (m.in. temperatury min./max., opad, pokrywa śnieżna) oraz `s_d_t_KKK_RRRR.csv` (m.in. średnia temperatura, prędkość wiatru, wilgotność, ciśnienie, zachmurzenie, opad).
- Pliki nie mają nagłówka, kodowanie `cp1250`. Opis kolumn: pliki `s_d_format.txt` i `s_d_t_format.txt` w tym samym katalogu.

Przykład wczytania danych:

```python
import pandas as pd

cols = ['nsp', 'name', 'y', 'm', 'd', 'nos', 'w_nos', 'fws', 'w_fws', 'temp', 'w_temp',
        'cpw', 'w_cpw', 'rh', 'w_rh', 'ppps', 'w_ppps', 'pppm', 'w_pppm',
        'opad_dzien', 'w_opad_dzien', 'opad_noc', 'w_opad_noc']
met = pd.read_csv('s_d_t_566_2019.csv', header=None, names=cols, encoding='cp1250')
met['date'] = pd.to_datetime(dict(year=met.y, month=met.m, day=met.d))
```

⚠️ **Uwaga:**
Stacja meteorologiczna (np. Kraków-Balice, położona poza miastem) nie odzwierciedla w pełni warunków w centrum miasta. Dane meteorologiczne nie zawierają również bezpośredniej informacji o inwersji temperatury ani wysokości warstwy mieszania, które silnie wpływają na kumulację zanieczyszczeń – należy rozważyć, jakie dostępne zmienne mogą je przybliżać.

Warto rozważyć wykorzystanie innych źródeł danych (np. dane godzinowe, dodatkowe stacje meteorologiczne, dane o natężeniu ruchu, kalendarz świąt i ferii).

---

## 4. Definicje operacyjne

Na potrzeby projektu należy **jawnie zdefiniować**:

- **Stężenie dla miasta** – np. średnia ze stacji danego typu (tło miejskie / komunikacyjne), mediana, wybrana pojedyncza stacja lub stały zestaw stacji działających w całym okresie analizy.
- **Sezon grzewczy** – np. październik–marzec lub definicja oparta o temperaturę (np. dni ze średnią temperaturą poniżej progu).
- **Dzień smogowy** – np. dzień z przekroczeniem 50 µg/m³ PM10 (na ilu stacjach? dla średniej z miasta?).
- **Okres przed i po interwencji** – np. sezony 2012/13–2018/19 oraz 2019/20–2023/24.
- **Grupa kontrolna** – miasta, które posłużą jako punkt odniesienia dla Krakowa (min. 3).

Przyjęte definicje muszą być:

- jednoznaczne,
- uzasadnione,
- konsekwentnie stosowane w całej analizie.

⚠️ **Uwaga:**
Wybór stacji i miast kontrolnych może mieć istotny wpływ na wyniki analizy. Zmiana składu stacji w czasie może sama w sobie powodować pozorny trend. Miasta kontrolne powinny być możliwie podobne do Krakowa (wielkość, struktura źródeł emisji, położenie), jednak należy pamiętać, że w części z nich również wprowadzano działania antysmogowe – wybór grupy kontrolnej należy uzasadnić i przedyskutować jego ograniczenia.

---

## 5. Zadania projektowe

### Część I – Analiza czasowa i przestrzenna

1. Przeprowadź analizę jakości danych (braki, okresy działania stacji, zmiany kodów, wartości odstające) i opisz przyjęty sposób ich obsługi.
2. Przeprowadź analizę stężeń PM10 i BaP:
   - w czasie:
     - trend długoterminowy,
     - sezonowość roczna (sezon grzewczy vs. pozagrzewczy),
     - cykl tygodniowy (dni robocze vs. weekendy) i – opcjonalnie – dobowy (dane godzinowe),
   - pomiędzy miastami i typami stacji:
     - czy miasta różnią się poziomem i dynamiką zmian?
     - czy istnieją grupy miast lub stacji o podobnych wzorcach (możesz użyć np. klasteryzacji)?
3. Wyznacz metryki opisujące jakość powietrza w poszczególnych latach/sezonach (np. średnia sezonowa, liczba dni smogowych, percentyle) i porównaj je z normami.
4. Wybierz **min. 3 miasta kontrolne** do porównań z Krakowem i uzasadnij wybór.
5. Porównaj zachowanie PM10 i BaP – czy oba wskaźniki zmieniają się w podobny sposób? Co z tego wynika dla identyfikacji źródeł zanieczyszczeń?

---

### Część II – Analiza czynników i ocena interwencji

1. Zbadaj i zinterpretuj zależności pomiędzy stężeniem zanieczyszczeń a:
   - temperaturą (jako wskaźnikiem zapotrzebowania na ogrzewanie),
   - prędkością wiatru, opadem, wilgotnością, ciśnieniem,
   - dniem tygodnia i typem stacji (jako wskaźnikami udziału transportu).
2. Zastosuj odpowiednie metody statystyczne:
   - korelacje (w tym miary zależności nieliniowych),
   - testy różnic pomiędzy grupami,
   - modele regresyjne (dobór modelu i transformacji zmiennych musi być uzasadniony).
3. Oceń efekt zakazu palenia paliwami stałymi w Krakowie:
   - porównanie „przed i po” dla samego Krakowa,
   - porównanie z miastami kontrolnymi (np. metoda różnicy w różnicach – *difference-in-differences*),
   - uwzględnienie warunków meteorologicznych,
   - sprawdzenie, czy przed interwencją Kraków i miasta kontrolne zmieniały się w podobnym tempie (założenie równoległych trendów),
   - analiza wrażliwości wyniku na przyjęte definicje (wybór stacji, miast kontrolnych, okresów).
4. Sformułuj odpowiedź na pytanie badawcze, podając oszacowanie efektu wraz z przedziałem ufności i jego interpretacją.

Prócz prezentacji wyników statystycznych należy zadbać o czytelną wizualizację zależności oraz ich interpretację.

⚠️ **Uwaga metodologiczna:**
Proste porównanie średnich „przed” i „po” nie jest wystarczające do oceny skutków interwencji. Należy rozważyć m.in.:

- trend, który występował niezależnie od interwencji (również w innych miastach),
- zmienność warunków pogodowych pomiędzy sezonami – pojedynczy ciepły lub zimny sezon może pozornie „potwierdzić” lub „obalić” efekt,
- autokorelację szeregów czasowych – kolejne dni nie są niezależnymi obserwacjami, co wpływa na szerokość przedziałów ufności,
- fakt, że interwencji poddano tylko jedno miasto – warto sprawdzić, jakie „efekty” uzyskuje się, gdy tę samą procedurę zastosuje się do miast, w których zakaz nie obowiązywał (test placebo).

Stężenia zanieczyszczeń mają rozkład silnie prawostronnie skośny – należy rozważyć analizę w skali logarytmicznej (efekty interpretowane wtedy jako zmiany procentowe).

W części II oczekuje się, że przeanalizowany zostanie wpływ min. 4 różnych czynników (lub ich kombinacji), w tym obowiązkowa jest ocena efektu uchwały antysmogowej. Poniżej przedstawiono listę przykładowych hipotez, które mogą być podstawą analizy (nie jest to lista wyczerpująca, nie ma również konieczności weryfikacji wszystkich hipotez) – można je modyfikować lub zastępować innymi:

1. H1: Średnie stężenie PM10 w Krakowie w sezonie grzewczym jest istotnie niższe po wprowadzeniu zakazu niż przed nim.
2. H2: Spadek stężeń w Krakowie po wprowadzeniu zakazu jest istotnie większy niż w miastach kontrolnych.
3. H3: Efekt zakazu pozostaje istotny po uwzględnieniu warunków meteorologicznych.
4. H4: Przed wprowadzeniem zakazu trendy stężeń w Krakowie i w miastach kontrolnych były równoległe.
5. H5: Spadek stężenia BaP po wprowadzeniu zakazu jest relatywnie większy niż spadek stężenia PM10.
6. H6: Zależność stężenia PM10 od temperatury jest nieliniowa i wykazuje efekt progowy związany z sezonem grzewczym.
7. H7: Zależność stężenia od temperatury w Krakowie osłabła po wprowadzeniu zakazu.
8. H8: Prędkość wiatru jest silniejszym czynnikiem kształtującym dobowe stężenia PM10 niż temperatura.
9. H9: Stężenia PM10 w weekendy są istotnie niższe niż w dni robocze, a różnica jest większa na stacjach komunikacyjnych niż na stacjach tła.
10. H10: Różnice w stężeniach między miastami zmniejszyły się w analizowanym okresie (konwergencja).

---

### Część III – Modelowanie ryzyka

1. Zbuduj model predykcyjny wystąpienia **dnia smogowego** w Krakowie (lub w wybranych miastach) w dniu następnym.
2. Dane treningowe: **do 31.12.2021**.
3. Predykcja: **2022–2023**.
4. Zmienna docelowa musi być jednoznacznie zdefiniowana, np. jako:
   - zmienna binarna (0/1) – przekroczenie 50 µg/m³ PM10,
   - zmienna kategoryczna określająca poziom zanieczyszczenia (np. dobry, umiarkowany, zły),
   - zmienna ciągła – stężenie PM10 (lub jego logarytm).
5. Podziel dane na zbiór treningowy i walidacyjny w sposób uwzględniający strukturę czasową danych (uzasadnij strategię).
6. Jako wejście modelu możesz wykorzystać m.in. stężenia z dni poprzednich, zmienne kalendarzowe i dane meteorologiczne. Dane meteorologiczne z dnia, dla którego wykonywana jest predykcja, mogą zostać użyte jako przybliżenie prognozy pogody – należy to jawnie zaznaczyć i przedyskutować. Niedopuszczalne jest wykorzystanie informacji o stężeniach z dnia, dla którego wykonywana jest predykcja (wyciek informacji).

#### Ocena modelu:
- zaproponuj min. jedną metrykę jakości (np. AUC, F1, precision/recall dla dni smogowych, MAE),
- porównaj model z prostym modelem bazowym (np. „jutro będzie tak samo jak dziś”),
- oceń zgodność predykcji z danymi rzeczywistymi, w szczególności dla dni o najwyższych stężeniach,
- przeanalizuj czynniki wpływające na predykcję (np. analiza cech istotnych w modelu) i odnieś je do wyników z Części II.

---

## 6. Wymagania formalne

- Wszystkie kluczowe wnioski części II muszą być poparte analizą statystyczną.
- Wartości *p* należy interpretować krytycznie.
- Wymagana jest czytelna wizualizacja danych.
- Kod powinien być:
  - czytelny,
  - modularny,
  - zgodny z dobrymi praktykami (np. PEP 8).

---

## 7. Kryteria oceny

| Element | Udział |
|------|------|
| Część I – Analiza danych | 25% |
| Część II – Analiza czynników i ocena interwencji | 30% |
| Część III – Modelowanie | 25% |
| Poprawność statystyczna | 10% |
| Wnioski i struktura raportu | 10% |
| **Razem** | **100%** |

🔧 **Dodatkowo:** do 20% za jakość kodu.

---

## 8. Forma oddania

- raport w formie Notebooka Jupyter (format `.ipynb`) podzielony na sekcje odpowiadające zadaniom projektowym,
- razem z raportem należy udostępnić kod źródłowy skryptów wywoływanych przez notebook oraz wszystkie dodatkowe wykorzystane dane (jeśli nie pochodzą z publicznych źródeł - w tym przypadku wystarczy, że w kodzie znajdą się odpowiednie zapytania do pobrania danych)
- jeśli w kodzie dane ładowane są z plików lokalnych należy dołączyć te pliki i stosować ścieżki względne
- całość (noteboook + kod + dane) należy spakować do archiwum `.zip` i przesłać na platformę e-kursy.


---
