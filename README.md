### Shay Bouchles

Econometrics background, now building data systems, scoring engines, and AI agents. Co-founder and CEO of PlayMind Labs (pre-seed). Most of my work sits where statistics meets production code: deterministic math underneath, LLMs only where language is the job.

**Stack:** TypeScript · Python · SQL (PostgreSQL, Supabase, MongoDB) · Next.js · R

---

#### Data engineering

**[Prediction Market Screener](https://github.com/shaythegay13/PredictionMarketScreener)** — Async ingestion and archival of Kalshi and Polymarket orderbooks. Token-bucket rate limiting, normalized cross-venue DTOs, SQLAlchemy 2.0 + Alembic on Postgres, cross-venue market matching, pytest-asyncio test suite.
`Python` `asyncio` `PostgreSQL` `Docker`

**[NYC Food Access Scraper](https://github.com/shaythegay13/map_scrapper)** — Pulls 30+ API, HTML, and PDF sources on community gardens, fridges, pantries, and markets across the NYC metro into one geocoded, deduplicated dataset.
`Python` `scraping` `geocoding`

#### Statistical modeling

**[Stability Engine](https://github.com/shaythegay13/playmindlabsengine)** — Real-time behavioral scoring for trading platforms: 7 signals → per-signal EWMA → weighted composite → two-sided CUSUM onset detection → intervention tier. Fail-open by design. The repo includes a public-data rerun on 547K Polymarket fills with a forward holdout, and documents where the results don't hold up yet.
`TypeScript` `EWMA` `CUSUM` `evaluation`

#### Fintech and onchain

**[LedgerLens](https://github.com/shaythegay13/ledgerlens)** — Explains *why* financial numbers changed, down to the CSV row. A deterministic engine does every total, variance, and contribution; the LLM only writes the wording, and a validation gate checks it.
`TypeScript` `Supabase` `LLM validation`

**[Signal Passport](https://github.com/shaythegay13/signalpassport)** → **[on Monad](https://github.com/shaythegay13/monad-metropolis)** — Deterministic, verifiable wallet-history bundles that a second app can verify offline. The Monad version adds HyperSync ingestion, onchain publication, independent verification, and a wallet-connected Next.js app.
`TypeScript` `Next.js` `Ethereum` `Monad` `Zod`

#### Agents and computer vision

**[Sentinel](https://github.com/shaythegay13/regime)** — Simulated security-operations investigations that use persisted incident memory to reorder tool calls. Python engine, MongoDB Atlas, serverless demo API, Next.js replay UI.
`Python` `MongoDB` `agents` `Next.js`

**[AisleGuard](https://github.com/shaythegay13/mergerisk)** — Warehouse worker–forklift proximity agent over an indexed video archive: Cosmos captions, YOLO evidence, hybrid video search, LLM reasoning, alert log. Team hackathon build.
`Python` `YOLO` `video search`

**[HVAC Construction Agent](https://github.com/shaythegay13/hvac)** — Flags margin erosion on HVAC construction projects. Pre-computed per-project dossiers, deterministic health scoring, chat over injected context.
`Python` `TypeScript` `Claude`

#### Product

**[Group Trip Planner](https://github.com/shaythegay13/travelplanner-frontend)** — Compresses an itinerary to any trip length while tracking whose priorities get dropped. Claude generates the activity pool against IDs assigned in code; ElevenLabs reads it out.
`Next.js` `Claude API` `ElevenLabs`

---

Also building **OpenEvaluator** (private): automates Maine site-evaluation permit forms from AutoCAD drawings.

Open to contract data and automation work — [Braintrust](https://app.usebraintrust.com/talent/2195685/) · shay.bouchles@gmail.com
