# devalign-docs — Agent Rules

Technical documentation suite for the Devalign platform (`ARCHITECTURE.md`, `CONTRACTS.md`, `DATABASE.md`, `MODEL.md`, `PRD.md`, `ROADMAP.md`, `SCOPE.md`).

Academic manuscripts (MDPI *Computers* paper, UPC Thesis Memoria, and Capstone) live in the sibling workspace `c:\Projects\Devalign-Academic`, not in this repository.

## Documentation Standards

- **Scope:** Keep this repository strictly focused on live software architecture, API contracts, PostgreSQL/`pgvector` schema, ML/graph specifications, PRD, roadmap, and scope.
- **Grounded Facts Only:** Every endpoint path, database column, environment variable, or model hyperparameter documented here must match the actual code in `devalign-api/`, `devalign-ml/`, `devalign-web/`, and `devalign-scraping/`.
- **Diagrams:** Prefer maintainable Mermaid diagrams inside Markdown over binary image dumps.
- **Commits:** Use Conventional Commits (`docs(architecture): ...`, `docs(contracts): ...`).
