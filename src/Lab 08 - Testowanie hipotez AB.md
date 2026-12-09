# Lab 09 - Testowanie hipotez A/B

**Cele zajęć:** po zajęciach potrafisz wyznaczyć przedział ufności (bootstrap i rozkład t-Studenta), przeprowadzić test A/B, zinterpretować p-value, oszacować moc testu i potrzebną liczebność próby, a także rozpoznać typowe pułapki: podglądanie wyników i porównywanie nieporównywalnych badań.

Punkty oznaczone *(opcjonalne)* są dla chętnych. Wykonaj je, jeśli zostanie Ci czas po zrealizowaniu pozostałych.

Biblioteki używane w trakcie zajęć:
```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import sklearn.utils
from scipy import stats
```

## Przedziały ufności
Przedział ufności pozwala na oszacowanie możliwego zakresu zmienności statystyki z założonym prawdopodobieństwem (zazwyczaj 95%).

Wykonaj następujący kod, który z próby (`x1`) losuje 10000 próbek bootstrapowych o rozmiarze 50 elementów:
```python
x1_mean = 0
x1_stddev = 1
n_samples = 50
x1 = np.random.normal(loc=x1_mean, scale=x1_stddev, size=n_samples)
means = []
n_boot = 10000
for i in range(n_boot):
    boot = sklearn.utils.resample(x1, replace=True, n_samples=n_samples)
    means.append(np.mean(boot))
```
Wyświetl histogram, sprawdź, czy rozkład ma charakter rozkładu normalnego, oraz wyznacz wartość średnią (`mn_boot`) i odchylenie standardowe (`sd_boot`) średnich bootstrapowych.

Spróbuj teraz oszacować przedział ufności dla poziomu ufności 0.95.
Przedział ufności danego parametru *θ* mieści się w zakresie (*θ<sub>1</sub>*; *θ<sub>2</sub>*) i opisany jest równaniem:

![przedzial_ufnosci](_images/lab_07/przedzial_ufnosci.svg)

gdzie *ɑ* jest nazywane poziomem istotności.

Zadanie wykonaj na 3 sposoby:

1. Zakładając poziom ufności 0.95, posortuj wektor `means` i usuń z niego po 2.5% skrajnych elementów z każdej strony. Następnie odczytaj wartości pierwszego i ostatniego elementu ze zbioru, elementy te będą kresem dolnym i górnym przedziału ufności (to samo daje `np.percentile(means, [2.5, 97.5])`).
   
2. Zakładając, że rozkład jest normalny, zastosuj rozkład t-Studenta i funkcję [t.interval](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.t.html):

```python
alpha = 0.05
SE = np.std(x1, ddof=1) / np.sqrt(len(x1))  # błąd standardowy średniej (to samo co stats.sem(x1))
t_student_interval = stats.t.interval(1 - alpha, df=n_samples - 1, loc=np.mean(x1), scale=SE)  # uwaga! pierwszy parametr oznacza poziom ufności
```

   Zweryfikuj, jaka jest różnica między przedziałem wyznaczonym metodą nr 1 i nr 2 oraz jaka jest różnica między błędem standardowym (`SE`) a odchyleniem standardowym średnich bootstrapowych (`sd_boot`).

3. *(opcjonalne)* Możesz również wykorzystać funkcję [`stats.bootstrap`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.bootstrap.html), która wyznacza przedział ufności dowolnej statystyki metodą próbkowania bootstrapowego. Stosując tę metodę, określ przedział ufności dla wartości średniej i odchylenia standardowego. Sprawdź, czy otrzymane przedziały zawierają teoretyczną wartość średnią i odchylenie standardowe, które zostały podane jako argumenty funkcji generującej przebieg:

```python
bs_mean = stats.bootstrap((x1,), np.mean, confidence_level=0.95, n_resamples=10000, method='percentile')
bs_std = stats.bootstrap((x1,), np.std, confidence_level=0.95, n_resamples=10000, method='percentile')
print(bs_mean.confidence_interval, bs_std.confidence_interval)
```

   Parametr `method='BCa'` (domyślny) koryguje przedział o obciążenie i skośność rozkładu statystyki.

### Co właściwie znaczy „95%”?

Poziom ufności 95% nie oznacza, że prawdziwa średnia leży w **tym konkretnym** przedziale z prawdopodobieństwem 95%. Oznacza, że jeśli wielokrotnie powtórzysz eksperyment, to ok. 95% tak wyznaczonych przedziałów obejmie prawdziwą wartość. Sprawdź to:

```python
rng = np.random.default_rng(1)
n, n_exp, mu = 20, 100, 0
fig, ax = plt.subplots(figsize=(6, 10))
miss = 0
for i in range(n_exp):
    x = rng.normal(mu, 1, n)
    lo, hi = stats.t.interval(0.95, df=n - 1, loc=x.mean(), scale=stats.sem(x))
    hit = lo <= mu <= hi
    miss += not hit
    ax.hlines(i, lo, hi, color='tab:blue' if hit else 'tab:red')
    ax.plot(x.mean(), i, '|', color='k')
ax.axvline(mu, color='k', ls='--')
ax.set_title(f'{miss} z {n_exp} przedziałów nie zawiera μ')
plt.show()
```

Zanim uruchomisz kod, zgadnij, ile przedziałów będzie czerwonych. Uruchom kod kilka razy ze zmienionym ziarnem (`default_rng(2)`, `default_rng(3)`, ...). Czy liczba czerwonych przedziałów jest stała?

### Rozkład skośny

Spróbuj teraz wygenerować i wyświetlić histogram dla rozkładu skośnego:

```python
x2 = stats.skewnorm.rvs(a=5, size=50)
```

Dla rozkładu skośnego mediana i wartość średnia nie pokrywają się. Załóżmy, że chcesz oszacować przedział ufności dla wartości średniej (wartość teoretyczna wynosi `stats.skewnorm.mean(5)` ≈ `0.78`). Zastosuj metodę 1 lub 3 oraz metodę 2. Określ przedziały ufności i porównaj różnice między metodami z tymi, które obserwowałeś dla rozkładu normalnego.

*(opcjonalne)* Która z tych metod jest w tym przypadku dokładniejsza? Odpowiedz na podstawie danych: zmodyfikuj kod z poprzedniego punktu tak, aby losował próby z `stats.skewnorm` o rozmiarze `n=10`, i dla 500 eksperymentów policz, jaki odsetek przedziałów (z rozkładu t oraz z `stats.bootstrap(..., method='BCa', n_resamples=999)`) zawiera prawdziwą średnią. Metoda dokładniejsza to ta, której pokrycie jest bliższe 95%.

### Prawdopodobieństwo testowe (p-value)

Prawdopodobieństwo testowe (*p*) to prawdopodobieństwo otrzymania, **przy założeniu, że hipoteza *H<sub>0</sub>* jest prawdziwa**, wartości statystyki równej zaobserwowanej lub bardziej skrajnej. Jeśli *p* < *ɑ*, zaobserwowana wartość leży poza przedziałem wartości typowych dla *H<sub>0</sub>* i hipotezę *H<sub>0</sub>* odrzucamy.

P-value **nie jest** prawdopodobieństwem, że *H<sub>0</sub>* jest prawdziwa.

## Testy A/B

Celem testów jest sprawdzenie, czy różnica między dwoma zbiorami A i B jest istotna. Najczęściej test ten dotyczy oceny wartości średniej i określenia, czy np. wartość średnia zbioru B leży poza przedziałem ufności wyznaczonym dla tej statystyki w zbiorze A.

Procedura testowania A/B polega na przyjęciu następujących hipotez:
- hipoteza *H<sub>0</sub>*: nie ma różnicy między zbiorem A i B,
- hipoteza alternatywna *H<sub>1</sub>*: istnieje istotna różnica między zbiorem A i B.

Założony poziom istotności (*ɑ*) wpływa na zakres przedziału ufności i określa prawdopodobieństwo popełnienia błędu I rodzaju, czyli odrzucenia hipotezy *H<sub>0</sub>* i przyjęcia hipotezy alternatywnej *H<sub>1</sub>*, mimo że *H<sub>0</sub>* jest prawdziwa.

*(opcjonalne)* Najprostsze podejście porównuje średnią B z przedziałem ufności A:

1. Wygeneruj 2 tablice losowe (A i B) o rozmiarze n=50 zmiennych i rozkładzie normalnym, różniące się wartością oczekiwaną (odpowiednio 0 i 0.2) oraz odchyleniem standardowym (odpowiednio 1 i 0.5).
2. Stosując wybraną metodę, określ przedział ufności dla zmiennej A.
3. Na poziomie istotności (*ɑ*=0.05) zweryfikuj hipotezę, że zmienna losowa A ma inną wartość średnią niż zmienna losowa B. Jeśli wartość średnia B mieści się w przedziale ufności wyznaczonym dla zmiennej A, nie można odrzucić hipotezy *H<sub>0</sub>*. Pamiętaj jednak, że ta metoda jest tylko przybliżona: traktuje średnią B jak wartość dokładną i pomija jej niepewność (B też jest próbą losową).

