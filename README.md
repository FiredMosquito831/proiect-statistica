Proiectul dumneavoastră se va concentra pe tema fundamentală a **resurselor de muncă (Labour Force)** și a structurii populației (vârstă, gen, educație), care reprezintă un domeniu de studiu inclus în tematica cursului de Statistică Macroeconomică.

Având în vedere cerința de a utiliza date de la **Eurostat** la nivelurile **NUTS 1** sau **NUTS 2** și de a aplica analiza **autocorelării spațiale** (Global/Local Moran’s I), am elaborat un subiect optimizat pe baza variabilelor solicitate de dumneavoastră (populație aptă de muncă, șomaj, tineri și vârstnici).

---

## Subiect de Proiect Propunere:

**Titlu:** **Analiza Disparităților Spațiale (Clusterelor) dintre Presiunea Demografică (Rata de Dependență a Vârstnicilor) și Starea Forței de Muncă (Șomajul Tinerilor) la nivelul NUTS 2 (Regiunile Europene).**

### 1. Obiectivul Proiectului (Relevance and Clarity of Topic – 20%)

Obiectivul principal al acestui proiect este de a investiga modul în care **structura de vârstă a populației** (în special îmbătrânirea) influențează sau este corelată spațial cu **performanța forței de muncă**, concentrându-se pe vulnerabilitatea tinerilor (șomaj și inactivitate).

**Întrebări de cercetare:**
1.  Există **clustere spațiale** de regiuni cu o presiune demografică ridicată (îmbătrânire rapidă) sau redusă (populație tânără)? (Autocorelare Univariată).
2.  Există o **corelație spațială bivariată** semnificativă între PIB/capita al unei regiuni (X) și **Rata Șomajului în Rândul Tinerilor** din regiunile învecinate (Y)? (Autocorelare Bivariată).
3.  Care sunt regiunile (NUTS 2) care prezintă anomalii spațiale (outliers) în ceea ce privește raportul dintre populația aptă de muncă și populația dependentă (HL/LH)?.

### 2. Variabile Cheie și Surse de Date (Eurostat)

Toate datele macroeconomice trebuie obținute din surse standardizate, cum ar fi **Eurostat**. Vă veți concentra pe date la nivelul NUTS 2 (regiuni).

| Variabilă (Abbreviation) | Definiție | Relevanță pentru Proiect |
| :--- | :--- | :--- |
| **Populația Apta de Muncă** (WAP, Working Age Population) | Populația cu vârsta cuprinsă între 15 și 64 de ani (pentru UE). | Baza de calcul pentru Rata de Activitate și Rata de Ocupare. |
| **Forța de Muncă** (LF) | Populația activă, cuprinzând persoanele angajate și șomerii (vârsta de 16 ani și peste). | Măsoară resursele umane totale. |
| **Șomajul Tinerilor** (YUR) | Rata șomajului pentru populația tânără (de obicei 15–24 de ani). | Măsoară vulnerabilitatea forței de muncă viitoare. |
| **Populația Vârstnici** (P 65+) | Populația cu vârsta de 65 de ani și peste. | Componentă esențială pentru calculul Ratei de Dependență. |

### 3. Metodologie (Calculations/Indicators – 30%)

Proiectul necesită crearea de **indicatori noi din datele primare**:

1.  **Rata de Dependență a Vârstnicilor (Old-age Dependency Ratio):** Măsoară presiunea exercitată de populația vârstnică asupra populației active economic.
    $$Rata\ Dependenței\ Vârstnicilor = \frac{Populația\ 65+}{Populația\ 15-64} \times 100$$
2.  **Rata de Activitate (Activity Rate):** Procentul din populația aptă de muncă care face parte din forța de muncă.
    $$Rata\ de\ Activitate = \frac{Forța\ de\ Muncă}{Populația\ Aptă\ de\ Muncă (15-64)} \times 100$$
3.  **Rata de Șomaj în Rândul Tinerilor (Youth Unemployment Rate):**
    $$YUR = \frac{Șomeri\ Tineri (15-24)}{Forța\ de\ Muncă\ Tineri (15-24)} \times 100$$
