# Správce domácího rozpočtu

**Semestrální projekt:** Informace a systémy

**Autor:** Johanka Dařbujanová

**Jazyk:** C# (.NET), konzolová aplikace
---

## 1. Popis problému a zadání

### Co program řeší
Mnoho lidí nemá přehled, kolik a za co během měsíce utratí. Program slouží jako jednoduchý **správce domácího rozpočtu**: uživatel zapisuje příjmy a výdaje po měsících a kategoriích, program počítá součty a zůstatek, hlídá nastavené limity a na konci zobrazí roční statistiky.

### Cíl
- mít přehled o příjmech a výdajích v jednotlivých měsících,
- včas zjistit, ve které kategorii člověk překračuje plánovaný rozpočet,
- vidět, kde se utrácí nejvíc a který měsíc byl nejdražší.

### Hlavní funkce
1. přidání příjmu do vybraného měsíce,
2. přidání výdaje do vybraného měsíce a kategorie,
3. nastavení měsíčního limitu pro kategorii (s barevným varováním při překročení),
4. přehled vybraného měsíce (výdaje po kategoriích, příjmy, zůstatek),
5. roční statistiky (součty, průměr, nejdražší měsíc, seřazení kategorií s grafem, top 3),
6. automatické ukládání dat do souboru a jejich načtení při dalším spuštění.

### Omezení
- Program pracuje s jedním rokem (12 měsíců) a pěti pevnými kategoriemi: Bydlení, Jídlo, Doprava, Volný čas, Ostatní.
- Částka příjmu a výdaje musí být 1–10 000 000 Kč, limit 0–10 000 000 Kč (0 = bez limitu).
- Výdaje se nedají mazat ani upravovat, jen přidávat.
- Data se ukládají do souboru `rozpocet.txt` ve složce, ze které se program spouští.

---

## 2. Rozbor řešení (algoritmizace)

### 2.1 Hlavní myšlenka
Program je postavený na **cyklu `while`**, který opakovaně zobrazuje menu, dokud uživatel nezvolí `0`. Tím je splněn požadavek opakovaného spuštění bez ukončení programu. Volbu uživatele zpracuje **`switch`**, který zavolá příslušnou metodu. Neplatná volba skončí v `default` větvi a vypíše chybovou hlášku.

Každá funkce programu je ve **vlastní metodě**. Kód je tak přehledný a stejné části (například bezpečné načtení čísla) se používají na více místech.

Všechny vstupy od uživatele se načítají přes **`TryParse` s kontrolou rozsahu**, takže program při chybném vstupu nikdy nespadne. Po každé změně dat se vše **uloží do souboru**.

### 2.2 Datové struktury

| Proměnná | Typ | Velikost | Co obsahuje |
|---|---|---|---|
| `kategorie` | `string[]` | 5 | názvy kategorií výdajů |
| `mesice` | `string[]` | 12 | názvy měsíců |
| `prijmy` | `double[]` | 12 | příjem v každém měsíci |
| `vydaje` | `double[,]` | 12 × 5 | **dvourozměrné pole**: řádky = měsíce, sloupce = kategorie |
| `limity` | `double[]` | 5 | měsíční limit každé kategorie (0 = bez limitu) |

**Jak číst dvourozměrné pole `vydaje`:** `vydaje[mesic, kategorie]`. Např. `vydaje[0, 1]` jsou výdaje v **lednu** (index 0) za **jídlo** (index 1). Indexy v poli začínají od 0, uživatel ale vybírá od 1, proto program od jeho volby odečítá 1.

Pole se stejným indexem k sobě patří: `kategorie[1]` = "Jídlo", `limity[1]` = limit jídla, `vydaje[m, 1]` = výdaje za jídlo v měsíci `m`.

### 2.3 Vývojový diagram hlavního programu

