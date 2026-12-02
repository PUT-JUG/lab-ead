# Lab 06 - Analiza i wstępne przetwarzanie danych
<!-- <-- https://www.kaggle.com/pmarcelino/comprehensive-data-exploration-with-python> -->

## Wprowadzenie
Przedmiotowe zajęcia wykorzystują [zbiór danych](https://www.kaggle.com/c/house-prices-advanced-regression-techniques/data), lub [alternatywny link](https://chmura.put.poznan.pl/s/yEjnsKCyvcUn7A9). Zbiór zawiera informację o cenach sprzedaży nieruchomości oraz ich cechy. Zapoznaj się z opisem poszczególnych kolumn.  W EAD chodzi o zrozumienie zależności między cechami w tym dla przedmiotowego datasetu zależności między cechami a ceną sprzedaży. 

### Macierz korelacja a metryki podobieństwa
Macierz korealacji jest dość popularnym sposobem analizy  zależności między poszczególnymi parami cech. Najbardziej powszechni stosowana korelacja Pearsona (`df.corr()`)  umożliwia wykrycie relacji z silnym komponentem liniowym, w przypadku niektórych typów nieliniowości można stosować metody bazujące na korelacji rozkładu (korelacje Spearmana (`df.corr('spearman')`)) 

Wykrycie bardziej złożonych zależności może nie być możliwe. W praktyce stosowane są również inne metody umożliwiające ocenę zależności między poszczególnymi cechami:
![pairwise similarity](_images/MICvsCORR.png)

- [MIC](https://medium.com/@rhondenewint93/on-maximal-information-coefficient-a-modern-approach-for-finding-associations-in-large-data-sets-ba8c36ebb96b) (maximal information coefficient) pozwala na mapowanie zależności o charakterze wielomianowym lub harmonicznym. Macierz podobieństwa jest symetryczna.
- [Współczynnik ξ Chatterjee](https://doi.org/10.1080/01621459.2020.1758115) (Chatterjee's xi). Współczynnik oparty na rangach: dane sortuje się według cechy X i sprawdza, jak bardzo zmieniają się rangi cechy Y między kolejnymi obserwacjami. Przyjmuje wartość bliską 0, gdy cechy są niezależne, oraz 1, gdy Y jest (dowolną, także niemonotoniczną) funkcją X. Współczynnik jest niesymetryczny: ξ(X→Y) mierzy, na ile Y da się wyznaczyć na podstawie X (np. dla Y = X² mamy ξ(X→Y) ≈ 1, natomiast ξ(Y→X) jest małe, bo znając X² nie znamy znaku X).
Funkcja `scipy.stats.chatterjeexi` (scipy ≥ 1.15) przyjmuje wyłącznie wartości liczbowe, dlatego cechy nominalne należy wcześniej zakodować (np. `cat.codes`). W dalszej części zajęć spróbujesz zastosować tę metodę w celu porównania z macierzą korelacji.
``` python
import numpy as np
import pandas as pd
from scipy.stats import chatterjeexi

# kodowanie cech nominalnych liczbami (brak wartości -> NaN)
df_enc = df_train.apply(lambda s: s if pd.api.types.is_numeric_dtype(s)
                        else s.astype('category').cat.codes.replace(-1, np.nan))
cols = df_enc.columns
xi_mat = pd.DataFrame(index=cols, columns=cols, dtype=float)
for x in cols:          # kolumna: cecha objaśniająca X
    for y in cols:      # wiersz: cecha objaśniana Y
        ok = df_enc[x].notna() & df_enc[y].notna()
        xi_mat.loc[y, x] = chatterjeexi(df_enc.loc[ok, x], df_enc.loc[ok, y]).statistic
```  

> **Uwagi do interpretacji:**
> - Wartości na przekątnej nie są równe dokładnie 1 – dla `n` obserwacji bez powtórzeń maksymalna wartość ξ wynosi `1 - 3/(n+1)` (dla `n = 500` to ok. 0,994; dla małych zbiorów wyraźnie mniej). Dla cech niezależnych ξ może być lekko ujemne.
> - Gdy cecha X zawiera powtarzające się wartości (remisy, np. `OverallQual` lub zakodowane cechy nominalne), kolejność obserwacji o tej samej wartości X jest arbitralna, więc wynik zależy od kolejności wierszy w ramce danych. Po przetasowaniu danych (`df_enc.sample(frac=1)`) wartości ξ mogą się nieznacznie zmienić – warto to sprawdzić przed wyciąganiem wniosków z niewielkich różnic.

### Przebieg ćwiczenia

Podczas laboratorium spróbuj uruchomić i przyswoić sobie metodykę analizy części cech zaprezentowaną w [notatniku](https://www.kaggle.com/code/pmarcelino/comprehensive-data-exploration-with-python). Klikając przycisk `Copy and Edit` możesz uruchamiać poszczególne sekcje i modyfikować ich działanie. Spróbuj zrozumieć logikę procesu eksploracji który obejmuje:

1. Analizę poszczególnych zmiennych, usuwanie outlierów   
2. Analizę zależności między zmiennymi w formie wykresu punktowego, analizy współczynnika korelacji   
3. Analizę rozkładów poszczególnych zmiennych, oraz porównanie go z standardowymi rozkładami (np. normalnym) lub rozkładami innych zmiennych.   
4. W końcowym etapie analiza może zakończyć się wnioskami dotyczącymi istotności poszczególnych zmiennych oraz relacji między nimi.

### Dalsze działania
Po przeanalizowaniu zawartości notatnika spróbuj wprowadzić następujące zmiany:

1. Zmodyfikuj procedurę usuwającą outliery. W tym celu dla sekcji `Out liars->Univariant analysis` wyświetl zawartość kolumny `SalesPrice` jako box plot.    
2. Dokonaj usunięcia outlierów traktując jako outliery elementy znajdujące się poza zakresem  `<Q1 - 1.5*IRQ, Q3 + 1.5*IRQ>`, gdzie `IRQ=Q3-Q1`. Do wyznaczenia wartości kwartyli wykorzystaj metodę `DataFrame.quantile(q=q)`, gdzie `q` jest wartością kwantyla (dla `Q1` wynosi 0.25, dla `Q3` 0.75)    
3. Popraw procedurę usuwania odstających wartości w sekcji `Bivariate analysis` tak żeby indeksy wartości odstających były określane przez podanie zakresu odczytanego z wykresu. Spróbuj znaleźć zmienne dla których pojawia się podobne zjawisko   
4. Przeanalizuj kolumnę `2ndFlrSF` określ z jakimi innymi cechami jest silnie (korelacja >0.6) skorelowana.   
5. Zastanów się i spróbuj uzasadnić czy warto do klasyfikacji wykorzystać równocześnie cechy `1stFlrSF` i `TotalBsmtSF`   
6. Zamiast macierzy korelacji wykorzystaj metodę analizy opartą o współczynnik ξ Chatterjee   
7. Wybierając cechy numeryczne i nominalne spróbuj ocenić dokładność klasyfikacji przy pomocy lasu drzew. Wybierz 2 zestawy cech bazując na macierzy korelacji i współczynniku ξ Chatterjee. Zastanów się czy w macierzy ξ, jeśli celem jest predykcja ceny, to czy brać pod uwagę wyniki w wierszu czy kolumnie? Pamiętaj żeby wykorzystać zbiór uczący i testowy, a parametry preprocessingu wyznaczone dla zbioru uczącego zastosować dla zbioru testowego (bez ich ponownego liczenia)
<!-- 8. Na podstawie własnej analizy i przekształceń wybierz 4 cechy, które twoim zdaniem będą najlepiej reprezentowały cenę i stosując metodę z poprzednich zajęć (las drzew) spróbuj ocenić dokładność klasyfikacji i porównać ją z pkt 7. Pamiętaj, że dla zbioru testowego należy przeprowadzić te same procedury przetwarzania, z tym, że np. wyznaczone dla zbioru uczącego zakresy kwartyli i IRQ, wyznaczony model normalizacji, należy zastosować bezpośrednio na zbiorze testowym bez ponownego wyznaczania wartości. -->

<!-- ### Analiza wartości 0
Traktowanie wartości '0' jako brakującej.
   - Ile jest elementów, które mają cenę sprzedaży równą 0?
   - Przeanalizuje przykładowe wiersze i zastanów się z czego to wynika
   - Dla elementów z ceną '0' Wyświetl wykres `scatter` i przeanalizuje czy istnieje korelacja między tymi elementami 
   - czy ich usunięcie wpłynie na poprawę jakości klasyfikacji? -->
---
Autor: *Piotr Kaczmarek*chatterjeexi