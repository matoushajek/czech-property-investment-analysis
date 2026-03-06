# Analýza investičních příležitostí na českém realitním trhu (Power BI)

## Přehled projektu

Tento projekt analyzuje **trh rezidenčních nemovitostí v České republice** s cílem identifikovat **potenciálně zajímavé investiční segmenty napříč městy, dispozicemi bytů a velikostními kategoriemi**.

Projekt vznikl jako **navazující krok na dříve vytvořenou kalkulačku investičních bytů**, která sloužila k vyhodnocení profitability jednotlivé nemovitosti.
Zatímco kalkulačka odpovídala na otázku:

**„Je tento konkrétní byt dobrá investice?“**

tento projekt se snaží odpovědět na širší tržní otázku:

**„Které segmenty realitního trhu aktuálně nabízejí nejzajímavější investiční potenciál?“**

Analýza agreguje tržní inzerci a porovnává **prodejní ceny a nájmy za m²** mezi více městy v České republice. Na základě těchto dat je následně odhadován **hrubý výnos z pronájmu (Gross Yield)** a vytvářen **žebříček investičních segmentů**.

---

# Zdroj dat

Dataset se skládá z **ručně nasbíraných realitních inzerátů** z veřejných realitních portálů.

Primárním zdrojem dat je realitní portál:

**https://www.sreality.cz**

Data byla sbírána pro následující města:

* Praha
* Brno
* Ostrava
* Plzeň
* České Budějovice

Dataset obsahuje:

* **inzeráty prodeje bytů**
* **inzeráty pronájmů bytů**

Každý záznam obsahuje:

* město
* dispozici bytu (např. 1+kk, 2+kk, 3+1)
* velikost bytu v m²
* celkovou cenu nebo měsíční nájem
* vypočítanou cenu za m² nebo nájem za m²

Protože realitní portály neumožňují jednoduchý export dat, byly inzeráty **sbírány ručně** a následně **parsovány do strukturované podoby pomocí vlastního parseru**.

---

# Struktura datasetu

Finální model používá dva hlavní datasety:

### Dataset prodejů (sales)

Obsahuje inzeráty prodeje bytů:

| Sloupec        | Popis                                    |
| -------------- | ---------------------------------------- |
| city           | město                                    |
| layout         | dispozice bytu                           |
| area_m2        | velikost bytu                            |
| price_czk      | celková cena                             |
| price_per_m2   | cena za m²                               |
| Size Segment   | velikostní segment bytu                  |
| CitySegmentKey | identifikátor město + velikostní segment |

---

### Dataset pronájmů (rent)

Obsahuje inzeráty pronájmů bytů:

| Sloupec        | Popis                      |
| -------------- | -------------------------- |
| city           | město                      |
| layout         | dispozice                  |
| area_m2        | velikost bytu              |
| rent_czk_month | měsíční nájem              |
| rent_per_m2    | nájem za m²                |
| Size Segment   | velikostní segment         |
| CitySegmentKey | město + velikostní segment |

---

# Čištění dat

Protože data pochází z ručně sbíraných inzerátů, bylo nutné provést několik kroků čištění dat.

### 1. Normalizace názvů měst

Různé textové varianty názvů měst byly sjednoceny.

Například:

```
České Budějovice
České Budějovice -
České Budějovice (s neviditelným znakem)
```

vše bylo sjednoceno na jednu hodnotu.

---

### 2. Výpočet odvozených metrik

**Cena za m²**

```
price_per_m2 = price_czk / area_m2
```

**Nájem za m²**

```
rent_per_m2 = monthly_rent / area_m2
```

**Roční nájem za m²**

```
annual_rent_per_m2 = rent_per_m2 * 12
```

---

### 3. Segmentace podle velikosti bytu

Byty byly rozděleny do velikostních segmentů:

| Segment | Popis              |
| ------- | ------------------ |
| Small   | menší byty         |
| Medium  | středně velké byty |
| Large   | větší byty         |

Tato segmentace umožňuje porovnávat **podobné typy nemovitostí mezi sebou**.

---

### 4. Filtr validity dat

Aby nedocházelo k zavádějícím průměrům u segmentů s velmi malým počtem inzerátů, byl zaveden **minimální práh dat**.

Segment je považován za validní pouze pokud:

```
počet prodejních inzerátů ≥ 3
a zároveň
počet nájemních inzerátů ≥ 3
```

Segmenty s menším množstvím dat jsou z finální analýzy vyřazeny.

---

# Model tržních segmentů

Data jsou agregována do segmentů definovaných kombinací:

```
město
dispozice bytu
velikostní segment
```

Pro každý segment jsou počítány následující metriky:

* průměrná cena za m²
* průměrný nájem za m²
* roční nájem za m²
* hrubý výnos z pronájmu

---

# Výpočet Gross Yield

Hrubý výnos je odhadnut podle vztahu:

```
Gross Yield = (Annual Rent per m²) / (Price per m²)
```

Tento přístup umožňuje **standardizované porovnání investičních příležitostí napříč městy a typy bytů**.

---

# Ranking investičních segmentů

Segmenty jsou následně **seřazeny podle výnosu z pronájmu**.

Použitá metrika:

```
MS Yield Rank All
```

Nižší číslo znamená **atraktivnější investiční segment**.

---

# Dashboard

Power BI dashboard obsahuje dvě hlavní části:

### 1. Tabulka investičního ranking

Tabulka zobrazuje:

* město
* dispozici bytu
* velikostní segment
* průměrnou cenu za m²
* průměrný nájem za m²
* hrubý výnos
* investiční ranking

---

### 2. Scatter plot trhu

Scatter graf vizualizuje vztah mezi:

```
X: průměrná cena za m²
Y: průměrný nájem za m²
```

Každý bod představuje **konkrétní tržní segment**.

Trendline ukazuje obecný vztah mezi cenou a nájmem.

Segmenty nacházející se **nad trendline** mohou indikovat relativně silný nájemní výnos vzhledem k ceně nemovitosti.

---

# Hlavní zjištění

Na základě aktuálního datasetu a dashboardu lze pozorovat několik zajímavých trendů.

### 1. Ostrava vykazuje nejvyšší výnosy

Nejlépe hodnocený segment:

```
Ostrava – 4+kk – Large
Gross yield ≈ 6 %
```

To naznačuje, že **Ostrava aktuálně nabízí velmi zajímavý poměr ceny a nájemního výnosu**.

---

### 2. Praha má nejvyšší ceny, ale nižší výnosy

Pražské segmenty mají:

* nejvyšší ceny za m²
* velmi silnou poptávku po nájmech

Nicméně výnosy se pohybují přibližně kolem:

```
3–4 %
```

což odpovídá charakteru **velkých stabilních realitních trhů**.

---

### 3. Regionální města mohou nabízet vyšší cashflow

Města jako:

* Ostrava
* Plzeň
* České Budějovice

se často objevují v horní části rankingů, což naznačuje **potenciálně zajímavější investiční výnos než v Praze**.

---

### 4. Velké byty mohou někdy překvapivě outperformovat

Obecný předpoklad bývá, že **malé byty mají nejvyšší výnosy**.

Analýza ale ukazuje, že v některých městech mohou **větší byty (např. 4+kk)** dosahovat velmi konkurenceschopných výnosů.

---

# Omezení projektu

Projekt má několik omezení:

* data byla **sbírána ručně**
* jde o **inzerované ceny**, nikoliv skutečné transakční ceny
* model pracuje s **hrubým výnosem (gross yield)** bez započtení nákladů

Dashboard je tedy určen především pro **explorativní analýzu trhu**, nikoliv jako přesný investiční model.

---

# Možné budoucí rozšíření

Projekt lze dále rozvíjet například o:

* automatizované scrapování inzerátů
* větší dataset napříč více městy
* sledování vývoje trhu v čase
* výpočet čistého výnosu (net yield)
* propojení s investiční kalkulačkou

---

# Použité technologie

* Power BI
* Power Query
* DAX
* Python (parser inzerátů)
* ruční sběr dat

---

# Autor

**Matouš Hájek**

---

---

# Czech Real Estate Investment Market Analysis (Power BI)

## Project Overview

This project analyzes the **Czech residential real estate market** to identify **potentially attractive investment segments across cities, apartment layouts, and size categories**.

The project was created as a **follow-up to a previously developed apartment investment calculator**.
While the calculator answered the question:

**“Is this specific property a good investment?”**

this project focuses on a broader market perspective:

**“Which segments of the real estate market currently offer the most attractive investment potential?”**

The analysis aggregates property listings and compares **price per square meter and rent per square meter** across multiple cities in the Czech Republic. Based on this data, the model estimates **gross rental yield** and ranks investment segments.

---

# Data Sources

The dataset consists of **manually collected real estate listings** from public property listing platforms.

Primary data source:

**https://www.sreality.cz**

Listings were collected for the following cities:

* Prague
* Brno
* Ostrava
* Plzeň
* České Budějovice

The dataset contains:

* apartment sale listings
* apartment rental listings

Each record contains:

* city
* apartment layout
* apartment size
* total price or monthly rent
* calculated price per m² or rent per m²

Because most real estate portals do not provide structured data exports, listings were **collected manually and parsed into structured datasets using a custom parser**.

---

# Author

**Matouš Hájek**
