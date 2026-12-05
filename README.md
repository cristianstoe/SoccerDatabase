
# SoccerDatabase

**Football data ingestion, ETL and relational data modeling.**

![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=flat-square&logo=javascript&logoColor=F7DF1E)
![Node.js](https://img.shields.io/badge/Node.js-396D32?style=flat-square&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-1675A5?style=flat-square&logo=docker&logoColor=white)

## Overview

SoccerDatabase is a collaborative project developed in 2023–2024 to explore how football data from an external API can be transformed into structured relational data.

The project combines API integration, batch ETL scripts and database modeling to represent football entities and their relationships in PostgreSQL. Its focus is the data layer rather than a user-facing application.

## Data Flow

```mermaid
flowchart LR
    A["API-Football"] --> B["Extract<br/>Axios · JSON"]
    B --> C["Transform<br/>JavaScript · Entity mapping"]
    C --> D["Load<br/>Prisma ORM"]
    D --> E[("PostgreSQL")]
```

- **Extract:** Retrieve football data from REST API endpoints.
- **Transform:** Map API responses into relational records, resolve entity references and derive fields such as total goals.
- **Load:** Persist records using Prisma and PostgreSQL.

The scripts are designed for manual batch execution, not a scheduled or streaming pipeline.

## Data Model

The [Prisma schema](prisma/schema.prisma) defines 17 relational models covering countries, cities, seasons, leagues, teams, players, coaches, stadiums, matches, statistics and standings.

The schema includes primary keys, foreign-key relationships and association tables.

## Repository Structure

| Path | Purpose |
| --- | --- |
| [`ETL/`](ETL/) | Seven scripts for countries, seasons, leagues, teams, players, fixtures and player statistics |
| [`prisma/schema.prisma`](prisma/schema.prisma) | Relational database schema |
| [`prisma/migrations/`](prisma/migrations/) | Database migration history |
| [`docker-compose.yml`](docker-compose.yml) | Local PostgreSQL environment |
| `package.json` | Node.js dependencies and project configuration |

## Local Setup

Prerequisites: Node.js, npm, Docker with Compose, and an API-Football account for data ingestion.

```bash
git clone https://github.com/cristianstoe/SoccerDatabase.git
cd SoccerDatabase
npm ci
```

Review the Compose configuration before starting the database.

```bash
docker compose up -d
```

Configure `DATABASE_URL` in a local, untracked `.env` file using your own PostgreSQL credentials and the configured host port (5444).

```bash
npx prisma generate
npx prisma migrate dev
npx prisma studio
```

Prisma Studio provides an interface for inspecting the database.

The individual ingestion scripts are located in `ETL/`. Review their API configuration and compatibility with the current Prisma schema before running them.

## Project Status

This repository preserves an earlier learning and engineering project. It illustrates REST API ingestion, entity mapping and relational database design.

Some legacy ETL scripts need schema alignment and configuration updates before an end-to-end run can be considered reproducible. Automated tests and orchestration are not currently implemented.

## Contributors

[Cristian Stoenica](https://github.com/cristianstoe) · [GuiThiesen](https://github.com/GuiThiesen)
