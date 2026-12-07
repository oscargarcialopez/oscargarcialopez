# Óscar García López

AI engineer with a statistics background. I build LLM systems end to end and put them where
they earn their place, with tests and baselines to show it.

**Now.** Data & AI Engineer at a Spanish civil-engineering contractor, where I run an LLM
pipeline in production: every day, Gemini extracts tenderable public works from government
agreements, before they go to tender. I also built a tender search and alerting app on
Spain's procurement open data, and the monthly billing-control reconciliation on the ERP.
That code belongs to my employer, so it isn't here.

**Also.** [Fac2Gold](https://fac2gold.com), a SaaS I built alone that turns invoices into
accounting data with LLMs.

## Featured

**[llm-double-auction](https://github.com/oscargarcialopez/llm-double-auction)** — Gemini agents
on both sides of a sealed-bid double auction, benchmarked against the Myerson–Satterthwaite
bound. Flash plays the equilibrium to the cent, even when the game is told as selling a used
camera lens; Flash-Lite realises 45% of the gains where 84% is possible, and a smarter rival can
exploit it. 1,240 calls, $2 of API usage.

**[rag-temario](https://github.com/oscargarcialopez/rag-temario)** — RAG over 1,280 pages
of Spanish statistical regulation, evaluated on real exam questions labelled by the examiner.
BM25 already ranks the right area first for 93% of them; embeddings add little there but
detect unanswerable questions far better (AUC 0.98 vs 0.70), and rank fusion throws that
signal away. The README also lists everything that broke.

**[spain-vote-ev](https://github.com/oscargarcialopez/spain-vote-ev)** — What is one vote worth
in Spain's general election of 29 November 2026? A poll median with errors calibrated on
2015–2023, D'Hondt in all 52 constituencies and the investiture rules of article 99, simulated
100,000 times. Backtested on the 2019 and 2023 elections, with every assumption varied in public.

**Stack:** Python · SQL (T-SQL, PostgreSQL) · FastAPI · React · Gemini API · pgvector ·
Power BI/DAX · pytest · GitHub Actions

[LinkedIn](https://www.linkedin.com/in/oscargarcialopez-data) · o.garcialopez2@gmail.com
