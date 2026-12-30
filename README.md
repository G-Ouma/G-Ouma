# Gerald Ouma

I'm a Python developer in Nairobi, Kenya, working on backends, data pipelines and applied AI. I like building tools for real people with real problems: football scouts, organisations with too many documents, small shop owners and the teams around them.

Most of it is live or downloadable, so you can try it rather than take my word for it.

### What I've built

**[Football Scouting Intelligence](https://github.com/G-Ouma/Specialization/tree/main/Football%20Scouting%20Intelligence)** · [try it live](https://scouting-tool-13ok.onrender.com)  
A scouting tool that finds the player a squad is missing. A manager picks a need, like more goals or a better goalkeeper, and gets the best fits across five competitions with plain-words scout reports, similar players in other leagues, "hidden gems" and a printable shortlist. Built on about 1,500 matches of StatsBomb event data. The AI scout assistant can run on a self-hosted model, so club data stays in-house.  
`FastAPI` `PostgreSQL` `SQLAlchemy` `Alembic` `pandas` `scikit-learn` `AI tool calling` `Render` `Neon`

**[Enterprise RAG](https://github.com/G-Ouma/Enterprise-RAG)** · [try it live](https://enterprise-rag-9pyq.onrender.com)  
Organisations upload their documents and ask questions, and every claim in an answer links back to its source. When the documents don't hold the answer, it says so. Organisations are kept apart by PostgreSQL row-level security, and every answer is checked against its sources. It's scored on a fixed set of 100 questions, and the changes that made it worse were left out.  
`FastAPI` `PostgreSQL` `pgvector` `Gemini` `Docker` `Ragas`

**[Daily Sales Reporter](https://github.com/G-Ouma/Specialization/tree/main/Automation%20and%20Productivity/Sales%20Reporter)** · [website](https://g-ouma.github.io/Specialization/) · [download](https://github.com/G-Ouma/Specialization/releases/latest)  
A Windows app that emails a shop owner yesterday's sales and low-stock alerts every morning, straight from the Excel or CSV file they already keep. It has a setup wizard, a dashboard with charts, PDF export, an installer, a free trial and licence keys.  
`PySide6` `pandas` `SQLite` `PyInstaller` `Inno Setup` `GitHub Actions`

**[Duplicate Player Finder](https://github.com/G-Ouma/Specialization/tree/main/Duplicate%20Player%20Finder)** · [try it live](https://duplicate-player-finder.onrender.com)  
Finds players who were entered twice, merges the two records in one transaction without losing a match or goal, and can undo a wrong merge exactly from its log. The demo runs on made-up players.  
`FastAPI` `PostgreSQL` `SQLAlchemy` `JavaScript`

**[Research Brief Generator](https://github.com/G-Ouma/Specialization/tree/main/Automation%20and%20Productivity/Research%20Brief%20Generator)**  
Researches a topic on the web and writes a brief, then checks every citation, figure and quotation against the sources in code before you see it. You can read it in the browser or download it as a PDF, Word or Markdown file.  
`FastAPI` `Tavily` `Gemini` `ReportLab`

**Also:** an [AI Proposal Assistant](https://github.com/G-Ouma/Specialization/tree/main/AI%20API%20Assistant/AI%20Proposal%20Assistant) that prices freelance jobs in code and lets Gemini write the words, and a [Complaint Reply Assistant](https://github.com/G-Ouma/Specialization/tree/main/Web%20Applications/Complaint%20Assistant). Most of my work is in the [Specialization](https://github.com/G-Ouma/Specialization) repo.

### What I work with

**Backend:** Python, FastAPI, Flask, SQLAlchemy, Alembic  
**Data:** PostgreSQL (with pgvector and row-level security), SQLite, pandas, NumPy, scikit-learn  
**AI:** Gemini and self-hosted open models: tool calling, structured output, retrieval, and evaluating answers  
**Desktop:** PySide6 (Qt)  
**Shipping:** pytest, GitHub Actions, Docker, Render, Neon, PyInstaller

### How I work

- Every change goes through a pull request, and CI runs over 1,000 tests across my projects before it merges.
- AI handles the language. Prices, scores and figures are calculated in plain Python, and AI answers are checked against their sources.
- I measure before I keep a change, and I write READMEs that say plainly what works, what doesn't yet, and what's next.

### Get in touch

I'm open to backend and data roles, and to freelance work on automation and AI tools.

- Email: [geraldeouma@gmail.com](mailto:geraldeouma@gmail.com)
- Phone and WhatsApp: +254 111 577 163