4.  **Disparități Regionale:** Calculați **Decalajul (Gap) Absolut sau Relativ** al Ratei de Dependență între cea mai îmbătrânită regiune și cea mai tânără regiune (sau media europeană).

### 4. Analiza Spațială (Rezultate și Vizualizare – 20%)

Proiectul trebuie să utilizeze software de analiză spațială, cum ar fi **GeoDa**.

1.  **Vizualizare Inițială (Hărți Choropleth):**
    *   Creați hărți Choropleth (ex: **Box Map** pentru a evidenția regiunile extreme) pentru **Rata de Dependență a Vârstnicilor** și **Rata Șomajului în Rândul Tinerilor** la nivel NUTS 2.
2.  **Matricea de Ponderi Spațiale (W):**
    *   Deoarece veți folosi date pentru NUTS 2 din Europa (incluzând posibil insule), se recomandă crearea unei **Matrice de Ponderi bazată pe Distanța Critică (Distance Contiguity Matrix)** în GeoDa.
3.  **Autocorelarea Univariată:**
    *   Calculați **Global Moran’s I** pentru **Rata de Dependență a Vârstnicilor**. Verificați semnificația statistică (pseudo p-value < 0.05).
    *   *Interpretare:* Un I Moran pozitiv ar indica o grupare a regiunilor cu îmbătrânire rapidă (cluster **HH** sau **LL**).
4.  **Autocorelarea Bivariată:**
    *   Calculați **Global Bivariate Moran’s I** între **Rata de Dependență a Vârstnicilor (X)** și **Rata Șomajului Tinerilor (Y)** din regiunile vecine (spatial lag).
    *   Reprezentați rezultatele cu **Local Bivariate Moran’s I (LISA)**, pentru a identifica regiunile specifice unde presiunea demografică (X) este corelată cu șomajul tinerilor (Y) în regiunile vecine.

**Model de Interpretare (Exemplu):**
Dacă Bivariate Moran’s I dezvăluie un cluster de tip **L-H (Low-High)**, ar însemna că o regiune cu o **rată mică de dependență a vârstnicilor (L)** (o populație activă mare) este înconjurată de regiuni vecine cu o **rată mare a șomajului în rândul tinerilor (H)**. Acest lucru ar putea sugera fie o migrație a forței de muncă, fie o cerere scăzută de forță de muncă în regiunile înconjurătoare.

Acest subiect vă permite să integrați indicatori demografici și ai pieței muncii, să calculați indicatori complecși și să aplicați instrumentele noi studiate (hărți și autocorelarea spațială).




---
---
---
--
---
---
---
---
--
-
-
-
-
-
-
-
-
Subiectul propus, concentrat pe **Analiza Disparităților Spațiale dintre Presiunea Demografică (Rata de Dependență a Vârstnicilor) și Starea Forței de Muncă (Șomajul Tinerilor) la nivelul NUTS 2**, este un subiect **excelent** care respectă și maximizează potențialul de punctaj conform cerințelor proiectului de Statistică Macroeconomică.

Iată de ce acest subiect îndeplinește toate cerințele cursului și ale evaluării:

### 1. Relevanța și Claritatea Topiculu (20% din Notă)

Subiectul se aliniază perfect cu tematica cursului, combinând concepte fundamentale:
*   Abordează explicit **Populația, resursele de muncă și șomajul**.
*   Face referire la **Schimbarea demografică și forța de muncă**, fiind o temă sugerată direct în cerințele proiectului.
*   Prin focalizarea pe **Rata de Dependență a Vârstnicilor** și **Șomajul Tinerilor**, subiectul oferă o perspectivă clară asupra unei probleme macroeconomice majore: influența îmbătrânirii populației asupra forței de muncă viitoare.

### 2. Corectitudinea Calculelor/Indicatorilor (30% din Notă)

