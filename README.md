# ATP Big Data Storage

End-to-end ETL pipeline and relational data modeling on the **ATP - Tennis Professionals** dataset (10,361 Top-500 players; March 1973 – February 2022), developed at ISCTE – University Institute of Lisbon (19/20 – Reference Project).

## Project Overview
* **Objective:** Transform an unstructured JSON dataset of historical ATP singles matches into a normalized, query-ready relational database in MySQL.
* **Scale:** 1,308,835 raw documents (600 MB) imported into MongoDB, consolidated into 681,980 unique matches.

## Architecture & Pipeline
1. **MongoDB & Docker (Data Cleaning & Normalization)**
   * Imported raw JSON into MongoDB running on Docker.
   * Created derived collections: `mentioned_countries`, `tournaments`, `players`, and `games`.
   * Standardized countries using **ISO 3166-1** codes and enriched missing player metadata using Jeff Sackmann's `atp_players.csv`.
   * Resolved duplicate perspectives (winner vs. loser records) to build the final `matches` collection.
2. **MySQL (Relational Modeling & Indexing)**
   * Exported cleaned collections via `mongoexport` to CSV and loaded them into 4 tables: `Countries`, `Tournaments`, `Players`, and `Matches`.
   * Defined primary and foreign keys (`Unknown` placeholder records created to preserve referential integrity for non-Top-500 opponents).
   * Added indexes to optimize analytical queries.

## Sample Analytical Queries
Executed queries covering country-level stats, Top 10 win rates, Top 10 left-handed Grand Slam win rates, and Top 5 Hard-court wins — with execution times between **0.05s and 1.74s**.

*Note: Group project developed for the Big Data Storage course (2025/2026) at ISCTE.*
