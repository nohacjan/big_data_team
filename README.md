# Big Data Team — Spark Lakehouse projekt

Týmový repozitář pro semestrální projekt z kurzu Data Engineering. Projekt stavíme na scaffoldingu [`smoothgrinder/spark-lakehouse-starter`](https://github.com/smoothgrinder/spark-lakehouse-starter); zadání, referenční pipeline, Docker stack a CI jsou v něm.

> **Stav repozitáře:** Tento týmový repozitář zatím neobsahuje starter scaffold. Než začnete implementovat pipeline, přeneste sem obsah starter repozitáře (ideálně vytvořením týmu jako forku starteru; případně importem jeho obsahu do tohoto repozitáře). Zachovejte historii a konfiguraci starteru, zejména `.github/workflows/ci.yml`, `docker-compose.yml`, `uv.lock` a adresáře `spark_jobs/`, `dq/`, `dags/`, `reporting/` a `tests/`.

## Co udělat jako první

1. **Sestavte tým 4–6 lidí**, vyberte název a určete vlastníka repozitáře. Vlastník přidá ostatní členy jako collaborators.
2. **Připravte počítače:** Git a GitHub účet, Docker Desktop s Docker Compose v2 (přibližně 20 GB volného místa a nejméně 8 GB RAM pro Docker), `uv` a Python 3.11. Nainstalujte si IDE/AI coding agent podle preference.
3. **Ověřte instalaci** v terminálu, když běží Docker Desktop:

   ```bash
   git --version
   docker --version
   docker compose version
   uv --version
   ```

4. **Přeneste starter scaffold** do tohoto repozitáře a zkontrolujte `docs/STUDENT_ASSIGNMENT.md`, `docs/SANITY_CHECKS.md`, `docs/architecture.md` a `docs/runbook.md`.
5. **Nastartujte stack a ověřte referenční testy** (až bude scaffold přenesený):

   ```bash
   cp .env.example .env
   # Doplňte R2_* přihlašovací údaje, až je poskytne vyučující.
   docker compose up -d --build
   docker compose run --rm spark-master pytest -v
   ```

   Na Windows použijte `Copy-Item .env.example .env` místo `cp`. Dataset stahujte až po obdržení R2 údajů, podle `scripts/download_data.sh` (macOS/Linux) nebo `scripts/download_data.ps1` (Windows).
6. **Domluvte rozdělení práce**, otevřete issues/PRs pro jednotlivé úkoly a průběžně kontrolujte změny ostatních. Příspěvky všech členů mají být viditelné v Git historii.
7. **Zaregistrujte tým** podle instrukcí vyučujícího: název týmu, jména, GitHub usernames a URL týmového repozitáře.

## Navržené oblasti práce

Rozdělení upravte podle velikosti týmu; důležité je, aby všichni rozuměli celému Medallion toku.

- **Ingestion a HR:** Bronze ingestion, `silver_employees_scd2`, deduplikace a quarantine pro timesheets.
- **Finance:** FX calendar spine + forward-fill, invoices (formáty dat, credit notes, orphan quarantine) a expenses.
- **CRM a průzkumy:** CRM events a mitigace skew pro `VIP_CORP_001`, survey responses/answers.
- **Gold a reporting:** pět Gold martů, dashboard ve Streamlit + DuckDB a případný bonus ML.
- **Orchestrace, DQ, CI a agent skills:** Airflow DAG/backfills, `dq/checks.py`, DQ gates, CI a případné rozšíření marketplace skills.

## Co implementovat

Starter obsahuje funkční referenční clients Bronze → Silver pipeline, ukázku DQ a testy. Zbývající části jsou studentské TODO, zejména:

- Bronze ingestion a idempotentní zpracování po dnech.
- Silver transformace, SCD Type 2 a quarantine tabulky.
- Pět Gold martů, DQ kontroly a jejich Airflow orchestrace.
- Reportingové pohledy, testy a dokumentace architektury/runbooku.

Podrobný rozsah a KPI jsou popsány v [zadání](https://github.com/smoothgrinder/spark-lakehouse-starter/blob/main/docs/STUDENT_ASSIGNMENT.md) a [sanity checks](https://github.com/smoothgrinder/spark-lakehouse-starter/blob/main/docs/SANITY_CHECKS.md).

## Bezpečnost a lokální prostředí

- Do Git nikdy necommitujte `.env`, R2 credentials ani jiná tajemství. `.env` má zůstat lokální; při potížích sdílejte pouze redigované logy.
- Spark, Java/JDK, Hadoop `winutils.exe`, Airflow, PostgreSQL ani AWS CLI není potřeba instalovat lokálně — běží v Docker kontejnerech.
- Holdout dataset je určený pro závěrečné vyhodnocení; pipeline navrhujte inkrementálně a idempotentně.

## Doprovodný marketplace

[`smoothgrinder/spark-lakehouse-marketplace`](https://github.com/smoothgrinder/spark-lakehouse-marketplace) obsahuje příklady agent skills/plugins a jejich validátor. Je doplňkový; nejdřív zprovozněte týmový scaffold a referenční testy.