Acest subiect necesită calculul și utilizarea indicatorilor macroeconomici și demografici complecși, esențiali pentru obținerea punctajului maxim la această categorie:
*   **Construirea de Indicatori Noi:** Este necesară crearea de variabile noi din date primare (un aspect nou și important al cursului), precum:
    *   **Rata de Dependență a Vârstnicilor** (Calculată ca Populația 65+ / Populația 15-64).
    *   **Rata de Activitate** (Forța de Muncă / Populația Aptă de Muncă).
    *   **Rata Șomajului în Rândul Tinerilor** (YUR).
*   **Utilizarea Nivelului NUTS 2:** Nivelul NUTS 2 (regiuni) este adecvat pentru analiza regională a politicilor și permite o bună comparabilitate a datelor între statele europene, deoarece unitățile teritoriale sunt armonizate.

### 3. Calitatea Vizualizării Datelor (Hărți) (20% din Notă)

Proiectul pune un accent deosebit pe reprezentarea grafică utilizând hărți. Subiectul permite generarea de vizualizări avansate cu ajutorul software-ului GeoDa:
*   **Hărți Choropleth:** Pentru vizualizarea distribuției Ratei de Dependență și a Rata Șomajului Tinerilor. Se pot folosi metode avansate precum **Box Map** pentru identificarea anomaliilor spațiale (outliers).
*   **Hărți Cluster LISA:** Vizualizarea rezultatelor **Local Moran’s I** (HH, LL, HL, LH) este o cerință cheie, care arată unde se aglomerează regiunile cu presiune demografică/șomaj ridicat.

### 4. Interpretarea Rezultatelor (20% din Notă)

Analiza relației spațiale între îmbătrânire (X) și șomajul tinerilor (Y) este complexă și oferă material bogat pentru interpretare:
*   **Autocorelarea Spațială Univariată:** Determinarea dacă regiunile cu Rata de Dependență mare formează **clustere pozitive (HH)**, indicând **propagarea fenomenelor spațiale**.
*   **Autocorelarea Spațială Bivariată:** Măsurarea corelației dintre indicatorii dintr-o regiune (X) și indicatorii vecinilor săi (Y). Analiza clusterelor de tip **Low-High (LH)** sau **High-Low (HL)** poate indica relații de **competiție** sau disimilaritate spațială între regiuni.

### 5. Sursa Datelor

Subiectul specifică utilizarea datelor de la **Eurostat**, care este sursa principală recomandată pentru comparabilitatea internațională a datelor macroeconomice.

**Concluzie:**

Acest subiect este unul dintre cele mai potrivite, deoarece permite integrarea a trei elemente centrale din evaluare: **calculul indicatorilor macro/demografici (30%)**, **vizualizarea pe hărți (20%)** și **analiza autocorelării spațiale (20%)**.




















---
---
---
-
-
--
--
---



Grozav! Având în vedere subiectul deja stabilit – **Analiza Disparităților Spațiale (Clusterelor) dintre Presiunea Demografică (Rata de Dependență a Vârstnicilor) și Starea Forței de Muncă (Șomajul Tinerilor) la nivelul NUTS 2** – și cerințele detaliate din sursele cursului, voi elabora un plan complet, pas cu pas, pentru realizarea și aplicarea proiectului.

Acest plan este structurat conform etapelor de evaluare și livrabilelor cerute, asigurând obținerea punctajului maxim (20% din nota finală).

---

## Plan Complet de Proiect Pas cu Pas

Proiectul se va realiza în **echipe de 3 studenți** și va fi prezentat în **săptămânile 11 și 12** la seminar și curs.

### FAZA 1: Planificare și Definirea Structurii (Săptămânile 1-4)

#### Pasul 1.1: Formarea Echipei și Alegerea Nivelului Spațial
*   **Formați echipa** de 3 studenți.
*   **Confirmați nivelul NUTS:** Se va utiliza nivelul **NUTS 2** (Regiuni) la nivel european, deoarece datele vor fi luate de pe **Eurostat**.

