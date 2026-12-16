# Lab 09 - Modelowanie danych: regresja
<!-- <-- https://www.kaggle.com/pmarcelino/comprehensive-data-exploration-with-python> -->
<script src='https://cdnjs.cloudflare.com/ajax/libs/mathjax/2.7.4/MathJax.js?config=default'></script>

## Wprowadzenie
Celem zajęć jest przedstawienie procedury budowy modelu opartego o analizę danych, który pozwala wyjaśnić relacje między nimi. Zasadniczo dla danych ciągłych model taki jest regresorem opisanym przez regresję liniową lub nieliniową. 

W przykładowej analizie realizowanej w ramach wprowadzenia będzie wykorzystywany [zbiór danych](./_resources/lab_07a/deflection.csv) zawierający dane z eksperymentu obciążania belki zmienną siłą, podczas którego rejestrowano ugięcie belki. Plik używa średnika jako separatora:

```python
import pandas as pd
data = pd.read_csv('deflection.csv', sep=';')
```

Dane mają postać:
![](./_resources/lab_07a/deflection.png)


### Regresja liniowa dla jednej zmiennej
Z otrzymanego wykresu możemy stwierdzić, że model opisujący zależność między obciążeniem a ugięciem jest modelem liniowym
$$D_{deflection} = a \cdot X_{load} + b$$ 

Współczynniki takiego modelu mogą być wyznaczone przy pomocy regresji liniowej. Do wyznaczenia regresji można użyć wielu różnych modułów: `scipy.stats.linregress`, `sklearn.linear_model.LinearRegression`, jednak na zajęciach będziemy wykorzystywali funkcję `statsmodels.formula.api.ols`, która dobrze integruje się z `pandas` i poza wyznaczeniem współczynników modelu pozwala na wyznaczenie również statystyk dotyczących istotności otrzymanych wyników oraz przedziałów ufności dla parametrów.

