Block 1: Literature Review Development
1. Original Prompt Block (English)
Prompt: "Create a comprehensive literature review on [topic]. Identify the 15 most cited articles published in the last 5 years, summarize their key findings, methodologies used, and provide complete publication details (authors, journal, year, DOI). Organise the results by recurring themes and highlight the theoretical frameworks utilised across these studies."

2. Analysis -> Review -> Brainstorm
Analysis: This prompt aims to build the foundation of a research paper by gathering high-impact sources. It demands specific metadata (DOI, authors) and high-level synthesis (recurring themes).

Review: The request for "15 most cited" is specific but risky for an AI search engine. Citation counts vary by database (Google Scholar vs. Scopus), and AI might hallucinate specific citation numbers or struggle to retrieve exactly 15 distinct high-quality sources in one single "Standard" search pass. It works best with Perplexity's "Deep Research" or "Pro" mode.

Brainstorming: To improve this, we should ask for a structured output (Table) for readability and relax the "most cited" constraint to "highly influential" to ensure the AI focuses on relevance rather than struggling with exact citation mathematics. We also need to ensure it focuses on peer-reviewed sources to avoid blogs or news.

3. PRO / CONTRA
PRO:

Time-saving: Automates hours of searching and reading abstracts.

Structured: Forces the AI to look for specific elements (methodology, framework).

Thematic: Moves beyond a simple list to an actual synthesis of ideas.

CONTRA:

Hallucination Risk: Asking for exact citation counts or specific "top 15" lists can lead the AI to fabricate data to satisfy the number.

Overload: 15 papers with full summaries might hit the token limit or result in shallow summaries if not using "Deep Research" mode.

Formatting: The original prompt doesn't ask for a table, which might result in a very long, hard-to-read text wall.

4. Upgraded Prompt
Changes made: Added "Deep Search" instruction, requested a Markdown table for clarity, specified "Peer-Reviewed", and added a synthesis section.

Updated Prompt: "Act as an academic research assistant. Conduct a deep search to create a comprehensive literature review on [topic].

Step 1: Source Identification Identify 10-15 highly influential, peer-reviewed articles published in the last 5 years. Prioritize papers with high relevance and citation impact.

Step 2: Data Extraction (Table Format) Create a Markdown table containing the following columns for each article:

Author(s) & Year

Journal Name

Key Findings (Bullet points)

Methodology Used

Theoretical Framework

DOI Link

Step 3: Thematic Synthesis Below the table, write a narrative summary organizing these results by recurring themes. Highlight how these studies connect to or contradict each other."

5. Hungarian Summary & Best Usage
Mire a legjobb ez a prompt? (Best Usage): Ez a prompt a kutatási munka legelején a leghasznosabb, az úgynevezett szisztematikus szakirodalmi feldolgozás (Systematic Literature Review) fázisában. Segít gyorsan átlátni, kik a hangadók az adott területen, és milyen módszerekkel dolgoznak.

Valós példa (Real Life Example): Egy PhD hallgató vagy szakdolgozó, aki a "Mesterséges Intelligencia hatása a digitális oktatásra" (AI in Digital Education) témában kezdi a kutatását.

A probléma: Több ezer cikk jelent meg az elmúlt 5 évben, lehetetlen mindet elolvasni.

A megoldás: Ezzel a promittal a hallgató 5 perc alatt megkapja a legfontosabb 15 tanulmányt táblázatba rendezve, látja a fő elméleteket, és megkapja a DOI linkeket a források letöltéséhez.