#### Pasul 1.2: Definirea Titlului și Obiectivului (Livrabil Parțial 1. Titlu și Obiectiv – 0,5 puncte)
*   **Titlu:** Analiza Disparităților Spațiale (Clusterelor) dintre Presiunea Demografică (Rata de Dependență a Vârstnicilor) și Starea Forței de Muncă (Șomajul Tinerilor) la nivelul NUTS 2.
*   **Obiectivul/Întrebarea de cercetare (Research Question):** A se determina dacă există o autocorelare spațială semnificativă (clustere HH/LL) a îmbătrânirii populației (Variabila X) și cum se corelează aceasta cu Rata Șomajului Tinerilor (Variabila Y) în regiunile vecine (NUTS 2).

### FAZA 2: Culegerea și Pregătirea Datelor (Săptămânile 4-6)

#### Pasul 2.1: Identificarea și Culegerea Datelor (Livrabil Parțial 2. Sursa Datelor – 1 punct)
*   **Sursă:** Se vor folosi date de la **Eurostat**, care oferă statistici armonizate la nivel european, esențiale pentru comparabilitate.
*   **Date necesare (pentru un an recent, ex. 2023):**
    1.  **PIB/capita în PPS** (Standarde de Putere de Cumpărare). (Recomandat ca variabilă secundară pentru corelația bivariată).
    2.  **Populația pe grupe de vârstă** (0-14, 15-64, 65+) la nivel NUTS 2.
    3.  **Populația activă** (Forța de Muncă, LF) și **șomerii tineri** (15-24 de ani).
*   **Format:** Datele se descarcă în format Excel sau CSV.

#### Pasul 2.2: Structurarea Bazei de Date (Livrabil: Dataset în Excel)
*   **Creați fișierul Excel final:** Acesta trebuie să conțină o foaie cu datele procesate și o foaie separată cu link-urile și sursele datelor (Metadata).
*   **Tabelul de date (obligatoriu în prezentare):** Includeți un tabel cu trei coloane: Nume variabilă (și cod), Definiție (inclusiv cum a fost obținută), Link sursă.

### FAZA 3: Metodologia și Calculul Indicatorilor (Săptămânile 6-8)

#### Pasul 3.1: Calculul Indicatorilor (Livrabil Parțial 3. Metodologie – 1 punct)
*   Se vor calcula indicatori macroeconomici noi (din variabile primare):
    1.  **Rata de Dependență a Vârstnicilor (Variabila X):**
        $$Rata\ Dependenței\ Vârstnicilor = \frac{Populația\ 65+}{Populația\ Aptă\ de\ Muncă (15-64)} \times 100$$
        *Aceasta măsoară sarcina asupra populației active (Working-Age Population).*
    2.  **Rata Șomajului în Rândul Tinerilor (Variabila Y):**
        $$YUR = \frac{Șomeri\ Tineri (15-24)}{Forța\ de\ Muncă\ Tineri (15-24)} \times 100$$
        *Aceasta este o rată specifică de șomaj.*
    3.  **Rata de Activitate Regională:**
        $$Rata\ de\ Activitate = \frac{Forța\ de\ Muncă}{Populația\ Aptă\ de\ Muncă (15-64)} \times 100$$
    4.  **Disparitățile Spațiale:** Calculați **Decalajul Absolut (Absolute Gap)** sau **Decalajul Relativ (Relative Gap)** între regiunile NUTS 2 (ex: Regiunea cu PIB/capita Max vs. Min).

### FAZA 4: Aplicarea Analizei Spațiale (Săptămânile 8-10)

#### Pasul 4.1: Pregătirea GeoDa și Matricea de Ponderi (W)
*   **Încărcarea Datelor:** Încărcați fișierul `.shp` al hărții NUTS 2 în GeoDa și realizați operațiunea de **Merge** cu datele calculate în Excel (CSV). Asigurați-vă că variabila cheie (NUTS Code) se potrivește perfect.
*   **Crearea Matricei W:** Deoarece analiza se face la nivel NUTS 2 în Europa (inclusiv insule), se recomandă crearea unei **Matrice de Distanță Critică (`.gwt`)**. Aceasta se realizează din meniul GeoDa (`W icon -> Create`).
    *Livrabil: Fișierele GeoDa (`.shp`, `.dbf`, `.shx` și `.gwt` sau `.gal` matrix file).*