```python
from statsmodels.formula.api import ols
model = ols('Deflection ~ Load', data=data)
res = model.fit()
res.summary()
```
Model opisany jest w stylu języka `R`. Więcej informacji na temat definiowania modeli, które mogą być zarówno liniowe jak nieliniowe, obejmować zmienne kategoryczne i ciągłe, można znaleźć w [dokumentacji](https://www.statsmodels.org/dev/example_formulas.html).

Wartości przewidywane przez model można wyznaczyć metodą `predict` dopasowanego modelu (`res`, a nie `model`):
```python
data['Prediction'] = res.predict(data)
```

### Analiza wyników faza 1
Wynikiem metody `res.summary()` jest następujący zbiór danych: ![](./_resources/lab_07a/summary.png)

Warto zwrócić uwagę na następujące metryki:

- `R-squared` (R2) - [współczynnik determinacji](https://pl.wikipedia.org/wiki/Wsp%C3%B3%C5%82czynnik_determinacji), wyrażony jako iloraz wariancji wyników predykowanych z modelu do wariancji wyników rzeczywistych. Jest jedną z najpopularniejszych metryk opisujących dopasowanie modelu do danych: wartość 1 oznacza idealne dopasowanie, wartość 0 - model nie lepszy niż zwracanie wartości średniej. R2 nigdy nie maleje po dodaniu kolejnej zmiennej, dlatego przy porównywaniu modeli o różnej liczbie zmiennych należy używać `Adj. R-squared`, który uwzględnia liczbę parametrów. Otrzymana wartość wskazuje na bardzo dobre dopasowanie modelu do danych.
- `AIC`, `BIC` - kryteria informacyjne służące do **porównywania modeli** dopasowanych do tych samych danych (im mniejsza wartość tym lepiej). Pojedyncza wartość AIC/BIC nie mówi nic o jakości modelu - ma sens tylko w porównaniu z innym modelem.
- `coef` - kolumna zawiera wyestymowane współczynniki regresji dla obciążenia (`Load`) i składową stałą (`Intercept`), kolejne kolumny zawierają błąd standardowy współczynnika (`std err`), statystykę testową (`t`), p-value (`P>|t|`) oraz przedział ufności dla poziomu ufności 0.95.
- `F-statistic`, `Prob (F-statistic)` - test F sprawdzający, czy model jako całość wyjaśnia istotną część wariancji zmiennej zależnej (H0: wszystkie współczynniki poza stałą są równe 0). Statystyka F jest wykorzystywana również w teście ANOVA, który będzie omawiany na kolejnych zajęciach.
- `Omnibus`, `Prob(Omnibus)` - test D'Agostino sprawdzający, czy **residua mają rozkład normalny** (na podstawie skośności `Skew` i kurtozy `Kurtosis`). H0: residua mają rozkład normalny. Otrzymane `Prob(Omnibus)=0.063` jest p-value tego testu - przy poziomie istotności 0.05 nie ma podstaw do odrzucenia H0, choć wynik jest blisko granicy. Podobną informację niesie test `Jarque-Bera`.
- `Durbin-Watson` - statystyka badająca autokorelację residuów. Wartość bliska 2 oznacza brak autokorelacji, wartości bliskie 0 oznaczają, że kolejne residua są silnie skorelowane, czyli błąd ma charakter systematyczny (model nie uwzględnia jakiejś zależności). Otrzymana wartość 0.146 jest bardzo niska.
- `Cond. No.` - współczynnik uwarunkowania; duże wartości mogą wskazywać na współliniowość zmiennych lub problemy numeryczne (tutaj wynika głównie z dużych wartości `Load` - można je przeskalować).


Mogłoby się wydawać, że otrzymane wyniki są bardzo dobre (R2 = 1.000), jednak wartość statystyki Durbina-Watsona oraz graniczny wynik testu Omnibus mogą wskazywać na to, że występują inne, nieuwzględnione w modelu zależności. Aby to sprawdzić, należy przeanalizować residua:
``` python
import matplotlib.pyplot as plt
import statsmodels.api as sm

data['Prediction'] = res.predict(data)
residuals = res.resid  # Deflection - Prediction

fig, axs = plt.subplots(2, 2, squeeze=False)
data.plot.scatter(x='Load', y='Deflection', ax=axs[0,0])
data.plot(x='Load', y='Prediction', ax=axs[0,0], color='red')

axs[0,1].scatter(data['Load'], residuals)
axs[0,1].set_xlabel('Load')
axs[0,1].set_ylabel('Residual values')

axs[1,0].hist(residuals)
axs[1,0].set_xlabel('Residual values')
axs[1,0].set_ylabel('Frequency')

sm.qqplot(residuals, line='s', ax=axs[1,1])
plt.tight_layout()
```

a efektem jest wykres:

![](./_resources/lab_07a/lin_reg_model.png)

Z analizy residuów widać, że błąd dopasowania ma charakter systematyczny a nie przypadkowy, co potwierdza niska wartość statystyki Durbina-Watsona. 
Również histogram nie przypomina rozkładu normalnego, który byłby oczekiwany, gdyby elementem, którego nie może wyjaśnić model, był szum biały. Z wykresu Q-Q również można ocenić, że residua odbiegają od rozkładu normalnego.

### Poprawa modelu
Poprawa modelu odbywa się głównie przez analizę residuów. W tym przypadku można przypuszczać, że brakujący człon jest zbliżony do paraboli. 

W przypadku regresji liniowej człon kwadratowy możemy zrealizować przez dodanie kolejnej zmiennej, która jest kwadratem zmiennej wejściowej. W formule można to zapisać bezpośrednio przy pomocy funkcji `I()` (bez tworzenia dodatkowej kolumny w ramce danych):

```python
model = ols('Deflection ~ Load + I(Load**2)', data=data)
res = model.fit()
```

Przeanalizuj wyniki i sprawdź, jak rozszerzenie modelu wpłynęło na wartości statystyk, wartości parametrów modelu oraz na przedziały ufności poszczególnych parametrów. Szczególną uwagę zwróć na statystykę Durbina-Watsona, test Omnibus, `Adj. R-squared` oraz AIC/BIC. Powtórz analizę residuów.



## Dalsze działania
W poniższych zadaniach wykorzystaj dane z Lab 07 ([zbiór danych](https://www.kaggle.com/c/house-prices-advanced-regression-techniques/data), lub [alternatywny link](https://chmura.put.poznan.pl/s/yEjnsKCyvcUn7A9)) oraz stworzone wtedy kody służące do wczytywania i czyszczenia danych.

1. Postępując zgodnie z przedstawioną metodą, wyznacz model dla relacji między ceną sprzedaży nieruchomości (`SalePrice`) a `GrLivArea`. Przeanalizuj residua - czy ich rozrzut jest stały w całym zakresie (homoskedastyczność)? Sprawdź, czy modelowanie `np.log(SalePrice)` zamiast `SalePrice` poprawia własności residuów.
2. Postępując zgodnie z przedstawioną metodą, wyznacz model dla relacji między ceną sprzedaży nieruchomości (`SalePrice`) a `OverallQual`. `OverallQual` jest zmienną porządkową - porównaj model, w którym jest traktowana jako liczba, z modelem, w którym jest traktowana jako zmienna kategoryczna (`C(OverallQual)`).
3. Wyznacz model, który jest połączeniem modeli 1 i 2 oraz dodatkowo zawiera zmienną `TotalBsmtSF` (model powinien być sumą etykiet poszczególnych kolumn).
4. Dla każdego modelu porównaj wariancję residuów (`res.mse_resid`), `Adj. R-squared` oraz AIC/BIC. Czy model 3 dał istotną poprawę jakości dopasowania i zmniejszył wariancję residuów?
5. Na podstawie własnej analizy z Lab 07 wybierz 4 cechy, które twoim zdaniem będą najlepiej reprezentowały cenę, i stosując las drzew w wersji do regresji (`sklearn.ensemble.RandomForestRegressor`) porównaj dokładność regresji z wynikami modeli 1, 2, 3. Podziel dane na zbiór uczący i testowy, wszystkie modele (również OLS) dopasuj na zbiorze uczącym, a R2 wyznacz na zbiorze testowym (możesz wykorzystać `from sklearn.metrics import r2_score` lub zaimplementować odpowiednie wyrażenie zgodnie ze wzorem). Dlaczego R2 z `res.summary()` nie nadaje się do tego porównania?

---
Autorzy: *Piotr Kaczmarek*