Żeby uwzględnić niepewność obu prób, użyj T-Testu (dla zmiennych o rozkładzie zbliżonym do normalnego) lub testu permutacyjnego (dla zmiennych o dowolnym rozkładzie). Testy te pozwalają wyznaczyć wartość prawdopodobieństwa testowego:

1. T-Test (wariant Welcha, bez założenia równych wariancji):
```python
n_samples = 50
rvs1 = stats.norm.rvs(loc=0, scale=1, size=n_samples)
rvs2 = stats.norm.rvs(loc=0.2, scale=0.5, size=n_samples)
t_stat, p_value = stats.ttest_ind(rvs1, rvs2, equal_var=False)  # nie nazywaj wyniku `stats` - nadpiszesz moduł!
```

2. Test permutacyjny
```python
def statistic(x, y, axis=0):
    return np.mean(x, axis=axis) - np.mean(y, axis=axis)

res = stats.permutation_test((rvs1, rvs2), statistic,
                             n_resamples=9999, alternative='two-sided')
p_value = res.pvalue
```
 W testach 1 i 2 otrzymaną wartość prawdopodobieństwa testowego porównaj z założonym poziomem istotności. Jeśli `p_value` < *ɑ*, hipotezę *H<sub>0</sub>* można odrzucić i przyjąć hipotezę alternatywną.

## Moc testu

 Spróbuj powtórzyć testy z poprzedniego punktu wielokrotnie (np. 1000 razy, za każdym razem losując nowe `rvs1` i `rvs2`) i określ, jakie jest prawdopodobieństwo tego, że wynik testu będzie poniżej założonego poziomu istotności.

 Wartość, którą otrzymasz, jest nazywana mocą testu (1 − *β*). Jest to prawdopodobieństwo odrzucenia *H<sub>0</sub>*, gdy prawdziwa jest *H<sub>1</sub>*, czyli prawdopodobieństwo uniknięcia błędu II rodzaju (nieodrzucenia *H<sub>0</sub>* mimo prawdziwości *H<sub>1</sub>*).

 *(opcjonalne)* Moc testu możemy również oszacować bez generowania nowych danych z rozkładu: losuj 1000 razy próbki bootstrapowe z posiadanych `rvs1` i `rvs2` (każdą osobno, ze zwracaniem), wykonaj dla każdej pary T-Test i policz odsetek wyników z `p_value` < *ɑ*. Porównaj wynik z mocą wyznaczoną symulacyjnie.

 Możliwe jest również analityczne oszacowanie mocy testu lub określenie liczebności próby, która pozwala na uzyskanie wyniku o określonej mocy.
 W tym celu należy wskazać oczekiwaną wielkość efektu, która określona parametrem Cohen's *d* ma postać: ![effect_size](_images/lab_07/effect_size.svg)

 Wyznacz wielkość efektu dla badanej poprzednio próby `rvs1` i `rvs2` i oblicz moc testu:

 ```python
from statsmodels.stats.power import TTestIndPower

analysis = TTestIndPower()
result = analysis.solve_power(effect, power=None, nobs1=len(rvs1), ratio=len(rvs2)/len(rvs1), alpha=alpha)
 ```

 W funkcji `solve_power`, podstawiając wartość `None` pod wybrany argument i uzupełniając wartości pozostałych argumentów, można wyznaczyć np. liczebność próby, która powinna zostać zarejestrowana, żeby uzyskać założoną moc testu przy szacowanej wielkości efektu. Zanim policzysz, zgadnij: ile obserwacji w każdej grupie potrzeba, żeby uzyskać moc testu na poziomie 90%? Następnie sprawdź to obliczeniowo.

 Zamiast jednej liczby wyświetl krzywe mocy w zależności od liczebności próby dla kilku wielkości efektu (mały, średni i duży efekt wg Cohena):

 ```python
analysis.plot_power(dep_var='nobs', nobs=np.arange(5, 300), effect_size=np.array([0.2, 0.5, 0.8]), alpha=alpha)
plt.axhline(0.9, ls='--', color='k')
plt.show()
 ```

## Pułapka: podglądanie wyników

W praktyce test A/B trwa kilka tygodni, a wyniki są dostępne na bieżąco. Kuszące jest sprawdzanie p-value codziennie i zakończenie testu, gdy tylko wynik będzie istotny. Sprawdź, czym to grozi, symulując **test A/A**, w którym obie grupy pochodzą z tego samego rozkładu (*H<sub>0</sub>* jest prawdziwa, więc każdy istotny wynik to błąd I rodzaju):

