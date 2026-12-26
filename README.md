# Predviđanje cena nekretnina u Ostinu

Projekat iz mašinskog učenja: predviđanje cene kuća u Ostinu (Teksas, SAD) na osnovu
građevinskih karakteristika, geografske lokacije, opremljenosti i karakteristika okolne
obrazovne infrastrukture.

- **Tip problema:** regresija
- **Ciljna promenljiva:** `latestPrice` (cena nekretnine u dolarima)
- **Glavna metrika:** srednja apsolutna greška (MAE)

## Izvor podataka

[Austin, TX House Listings](https://www.kaggle.com/datasets/ericpierce/austinhousingprices) (Kaggle).
Podaci su prikupljeni sa sajta Zillow u januaru 2021. godine i obuhvataju 15.171 nekretninu
prodatu u periodu od januara 2018. do januara 2021. godine.

CSV fajl (`austinHousingData.csv`) nalazi se u folderu `data/`, pa ga nije potrebno
posebno preuzimati.

## Sadržaj repozitorijuma

```
austin-housing-ml/
├── data/
│   └── austinHousingData.csv     # skup podataka
├── austin_housing_ml.ipynb       # notebook sa celim projektom
└── README.md
```

Notebook je podeljen na poglavlja:

1. Definisanje problema
2. Podela podataka (vremenska podela, 80% trening / 20% test)
3. Eksplorativna analiza i priprema podataka
4. Izbor modela i glavne metrike (baseline, pojedinačni modeli, boosting, stacking)
5. Obučavanje, validacija i podešavanje hiperparametara
6. Redukcija dimenzionalnosti (selekcija atributa i PCA)
7. Završna evaluacija i statistička značajnost (paired bootstrap)
8. Interpretacija, analiza grešaka i diskusija

## Pokretanje

### Google Colab (preporučeno)

1. Otvoriti notebook u Colab-u:
   [austin_housing_ml.ipynb u Google Colab-u](https://colab.research.google.com/github/adriaanana/austin-housing-ml/blob/main/austin_housing_ml.ipynb)
2. Izabrati **Runtime → Run all**.

Prva ćelija notebook-a automatski klonira ovaj repozitorijum i učitava podatke iz foldera `data/`.
Sve potrebne biblioteke su već instalirane u Colab-u. Dovoljno je podrazumevano okruženje
(CPU); GPU nije potreban, jer scikit-learn ne koristi grafičku karticu.

### Lokalno

Potreban je Python 3.10 ili noviji i sledeće biblioteke:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jinja2 jupyter
```

Zatim klonirati repozitorijum i pokrenuti notebook:

```bash
git clone https://github.com/adriaanana/austin-housing-ml.git
cd austin-housing-ml
jupyter notebook austin_housing_ml.ipynb
```

Pri lokalnom pokretanju prva ćelija (kloniranje repozitorijuma i `!rm -rf`) namenjena je
Colab-u i može se preskočiti, jer se notebook već nalazi u folderu repozitorijuma.

## Podešavanja za ponavljanje eksperimenta

- **Podela podataka:** hronološka; najnovijih 20% prodaja (od 9. jula 2020.) čini test skup.
- **Validacija:** vremenska unakrsna validacija (`TimeSeriesSplit`, 5 podela) na trening skupu.
- **Slučajnost:** svi modeli i postupci koji koriste slučajnost imaju `random_state=42`
  (bootstrap koristi `np.random.default_rng(42)`).
- **Predobrada:** imputacija, logaritamska transformacija površina, skaliranje i One-Hot kodiranje
  smešteni su u `Pipeline`, tako da se uče samo na trening podacima.
- **Vreme izvršavanja:** izvršavanje celog notebook-a traje oko 30–60 minuta u Colab-u;
  najduže traju pretrage hiperparametara (poglavlje 5) i obučavanje Stacking ansambla.

**Napomena:** modeli zasnovani na stablima (Random Forest, HistGradientBoosting) mogu dati
male razlike u rezultatima na različitim računarima i verzijama biblioteka, i pored fiksiranog
`random_state`. Zaključci projekta ne zavise od ovih razlika.

## Glavni rezultati

| Model | Validaciona MAE | Test MAE |
|---|---:|---:|
| Referentni model (medijana) | 203.215 $ | – |
| HistGradientBoosting (optimizovan) | 85.248 $ | 115.304 $ |
| Stacking ansambl (Ridge + RF + HGB) | 85.731 $ | 112.092 $ |

Na test skupu Stacking ansambl ostvaruje statistički značajno nižu MAE
(razlika 3.212 $, 95% interval poverenja [2.080 $; 4.404 $]), ali je poboljšanje malo
u praktičnom smislu (manje od 1% medijane cene), uz oko 15 puta duže vreme obučavanja.
Najvažniji atributi za predviđanje cene su stambena površina, lokacija i prosečna ocena škola.
