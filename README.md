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

Primárním zdrojem dat je portál:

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

Finální model používá dva hlavní datasety.

### Dataset prodejů (sales)

| Sloupec        | Popis                                    |
| -------------- | ---------------------------------------- |
| city           | město                                    |
| layout         | dispozice bytu                           |
| area_m2        | velikost bytu                            |
| price_czk      | celková cena                             |
| price_per_m2   | cena za m²                               |
| Size Segment   | velikostní segment                       |
| CitySegmentKey | identifikátor město + velikostní segment |

---

### Dataset pronájmů (rent)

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

### Normalizace názvů měst

Různé textové varianty názvů měst byly sjednoceny.

Například:

```
České Budějovice
České Budějovice -
České Budějovice (neviditelné znaky)
```

vše bylo sjednoceno na jednu hodnotu.

---

### Výpočet odvozených metrik

Cena za m²

```
price_per_m2 = price_czk / area_m2
```

Nájem za m²

```
rent_per_m2 = monthly_rent / area_m2
```

Roční nájem za m²

```
annual_rent_per_m2 = rent_per_m2 * 12
```

---

### Segmentace podle velikosti bytu

Byty byly rozděleny do velikostních segmentů:

| Segment | Popis              |
| ------- | ------------------ |
| Small   | menší byty         |
| Medium  | středně velké byty |
| Large   | větší byty         |

---

### Filtr validity dat

Aby nedocházelo k zavádějícím průměrům u segmentů s malým počtem inzerátů, byl zaveden minimální práh:

```
sales ≥ 3
rent ≥ 3
```

Segmenty s menším množstvím dat jsou z analýzy vyřazeny.

---

# Model tržních segmentů

Data jsou agregována do segmentů definovaných kombinací:

```
město
dispozice
velikostní segment
```

Pro každý segment se počítá:

* průměrná cena za m²
* průměrný nájem za m²
* roční nájem za m²
* hrubý výnos

---

# Dashboard

Níže je zobrazen finální **Power BI dashboard**, který vizualizuje výsledky analýzy.

![Power BI Dashboard](dashboard.png)

Dashboard obsahuje:

### Ranking investičních segmentů

Tabulka porovnává jednotlivé segmenty podle:

* ceny za m²
* nájmu za m²
* hrubého výnosu
* investičního rankingu

---

### Scatter analýzu trhu

Graf porovnává:

```
X: průměrná cena za m²
Y: průměrný nájem za m²
```

Trendline ukazuje obecný vztah mezi cenou nemovitostí a nájmy.

Segmenty nad trendline mohou indikovat **relativně vyšší výnos vzhledem k ceně nemovitosti**.

---

# Hlavní zjištění

Na základě aktuálního datasetu lze pozorovat několik trendů.

### Nejvyšší výnos

Nejlépe hodnocený segment:

```
Ostrava – 4+kk – Large
Gross yield ≈ 6 %
```

To naznačuje, že **Ostrava aktuálně nabízí velmi zajímavý poměr ceny a nájemního výnosu**.

---

### Praha

Praha vykazuje:

* nejvyšší ceny za m²
* silnou nájemní poptávku

Výnosy se pohybují přibližně kolem:

```
3–4 %
```

což je typické pro velké stabilní trhy.

---

### Regionální města

Města jako:

* Ostrava
* Plzeň
* České Budějovice

se často objevují výše v rankingových tabulkách, což naznačuje **vyšší potenciální cashflow než v Praze**.

---

### Velké byty mohou překvapit

Obecný předpoklad bývá, že nejvyšší výnos mají malé byty.

Analýza ale ukazuje, že v některých městech mohou **větší byty (např. 4+kk)** dosahovat velmi konkurenceschopných výnosů.

---

# Omezení projektu

Projekt má několik omezení:

* data byla **sbírána ručně**
* jde o **inzerované ceny**, nikoliv transakční ceny
* model používá **gross yield bez nákladů**

Projekt je proto určen především pro **explorativní analýzu trhu**.

---

# Technologie

Projekt využívá:

* Power BI
* Power Query
* DAX
* Python (parser inzerátů)
* ruční sběr dat

---

# Autor

**Matouš Hájek**