```mermaid
flowchart TD
    A([Start]) --> B[Načtení dat ze souboru]
    B --> C[Zobrazení menu]
    C --> D{Volba uživatele}
    D -->|1| E[Přidat příjem]
    D -->|2| F[Přidat výdaj + kontrola limitu]
    D -->|3| G[Nastavit limit]
    D -->|4| H[Přehled měsíce]
    D -->|5| I[Roční statistiky]
    D -->|jiná| J[Chybová hláška]
    D -->|0| K[Uložení dat]
    E & F & G --> L[Uložení dat]
    L --> C
    H --> C
    I --> C
    J --> C
    K --> M([Konec])
```

### 2.4 Přehled metod

| Metoda | Co dělá | Vrací |
|---|---|---|
| `PridejPrijem()` | nechá vybrat měsíc, načte částku a přičte ji k příjmu měsíce | – |
| `PridejVydaj()` | nechá vybrat měsíc a kategorii, načte částku, přičte ji a zkontroluje limit | – |
| `NastavLimit()` | nechá vybrat kategorii a nastaví jí měsíční limit | – |
| `VypisPrehledMesice()` | vypíše výdaje měsíce po kategoriích, součet, příjmy a zůstatek | – |
| `VypisStatistiky()` | vypočítá a vypíše roční statistiky | – |
| `UlozData()` | uloží všechna data do souboru | – |
| `NactiData()` | při spuštění načte data ze souboru | – |
| `VyberMesic()` | vypíše měsíce a nechá uživatele vybrat | index 0–11 |
| `VyberKategorii()` | vypíše kategorie a nechá uživatele vybrat | index 0–4 |
| `NactiCeleCislo(zprava, min, max)` | bezpečně načte celé číslo v rozsahu | `int` |
| `NactiCastku(zprava, min, max)` | bezpečně načte desetinné číslo (čárka i tečka) | `double` |
| `VypisChybu` / `VypisUspech` / `VypisVarovani` | vypíše text červeně / zeleně / žlutě | – |

### 2.5 Klíčové části kódu

#### a) Bezpečné načtení vstupu
Metoda se ptá v nekonečném cyklu tak dlouho, dokud uživatel nezadá platné číslo ve správném rozsahu. `TryParse` vrátí `false`, když text nejde převést na číslo, takže nedojde k pádu programu (na rozdíl od `int.Parse`).

```csharp
while (true)
{
    Console.Write(zprava);
    string? vstup = Console.ReadLine();

    if (int.TryParse(vstup, out int cislo) && cislo >= min && cislo <= max)
    {
        return cislo;               // platný vstup → metoda končí a vrací číslo
    }
    VypisChybu($"Zadej celé číslo od {min} do {max}.");   // jinak se ptá znovu
}
```

U částek se nejdřív nahradí čárka tečkou a číslo se převádí pomocí `CultureInfo.InvariantCulture`. Uživatel tak může psát `120,50` i `120.50` a program funguje stejně na každém počítači bez ohledu na jeho jazykové nastavení.

#### b) Kontrola limitu
Po přidání výdaje se porovná součet výdajů kategorie v daném měsíci s limitem. Podmínka `limity[kat] > 0` zajistí, že se nekontrolují kategorie bez limitu.

```csharp
if (limity[kat] > 0 && vydaje[mesic, kat] > limity[kat])
{
    VypisVarovani($"Pozor! V kategorii {kategorie[kat]} jsi překročila limit {limity[kat]:N2} Kč.");
}
```

#### c) Přehled měsíce
Cyklus projde všechny kategorie vybraného měsíce, každou vypíše a její částku přičte do proměnné `celkemVydaje`. Barva řádku závisí na limitu: **červená** = limit překročen, **žlutá** = nad 80 % limitu. Nakonec se spočítá `zustatek = prijmy[mesic] - celkemVydaje` a vypíše se zeleně (kladný) nebo červeně (záporný).

#### d) Roční statistiky
Statistiky se počítají v pěti krocích:

1. **Součty:** dvojitý cyklus projde celé pole `vydaje`. Pro každý měsíc sčítá řádek (`vydajeMesice[m]`), pro každou kategorii sloupec (`vydajeKategorie[k]`) a zároveň celkový součet.
2. **Průměr:** celkové výdaje ÷ počet měsíců, ve kterých nějaký výdaj byl. Prázdné měsíce se nepočítají, aby průměr nezkreslovaly.
3. **Maximum a všechny jeho pozice:** nejdřív se najde nejvyšší měsíční výdaj, pak se pole projde znovu a vypíšou se **všechny** měsíce s touto hodnotou (pokud jich je víc se stejnou částkou).
4. **Bubble sort:** kategorie se seřadí sestupně podle útraty. Porovnávají se sousední prvky; pokud je vlevo menší než vpravo, prohodí se. Spolu s částkou se prohodí i název, aby k sobě pořád patřily. Řadí se **kopie** polí, takže původní data zůstanou v pořadí.
5. **Stupně vítězů a graf:** po seřazení jsou první tři kategorie top 3. U každé kategorie se vykreslí sloupec ze znaků `█`, jehož délka je úměrná útratě (největší kategorie má 20 znaků).

```csharp
for (int i = 0; i < n - 1; i++)
{
    for (int j = 0; j < n - 1 - i; j++)
    {
        if (serazeneCastky[j] < serazeneCastky[j + 1])
        {
            // prohození částek
            double pomocnaCastka = serazeneCastky[j];
            serazeneCastky[j] = serazeneCastky[j + 1];
            serazeneCastky[j + 1] = pomocnaCastka;
            // stejné prohození i u názvů kategorií
        }
    }
}
```

**Příklad bubble sortu:** útraty `[3000, 15000, 2000]` → po 1. průchodu `[15000, 3000, 2000]` → pole je seřazené sestupně.

#### e) Ukládání a načítání dat
Data se ukládají do textového souboru `rozpocet.txt` (13 řádků, hodnoty oddělené středníkem):

- **1. řádek:** limity pěti kategorií,
- **2.–13. řádek:** jeden měsíc: `příjem;bydlení;jídlo;doprava;volný čas;ostatní`.

Ukázka:
```
0;5000;0;0;0
35000;15000;6000;2000;0;0
35000;15000;0;0;4000;0
0;0;0;0;0;0
...
```

Zápis zajišťuje `File.WriteAllLines`, čtení `File.ReadAllLines` a rozdělení řádku `Split(';')`. Data se ukládají **po každé změně** i při ukončení, takže se neztratí ani při zavření okna. Celá práce se souborem je v bloku `try/catch`: když soubor nejde přečíst nebo zapsat, program vypíše hlášku a pokračuje. Pokud soubor neexistuje (první spuštění) nebo je neúplný, program začne s prázdným rozpočtem.

### 2.6 Ošetření chybných situací

| Situace | Jak ji program řeší |
|---|---|
| neplatná volba v menu (`9`, `ahoj`) | červená hláška, menu se zobrazí znovu |
| text místo čísla | `TryParse` selže → hláška a nový dotaz |
| číslo mimo rozsah (měsíc `15`, kategorie `0`) | kontrola rozsahu → hláška s povoleným rozsahem |
| záporná nebo nulová částka | odmítnuta (minimum je 1 Kč) |
| desetinná čárka i tečka | obojí přijato |
| statistiky bez zadaných výdajů | žlutá hláška, nedojde k dělení nulou |
| soubor s daty neexistuje | program začne s prázdným rozpočtem |
| soubor je poškozený / nedostupný | `try/catch` → hláška, program nespadne |

### 2.7 Proč je program navržený takhle

- **Dvourozměrné pole** přesně odpovídá tabulce „měsíce × kategorie“. Součet řádku dává výdaje měsíce, součet sloupce výdaje kategorie.
- **Metody** rozdělují program na malé samostatné části a stejný kód (např. načtení čísla) se nepíše opakovaně.
- **TryParse místo Parse**, protože `Parse` by při chybném vstupu program shodil.
- **InvariantCulture** zajišťuje, že se čísla do souboru ukládají vždy s tečkou a načtou se správně na jakémkoli počítači.
- **Řazení kopie polí**, aby se v hlavních datech nerozházelo pořadí kategorií, na kterém závisí ostatní pole.