#### Pasul 4.2: Vizualizarea Datelor (Livrabil Parțial 4. Rezultate/Hărți – 3 puncte)
*   **Hărți Choropleth (Vizualizare Disparități):** Creați hărți Choropleth pentru **Rata de Dependență a Vârstnicilor** și **Rata Șomajului Tinerilor**. Se pot folosi **Box Map** (pentru a identifica *spatial outliers*) sau **Quantile Map** (pentru clasificare echilibrată).
*   **Hărți Crude Rate Map:** Opțional, se pot folosi hărți de tip **Raw Rate Map** sau **Excess Risk Map** pentru a vizualiza intensitatea indicatorilor demografici.

#### Pasul 4.3: Testarea Autocorelării Spațiale (GLOBAL Moran’s I)
*   **Autocorelare Univariată:**
    *   Calculați **Global Moran’s I** pentru **Rata de Dependență a Vârstnicilor (X)**.
    *   **Testați Semnificația:** Rulați **999 de randomizări** pentru a verifica dacă pseudo p-value este < 0.05.
    *   *Obiectiv:* De a confirma dacă îmbătrânirea populației formează **clustere spațiale pozitive (HH)**.
*   **Autocorelare Bivariată:**
    *   Calculați **Global Bivariate Moran’s I** între **Rata de Dependență a Vârstnicilor (X)** și **Rata Șomajului Tinerilor (Y)**.
    *   *Obiectiv:* De a vedea dacă regiunile cu îmbătrânire rapidă sunt corelate cu șomajul tinerilor în regiunile vecine (ex: corelație negativă).

#### Pasul 4.4: Identificarea Clusterelor Specifice (LOCAL Moran’s I)
*   Calculați **Local Univariate Moran’s I** și **Local Bivariate Moran’s I**.
*   Vizualizați **Hărțile Cluster LISA** (Local Indicators of Spatial Association) pentru a identifica specific:
    *   **Clustere pozitive (HH/LL):** Regiuni cu X ridicat înconjurate de vecini cu X ridicat.
    *   **Anomalii/Outliers (HL/LH):** Regiuni cu X ridicat înconjurate de vecini cu X scăzut (sau invers).

### FAZA 5: Interpretare și Concluzii (Săptămânile 10-12)

#### Pasul 5.1: Interpretarea Rezultatelor (Livrabil Parțial 5. Interpretare – 2 puncte)
*   Explicați semnificația coeficienților Moran’s I obținuți (ex: un $I_{Moran} = 0.45$ pozitiv semnifică o autocorelare spațială pozitivă moderată).
*   **Interpretați cluster-ele LISA (HH, LL, HL, LH):** Explicați ce înseamnă fiecare tip de cluster în contextul economic și demografic. De exemplu, un cluster **L-H** ar putea indica regiuni sărace în resurse de muncă (L) înconjurate de regiuni unde tinerii nu găsesc de lucru (H).

#### Pasul 5.2: Concluzii și Limitări (Livrabil Parțial 6. Concluzii și Limitări – 1,5 puncte)
*   **Concluzii:** Rezumați principalele descoperiri privind disparitățile spațiale și corelațiile dintre îmbătrânire și șomajul tinerilor.
*   **Limitări:** Menționați posibilele limitări (ex: alegerea Matricei W, posibilele valori lipsă, sau limitările datelor Eurostat/NUTS 2).

### FAZA 6: Pregătirea Prezentării (Săptămânile 10-12)

*   **Prezentarea:** Creați o prezentare (maximum **10-12 slide-uri**) sau un poster digital A1.
*   **Structura Prezentării:** Trebuie să respecte cele 6 secțiuni obligatorii (Titlu, Date, Metodologie, Rezultate, Interpretare, Concluzii). Asigurați-vă că hărțile și graficele (Rezultate) sunt de înaltă calitate.
