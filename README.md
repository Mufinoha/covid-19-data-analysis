# COVID-19 Data Analysis

Analytický projekt zaměřený na vývoj pandemie COVID-19
v letech 2020–2022 pomocí Pythonu, Pandas, Plotly a Dash.

## Cíl projektu

Cílem je analyzovat epidemiologická data,
porovnávat vývoj pandemie mezi zeměmi a vytvářet
interaktivní vizualizace.

## Zdroj dat

Projekt využívá upravený dataset vycházející z dat
organizace Our World in Data (OWID), poskytnutý
prostřednictvím školního repozitáře.

### Původ a použití datasetu

Pro potřeby školního zadání byly odstraněny
nepotřebné sloupce a doplněny geografické souřadnice.

Použitý soubor: `project_1_python.csv`

- Období: 1. 1. 2020 až 18. 6. 2022
- Počet záznamů: 180 477
- Počet sloupců: 24

**Původní zdroj dat:**
[Our World in Data – Coronavirus](https://ourworldindata.org/coronavirus)

## Obsah projektu

### COVID-19 Dashboard
Interaktivní přehled kumulativních případů,
úmrtí a poměru úmrtí k případům (CFR).

### Geographical Analysis
Interaktivní mapa s výběrem kontinentu
a sledované epidemiologické metriky.

### Vaccination Dashboard
Porovnání absolutního počtu podaných očkovacích
dávek a počtu dávek na obyvatele.

### Czechia vs. Slovakia
Časová řada porovnávající vývoj nových případů
COVID-19 v Česku a na Slovensku.

## Použité technologie

- Python
- Pandas
- NumPy
- Plotly
- Dash
- Dash Bootstrap Components
- Jupyter Notebook

## Struktura projektu

    covid-19-data-analysis/
    ├── covid_analysis.ipynb
    ├── project_1_python.csv
    ├── requirements.txt
    └── README.md

## Instalace

Po stažení repozitáře nainstalujte závislosti:

    python -m pip install -r requirements.txt

## Spuštění

1. Otevřete `covid_analysis.ipynb` ve VS Code
   nebo Jupyter Notebooku.
2. Ujistěte se, že CSV soubor je dostupný
   v pracovním adresáři notebooku.
3. Spusťte všechny buňky pomocí `Run All`.
4. Pro spuštění Dash aplikace změňte
   odpovídající proměnnou z `False` na `True`
   a spusťte její spouštěcí buňku.

| Dashboard | Port |
|---|---|
| COVID-19 Dashboard | 8050 |
| Geographical Analysis | 8060 |
| Vaccination Dashboard | 8070 |

Dashboardy běží lokálně v prohlížeči.

## Kvalita dat

Dataset obsahuje chybějící hodnoty zejména
v údajích o očkování, testování a hospitalizacích.

Kontrola duplicit pro kombinaci `location`
a `date` zjistila 0 duplicit.

Chybějící hodnoty nejsou automaticky
nahrazovány nulami.

## Autor

Martin Lébl

[Webové portfolio](https://mufinoha.github.io/data-analyst-portfolio/)