```python
rng = np.random.default_rng(0)
alpha = 0.05
n_days, n_per_day, n_exp = 20, 50, 1000
fp_end = 0   # błędy I rodzaju, gdy sprawdzamy wynik tylko raz, na końcu
fp_peek = 0  # błędy I rodzaju, gdy kończymy test przy pierwszym p < alpha
for _ in range(n_exp):
    a = rng.normal(0, 1, n_days * n_per_day)
    b = rng.normal(0, 1, n_days * n_per_day)
    p_daily = [stats.ttest_ind(a[:k], b[:k]).pvalue
               for k in range(n_per_day, n_days * n_per_day + 1, n_per_day)]
    fp_end += p_daily[-1] < alpha
    fp_peek += min(p_daily) < alpha
print(f'jeden test na końcu: {fp_end / n_exp:.1%}, podglądanie codziennie: {fp_peek / n_exp:.1%}')
```

1. Zanim uruchomisz kod, zgadnij, jaki będzie odsetek fałszywych alarmów w obu wariantach.
2. Dla jednego eksperymentu narysuj wykres `p_daily` w funkcji dnia z linią poziomą na wysokości *ɑ*. Jak zachowuje się p-value, gdy *H<sub>0</sub>* jest prawdziwa?
3. *(opcjonalne)* Jak zmienia się odsetek fałszywych alarmów, gdy wydłużysz test do 60 dni?
4. Najprostsze lekarstwo to ustalenie liczebności próby **przed** testem (np. za pomocą `solve_power`) i jednokrotne sprawdzenie wyniku po jej zebraniu.

## Zadanie: szczepionki na COVID-19

W listopadzie 2020 r. dwie firmy ogłosiły wyniki badań klinicznych III fazy szczepionek na COVID-19:

- [Pfizer/BioNTech](https://www.pfizer.com/news/press-release/press-release-detail/pfizer-and-biontech-conclude-phase-3-study-covid-19-vaccine): ok. 43 000 uczestników, czyli ok. 21 500 w grupie zaszczepionej i tyle samo w grupie placebo,
- [Moderna](https://www.bbc.com/news/health-54902908) (wyniki wstępne): ok. 30 000 uczestników, czyli ok. 15 000 w grupie zaszczepionej i tyle samo w grupie placebo.

Liczebności grup są przybliżone: przyjmij podane wartości.

### Część 1: porównanie naiwne

W mediach pojawiły się porównania „która szczepionka jest lepsza” oparte na liczbie zakażonych wśród zaszczepionych: w badaniu Pfizera zakaziło się **8** z 21 500 zaszczepionych, a w badaniu Moderny **5** z 15 000.

1. *(opcjonalne)* Stwórz dla każdej szczepionki wektor binarny o długości równej liczbie zaszczepionych, w którym 1 oznacza osobę zakażoną. Wyznacz odsetek zakażonych i jego odchylenie standardowe.
2. *(opcjonalne)* Wyznacz metodą bootstrapową przedział ufności 95% odsetka zakażonych. Wskazówka: próbka bootstrapowa wektora zero-jedynkowego o długości *n* i średniej *p̂* zawiera liczbę jedynek o rozkładzie dwumianowym, więc zamiast losować wektory o długości 21 500 możesz użyć `rng.binomial(n, p_hat, size=10000) / n`.
3. Zweryfikuj hipotezę, że odsetki zakażonych w obu grupach są równe. Dane zero-jedynkowe zapisz w tabeli kontyngencji (wiersze: szczepionki, kolumny: zakażeni / niezakażeni) i zastosuj test chi-kwadrat (szczegóły tego testu poznasz na kolejnych zajęciach):

   ```python
   table = [[8, 21500 - 8], [5, 15000 - 5]]
   res = stats.chi2_contingency(table)
   print(res.pvalue)
   print(res.expected_freq)
   ```

   Test chi-kwadrat jest przybliżeniem, które wymaga, aby liczności oczekiwane (`res.expected_freq`) w każdej komórce tabeli wynosiły co najmniej 5. Sprawdź, czy ten warunek jest spełniony. Jeśli nie jest, użyj dokładnego testu Fishera (`stats.fisher_exact(table)`).
4. Wyznacz aktualną moc testu (`proportion_effectsize` i `NormalIndPower`).
5. *(opcjonalne)* Oblicz, jaka powinna być liczebność grup (przy wielkości efektu oszacowanej na posiadanej próbie), aby z prawdopodobieństwem 60% wykryć istotną różnicę między szczepionkami.

### Część 2: prawdziwa skuteczność

Liczba zakażonych wśród zaszczepionych zależy nie tylko od szczepionki, ale też od tego, ile wirusa krążyło w danym miejscu i czasie. Dlatego w badaniach klinicznych porównuje się grupę zaszczepioną z grupą placebo, która uczestniczyła w badaniu w tych samych warunkach. Pełne dane:

| Badanie | Zakażeni wśród zaszczepionych | Zakażeni w grupie placebo |
|---|---|---|
| Pfizer/BioNTech | 8 / 21 500 | 162 / 21 500 |
| Moderna | 5 / 15 000 | 90 / 15 000 |

Skuteczność szczepionki (*vaccine efficacy*) to względne zmniejszenie ryzyka zakażenia:

*VE* = 1 − (odsetek zakażonych wśród zaszczepionych) / (odsetek zakażonych w grupie placebo)

1. Wyznacz *VE* obu szczepionek i porównaj z wartościami podanymi w komunikatach prasowych (95% i 94.5%).
2. Wyznacz metodą bootstrapową przedziały ufności 95% dla *VE* obu szczepionek (losuj osobno liczbę zakażonych w grupie zaszczepionej i w grupie placebo). Narysuj oba rozkłady bootstrapowe na jednym wykresie.
3. Czy przedziały się pokrywają? Czy dane pozwalają stwierdzić, że jedna szczepionka jest skuteczniejsza od drugiej?
4. *(opcjonalne)* Porównaj odsetek zakażonych w grupach placebo obu badań. Co to mówi o warunkach, w jakich prowadzono badania?
5. Wyjaśnij w kilku zdaniach, dlaczego wniosek z części 1 był niepoprawny niezależnie od wyniku testu. Jakie badanie należałoby przeprowadzić, aby rzetelnie porównać obie szczepionki?

<!-- ****## Zadanie dla chętnych: Cookie Cats

[Cookie Cats](https://www.kaggle.com/datasets/yufengsui/mobile-games-ab-testing) to gra mobilna, w której gracz co pewien czas trafia na „bramkę” zmuszającą go do odczekania lub zapłaty. Twórcy sprawdzili testem A/B, czy przesunięcie pierwszej bramki z poziomu 30 (`gate_30`, grupa A) na poziom 40 (`gate_40`, grupa B) wpływa na to, czy gracze wracają do gry. Plik `cookie_cats.csv` zawiera kolumny:

- `userid` - identyfikator gracza,
- `version` - grupa testowa (`gate_30` lub `gate_40`),
- `sum_gamerounds` - liczba rozegranych rund w pierwszym tygodniu,
- `retention_1`, `retention_7` - czy gracz wrócił do gry 1 dzień / 7 dni po instalacji.

1. Wczytaj dane i sprawdź, czy grupy są podobnej wielkości.
2. Wyznacz retencję po 1 i po 7 dniach w każdej grupie. Wyznacz metodą bootstrapową (`stats.bootstrap`) przedział ufności 95% dla **różnicy** retencji między grupami i narysuj rozkład bootstrapowy tej różnicy. Czy przedział zawiera 0? Przy tak dużym zbiorze ustaw `n_resamples=1000` i `batch=100`, w przeciwnym razie zabraknie pamięci.
3. Zweryfikuj hipotezę o braku różnicy w retencji po 7 dniach testem chi-kwadrat. Tabelę kontyngencji utwórz za pomocą `pd.crosstab(df['version'], df['retention_7'])` i sprawdź warunek liczności oczekiwanych.
4. Narysuj histogram `sum_gamerounds`. Znajdź obserwację odstającą i sprawdź, jak wpływa na wynik T-Testu i testu permutacyjnego dla tej zmiennej.
5. Wyznacz moc testu z punktu 3 (`statsmodels.stats.power.NormalIndPower` i wielkość efektu `statsmodels.stats.proportion.proportion_effectsize`). Ilu graczy potrzeba w każdej grupie, żeby wykryć różnicę retencji 0.5 punktu procentowego z mocą 80%?
6. Podejmij decyzję: czy przesunąć bramkę na poziom 40? Uzasadnij ją w 2-3 zdaniach, tak jakbyś pisał(a) do kierownika produktu.** -**->


<!-- ## Testowanie hipotez dla rozkładów wielomianowych (multinomiar distribution) -->


---
Autorzy: *Piotr Kaczmarek* i *Jakub Tomczyński*