---

## 3. Uživatelská příručka

### Spuštění
V terminálu ve složce projektu:
```
dotnet run
```
Při spuštění se automaticky načtou data z minula (pokud existují).

### Ovládání

| Volba | Akce |
|---|---|
| 1 | Přidat příjem: vyber měsíc (1–12) a zadej částku |
| 2 | Přidat výdaj: vyber měsíc, kategorii (1–5) a zadej částku |
| 3 | Nastavit limit: vyber kategorii a zadej měsíční limit (0 = bez limitu) |
| 4 | Přehled měsíce: vyber měsíc, zobrazí se výdaje po kategoriích, příjmy a zůstatek |
| 5 | Roční statistiky: součty, průměr, nejdražší měsíc, graf kategorií a top 3 |
| 0 | Konec: data se uloží |

Částky lze psát s desetinnou čárkou i tečkou (`120,50` i `120.50`).

**Význam barev:**
- 🟢 zelená: úspěšná akce, kladný zůstatek
- 🟡 žlutá: varování (překročený limit, kategorie nad 80 % limitu)
- 🔴 červená: chybný vstup, záporný zůstatek, překročený limit v přehledu

### Ukázky běhu

**Hlavní menu**

<img width="427" height="130" alt="Screenshot 2026-12-23 at 16 45 02" src="https://github.com/user-attachments/assets/2ff4100f-845d-46e4-8df4-a5012def7c0e" />

**Přidání výdaje s překročením limitu**

<img width="1352" height="849" alt="Screenshot 2026-12-23 at 16 38 30" src="https://github.com/user-attachments/assets/5228faac-4f39-4dde-963f-733d37423281" />

**Přehled měsíce**

<img width="598" height="311" alt="Screenshot 2026-12-23 at 16 39 11" src="https://github.com/user-attachments/assets/714bd78d-6c47-404f-804e-594b56ca85b4" />

**Roční statistiky**

<img width="566" height="288" alt="Screenshot 2026-12-23 at 16 39 49" src="https://github.com/user-attachments/assets/41a9336c-5ceb-484b-85d4-f37aa9ff35ab" />


**Ošetření chybného vstupu**

<img width="1161" height="412" alt="Screenshot 2026-12-23 at 16 40 58" src="https://github.com/user-attachments/assets/eb0ce68d-9a50-461b-a957-64f23f627801" />

---

## 4. Testování

| Test | Vstup | Očekávaný výsledek | Výsledek |
|---|---|---|---|
| Přidání příjmu | leden, 35000 | příjem uložen, zelená hláška | ✅ |
| Přidání výdaje | leden, Bydlení, 15000 | výdaj uložen | ✅ |
| Překročení limitu | limit Jídla 5000, výdaj 6000 | žluté varování | ✅ |
| Přehled měsíce | leden | správný součet a zůstatek | ✅ |
| Záporný zůstatek | výdaje vyšší než příjem | zůstatek červeně | ✅ |
| Statistiky | data ve 2 měsících | správný průměr, max, řazení, top 3 | ✅ |
| Shodné maximum | dva měsíce se stejnými výdaji | vypíšou se oba | ✅ |
| Text místo čísla | `ahoj` | hláška, nový dotaz | ✅ |
| Mimo rozsah | měsíc `15` | hláška s rozsahem 1–12 | ✅ |
| Záporná částka | `-50` | odmítnuto | ✅ |
| Desetinná čárka | `120,50` | přijato jako 120,50 | ✅ |
| Statistiky bez dat | volba 5 na prázdných datech | žlutá hláška | ✅ |
| Uložení a načtení | zadat data, ukončit, spustit znovu | data se načtou | ✅ |

---

## 5. Možná rozšíření
- úprava a mazání zadaných výdajů,
- vlastní kategorie zadané uživatelem,
- více let a srovnání meziročně,
- export přehledu do CSV pro Excel.