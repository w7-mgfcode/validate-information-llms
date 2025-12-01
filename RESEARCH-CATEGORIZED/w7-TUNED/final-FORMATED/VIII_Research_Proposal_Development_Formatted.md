# **Research Proposal Development**

_________________________________________________________________________________________________
> **🎯 Goal:** Create a robust, persuasive research roadmap that aligns the problem, question, and method, convincing stakeholders of the project's significance and feasibility.
_________________________________________________________________________________________________

#### **1. Original Prompt Block (English)**

> "Help me develop a structured research proposal on [topic]. Include: 1) a compelling problem statement with evidence of significance, 2) concise literature review highlighting key studies and gaps, 3) clear research questions and hypotheses, 4) detailed methodology section including research design, participants, instruments, and procedures, 5) data analysis approach, 6) expected outcomes and contributions to the field, 7) potential limitations and mitigation strategies, and 8) a realistic timeline for implementation. Format as a complete proposal with appropriate sections and subsections."

#### **2. Analysis & Strategy**

| Phase | Insight |
| :--- | :--- |
| **Analysis** | This is the "Master Prompt" synthesizing everything into a single document. It asks for the entire roadmap of the project. |
| **Review** | While comprehensive, asking for all 8 sections at once risks the "Mile Wide, Inch Deep" problem. Details often get lost due to token limits. |
| **Brainstorming** | Focus on **Alignment (The "Golden Thread")**: Methodology must match the Question, which must address the Problem. Add a **"Deliverables"** section and a concrete timeline. |

#### **3. PRO / CONTRA Analysis**

| **PRO (Advantages)** | **CONTRA (Risks)** |
| :--- | :--- |
| ✅ **Blueprint:** Provides a complete overview, ensuring no major section is forgotten. | ⚠️ **Superficiality:** Specific details (like statistical tests) often get lost in a massive single prompt. |
| ✅ **Flow:** Helps visualize the narrative flow of the research. | ⚠️ **Context Missing:** Doesn't ask who the proposal is for (Ethics Board vs. Funding Agency), which changes the tone. |

#### **4. Upgraded Prompt**

**Changes Made:** Added a "Target Audience" context, forced a "Logic Check" to ensure alignment, and requested a text-based Gantt Chart for the timeline.

> **Copy & Paste this Prompt:**
>
> "Act as a successful Academic Grant Writer. Draft a robust Research Proposal for [topic] intended for [Target Audience: e.g., PhD Committee / Funding Body].
>
> **Please structure the proposal with the following detailed sections:**
>
> **1. Title & Abstract:** (A catchy title and a 200-word summary).
>
> **2. Problem Statement & Significance:** (Why this, and why now? Use statistics to prove urgency).
>
> **3. The 'Golden Thread' (Alignment Check):** Explicitly map:
> *   **Gap:** [What is missing?] -> **RQ:** [The Question] -> **Method:** [How we answer it].
>
> **4. Detailed Methodology:**
> *   Design, Participants, Instruments, and Procedure.
>
> **5. Expected Impact:** (Theoretical contribution vs. Practical application).
>
> **6. Timeline (Gantt Chart format):** Create a month-by-month text table showing phases: Literature Review, Data Collection, Analysis, Writing.
>
> **7. Risk Management:** Identification of 3 key risks (e.g., access to data) and specific mitigation plans."

#### **5. Hungarian Summary & Best Usage**

| Kategória | Leírás |
| :--- | :--- |
| **Mire a legjobb?**<br>*(Best Usage)* | Ez a prompt a **kutatási terv** (Research Proposal) összeállítására való. Ez az a dokumentum, amit a témavezetőnek vagy a bizottságnak le kell adni a munka kezdete előtt. Célja a **meggyőzés**: a téma fontos, és a terv megvalósítható. |
| **Valós példa**<br>*(Real Life Example)* | Egy mérnök informatikus hallgató, aki *"Okos otthonok biztonsági réseit"* akarja kutatni. |
| **A probléma** | A tanár szerint a téma túl tág, és konkrét tervet kér jövő hétre. |
| **A megoldás** | A prompt **"Golden Thread"** része segít a fókuszálásban.<br>**Gap:** Régi protokollok nem kezelik az új IoT eszközöket.<br>**RQ:** Hogyan lehet blockchain alapú hitelesítést alkalmazni hűtőszekrényeken?<br>**Method:** Szimulációs kísérlet Pythonban.<br>A **"Timeline"** rész pedig generál egy ütemtervet a félévre. |

_________________________________________________________________________________________________
