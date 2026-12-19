# Book Service | SQL Analysis

**Author:** Ingryd Oliveira · TripleTen Data Analyst bootcamp (educational project)

## Business objective
Explore a book service database to inform the design of a new reading product.

## Methodology
Used SQL queries and joins across five tables to investigate publication dates, ratings, reviews, authors and publishers.

## Key findings
819 of 1,000 books were published after January 1, 2000. Identified opportunities for catalog design and reader engagement; the small highly active user group limits generalization.

## Technologies
pandas, sqlalchemy, psycopg2-binary.

## Project files
- `analysis.ipynb`: original analysis, with reviewer feedback removed and local data paths adapted.
- `requirements.txt`: required Python packages (versions not pinned).

## Data and reproducibility
The original educational database is not included. Saved notebook outputs can be viewed without a connection. To reproduce the queries, configure `DATABASE_URL` with your own authorized PostgreSQL database containing the corresponding tables. Never commit credentials.

## How to run
From this repository's directory, create and activate a Python virtual environment, then run:

```bash
pip install -r requirements.txt
jupyter notebook analysis.ipynb
```

The saved results are from the educational notebook; this portfolio copy has not been rerun against the original data.

## Contributions
Suggestions and feedback are welcome via repository issues.
