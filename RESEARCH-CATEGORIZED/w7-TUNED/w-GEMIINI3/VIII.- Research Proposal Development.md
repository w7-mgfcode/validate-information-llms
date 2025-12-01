Block 8: Research Proposal Development
1. Original Prompt Block (English)
Prompt: "Help me develop a structured research proposal on [topic]. Include: 1) a compelling problem statement with evidence of significance, 2) concise literature review highlighting key studies and gaps, 3) clear research questions and hypotheses, 4) detailed methodology section including research design, participants, instruments, and procedures, 5) data analysis approach, 6) expected outcomes and contributions to the field, 7) potential limitations and mitigation strategies, and 8) a realistic timeline for implementation. Format as a complete proposal with appropriate sections and subsections."

2. Analysis -> Review -> Brainstorm
Analysis: This is the "Master Prompt" that attempts to synthesize everything into a single document. It asks for the entire roadmap of the project.

Review: While comprehensive, asking for all of this in one go often leads to the "Mile Wide, Inch Deep" problem. The AI might write a great problem statement but a weak methodology because it runs out of "attention" or token space.

Brainstorming: A good proposal relies on Alignment (The "Golden Thread"). The Methodology must match the Question, which must address the Problem. To upgrade this, we should ask the AI to check this alignment explicitly. We also need to add a "Deliverables" section to make the timeline concrete.


Getty Images
3. PRO / CONTRA
PRO:

Blueprint: Provides a complete overview, ensuring no major section is forgotten.

Flow: Helps visualize how the different parts of the research connect (narrative flow).

CONTRA:

Superficiality: By asking for 8 complex sections at once, the specific details (like specific statistical tests or citation nuances) often get lost.

Context Missing: It doesn't ask who the proposal is for (University Ethics Board vs. Funding Agency vs. PhD Committee), which changes the tone completely.

4. Upgraded Prompt
Changes made: Added a "Target Audience" context, forced a "Logic Check" to ensure alignment, and requested a text-based Gantt Chart for the timeline.

Updated Prompt: "Act as a successful Academic Grant Writer. Draft a robust Research Proposal for [topic] intended for [Target Audience: e.g., PhD Committee / Funding Body].

Please structure the proposal with the following detailed sections:

Title & Abstract: (A catchy title and a 200-word summary).

Problem Statement & Significance: (Why this, and why now? usage of statistics to prove urgency).

The 'Golden Thread' (Alignment Check): Explicitly map:

Gap: [What is missing?] -> RQ: [The Question] -> Method: [How we answer it].

Detailed Methodology:

Design, Participants, Instruments, and Procedure.

Expected Impact: (Theoretical contribution vs. Practical application).

Timeline (Gantt Chart format): Create a month-by-month text table showing phases: Literature Review, Data Collection, Analysis, Writing.

Risk Management: Identification of 3 key risks (e.g., access to data) and specific mitigation plans."

5. Hungarian Summary & Best Usage
Mire a legjobb ez a prompt? (Best Usage): Ez a prompt a kutatási terv (Research Proposal) összeállítására való. Ez az a dokumentum, amit a témavezetőnek (vagy a Doktori Iskolának / OTDK zsűrinek) le kell adni mielőtt a munka elkezdődne. A célja nem az eredmények bemutatása, hanem a meggyőzés: meggyőzni az olvasót, hogy a téma fontos, és a terv megvalósítható.

Valós példa (Real Life Example): Egy mérnök informatikus hallgató, aki "Okos otthonok biztonsági réseit" akarja kutatni.

A probléma: A tanár azt mondja: "Ez túl tág, szűkítse le, és írjon egy tervet jövő hétre."

A megoldás: A prompt "Golden Thread" része segít a fókuszálásban.

Gap: A régi protokollok nem kezelik az új IoT eszközöket.

RQ: Hogyan lehet blockchain alapú hitelesítést alkalmazni hűtőszekrényeken?

Method: Szimulációs kísérlet Pythonban.

A "Timeline" rész pedig generál egy táblázatot, amivel a hallgató bizonyítani tudja, hogy a félév végére elkészül a szoftverrel.