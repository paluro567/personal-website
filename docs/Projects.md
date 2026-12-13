# Projects

## TalQL · On-Demand Market Data and Valuation { #talql }

**The problem.** Risk teams needed market data, base valuations, and scenario NPVs when their work called for them. Those runs take far longer than a web request should stay open, so users needed a way to start a run and come back to it later.

**What I built.** I designed and implemented the parameterized FastAPI framework at the center of TalQL. A user chooses the workflow and its run parameters in the request, and the market data, base valuation, and scenario NPV workflows all go through the same path for starting a run and reporting its status. The workflows use Bloomberg market data to build valuation environments.

**Why the work runs as jobs.** The API doesn’t run the calculations itself. Each request starts an Azure Container Apps Job and returns a batch ID right away. The run gets its own container, so a long valuation doesn’t tie up the API, and compute is used only while a run is active.

**Tracking a run.** Users check a run’s status by batch ID at any point after the initial request returns. The API uses Microsoft Entra ID authentication and role-based access.

**My part.** I owned the framework’s design and implementation. The Azure environment it runs in was shared work with the wider team.

<div class="project-meta">
  <span class="tech-badge">Python</span>
  <span class="tech-badge">FastAPI</span>
  <span class="tech-badge">Azure Container Apps Jobs</span>
  <span class="tech-badge">Microsoft Entra ID</span>
  <span class="tech-badge">Bloomberg market data</span>
</div>

---

## Project Stellar · Financial Data Pipelines { #stellar }

**My role.** I’m the technical lead for Project Stellar. I lead delivery of the Microsoft Fabric and PySpark pipelines that support the Nippon Life reinsurance transaction, and I implemented their ingestion, validation, and reconciliation steps for policy and financial data.

**How the pipelines work.** The pipelines ingest policy and financial data into Microsoft Fabric, validate it with PySpark, and reconcile it before it is used for the transaction work. Because validation and reconciliation are steps inside the pipelines, data problems surface during a run instead of after the data has been handed off.

<div class="project-meta">
  <span class="tech-badge">Microsoft Fabric</span>
  <span class="tech-badge">PySpark</span>
  <span class="tech-badge">Python</span>
</div>

---

## GEAR · Investment and Actuarial Reporting { #gear }

**The problem.** Investment, risk, and actuarial teams relied on recurring SQL extracts, Excel preparation, and manual distribution. GEAR is a Python platform that generates their formatted Excel reports on demand and on a schedule. Each report starts from an Excel template the team already uses, so the output has to keep that template’s formatting. Libraries that open and resave a workbook rebuild the whole file, and formatting they don’t fully support can change or disappear.

**The decision.** I refactored the reporting engine to update the workbook XML directly. An .xlsx file is a zip of XML parts, so the engine writes query results into the sheet data and leaves the template’s styles and layout as the template author set them.

**Testing and deployment.** Every report runs through that engine, so I built a smoke-test suite covering 67 report configurations to catch regressions when the engine changes. I also built the Azure DevOps pipelines that deploy GEAR’s web application and report workers to Azure Container Apps and Jobs.

**My contribution.** I delivered 44 automated reporting workflows, saving an estimated 68 person-days of manual work per month. I received Talcott’s ACE Award for my work on GEAR.

**Platform throughput.** GEAR’s production report job recorded 5,450 successful executions over a 30-day period.

<div class="project-meta">
  <span class="tech-badge">Python</span>
  <span class="tech-badge">SQL</span>
  <span class="tech-badge">Excel / Open XML</span>
  <span class="tech-badge">Azure Container Apps and Jobs</span>
  <span class="tech-badge">Azure DevOps</span>
</div>

---

## File Delivery SLA Monitoring

I built a Python and SQL system that checks whether daily and monthly files arrive by their deadlines. It applies U.S. and Japanese business calendars, time zones, and grace periods, records outcomes in SQL Server, and alerts teams when files miss their deadlines.

---

## Microsoft Fabric Data Agent Evaluation

I evaluated Fabric Data Agent responses against expected answers for Oracle financial data. I authored natural-language questions paired with SQL examples to guide source selection, data type handling, and interpretation of financial terminology.

---

## Optum · Speech Recognition Data Pipelines

I built Python pipelines for healthcare audio and metadata and automated batch processing and monitoring with Jenkins. I also developed and evaluated speech-recognition models in Azure Machine Learning, comparing accuracy across experiments.

---

## Personal Projects { #personal-projects }

### Trading Signal and Execution System

I built a Python system that takes a trading rule from market data to an order, to understand the engineering involved at each step.

- **Market data ingestion:** pulls intraday prices from Alpha Vantage and Yahoo Finance and computes 5-, 9-, 20-, and 180-period EMAs.
- **Signal evaluation:** checks EMA crossovers and resistance breakouts across a watchlist.
- **Order execution:** submits market, stop-loss, and trailing-stop orders through the Alpaca API and tracks day trades to stay within pattern day trader limits.

[View the repository on GitHub](https://github.com/paluro567/trade-system)

### Market Data Analysis Tools

I built Python scripts for historical stock analysis, intraday screening, and valuation comparisons across watchlists. They cover RSI-based signals, P/E screening, and historical price patterns, and live in the same [repository](https://github.com/paluro567/trade-system).
