Block 6: Data Analysis Framework
1. Original Prompt Block (English)
Prompt: "Develop a comprehensive data analysis plan for my research on [topic] using [type of data]. Include: 1) recommended statistical or analytical methods appropriate for addressing my research questions, 2) step-by-step analysis procedures, 3) software tools best suited for this analysis with specific features to utilize, 4) approaches for handling missing data and outliers, and 5) visualization techniques to effectively present the findings. My specific research questions are [list research questions]."

2. Analysis -> Review -> Brainstorm
Analysis: This prompt tackles the most intimidating part for many researchers: converting raw data into meaning. It requires bridging the gap between specific research questions and the correct mathematical or thematic tools.

Review: The original prompt is solid but slightly dangerous if the user doesn't know their data types (nominal, ordinal, interval). AI often suggests advanced tests (like Regression) without checking if the data meets the necessary assumptions (like Normality).

Brainstorming: To upgrade this, we need a "Data Analysis Matrix" that explicitly maps Research Questions to Variables and then to Statistical Tests. We also need to insist on a "Pre-processing" phase (cleaning data), which is where most mistakes happen.


Shutterstock
3. PRO / CONTRA
PRO:

Software Guidance: Helps choose the right tool (SPSS vs. R vs. NVivo) based on complexity.

Visualization: Asking for specific charts ensures the final report looks professional.

CONTRA:

Assumption Blindness: It doesn't explicitly ask to check assumptions (e.g., is the data normally distributed?). If these are violated, the results are invalid.

Qualitative Vague: For text data, "analysis" is vague. It needs to specify if it's Thematic Analysis, Content Analysis, or Grounded Theory.

4. Upgraded Prompt
Changes made: Introduced a "Mapping Matrix" for clarity, added a specific "Assumptions & Cleaning" section, and forced a distinction between Quantitative and Qualitative logic.

Updated Prompt: "Act as a Senior Data Analyst. Create a rigorous Data Analysis Plan for my study on [topic]. My data is [Quantitative/Qualitative/Mixed].

Step 1: Data Preparation & Cleaning

Define how to handle missing data (e.g., Imputation vs. Listwise deletion).

Define how to identify and treat outliers.

(If Quant): List specific Assumptions (e.g., Normality, Homogeneity) that must be checked before testing.

Step 2: The Analysis Matrix (Create a Table)

Column 1: Research Question (RQ)

Column 2: Variables Involved (IV & DV) & Data Type (Nominal/Ordinal/Scale)

Column 3: Specific Statistical Test / Analysis Method (e.g., ANOVA, Pearson Correlation, Inductive Coding)

Column 4: Software Command/Procedure (e.g., SPSS: Analyze > Compare Means...)

Step 3: Visualization & Reporting

Suggest the best chart/graph type for each RQ (e.g., Boxplot for group comparison).

Provide a template sentence for reporting the result in APA style."

5. Hungarian Summary & Best Usage
Mire a legjobb ez a prompt? (Best Usage): Ez a prompt az Eredmények (Results) fejezet megírásához és magához az elemzéshez elengedhetetlen. A hallgatók gyakran elkövetik a hibát, hogy összegyűjtik az adatokat, és utána kérdezik meg: "jó, és most milyen tesztet futtassak?". Ez a prompt előre megtervezi a matematikai/logikai útvonalat, így biztosan azt mérjük, amit a hipotézisben ígértünk.

Valós példa (Real Life Example): Egy szociológia hallgató, aki a "Jövedelmi különbségek hatását vizsgálja az egészségügyi kiadásokra" (Income vs Health Spending).

A probléma: Van egy Excel táblája 500 emberrel, de nem tudja, hogy korrelációt vagy regressziót számoljon, és mit kezdjen azokkal, akik nem válaszoltak a jövedelem kérdésre.

A megoldás: A prompt "Data Preparation" része megmondja neki, hogy a hiányzó adatokat átlaggal pótolja (imputation). A "Matrix" rész pedig megmutatja, hogy mivel a jövedelem és a költés is skála változó (számok), ezért Lineáris Regressziót kell használnia, amit egy Scatter Plot (pontdiagram) segítségével ábrázoljon.