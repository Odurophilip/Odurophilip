<img src="assets/banner.png?v=2" alt="Oduro Philip. Data engineer and AI engineer in Accra, Ghana. Sources, pipelines, AI, products." width="100%">

I'm a data engineer and AI engineer. I build data pipelines and dashboards, I build AI that does real work inside products, and I ship whole products on my own: the backend, the web app, the mobile app, the AI and the launch.

## What I've built

<a href="https://www.wealthpadi.com"><img src="assets/wealthpadi.png" alt="Wealthpadi, a free AI money app" width="100%"></a>

<a href="https://pathaxis.io"><img src="assets/pathaxis.png" alt="Pathaxis, courses in SQL, Python and AI with an AI tutor" width="49%"></a>
<a href="https://tbgame.space"><img src="assets/tbgame.png" alt="TBGAME, football analysis and score predictions" width="49%"></a>

<details>
<summary><b>Inside Wealthpadi</b></summary>

**The product**
- Shows what is safe to spend today, anchored to your pay cycle rather than a rolling month, and works out when payday is from your own income
- Goals, investments, debts, loans, subscriptions, budgets with rollover, and net worth that stays honest: moving money into a goal is a transfer, not an expense
- A business book for small shop owners, with profit and loss, balance sheet, cash flow, stock and credit sales
- A petty cash book for people who manage an employer's float, with cash counts, reconciliation and receipt photos

**The AI**
- Maya, an assistant you can type to, talk to (Whisper speech to text) or send a receipt photo. She turns what you say into cards you confirm before anything is saved
- Tool calling across several LLM providers with automatic failover when one is rate limited or down
- Receipt reading with a vision model, with every field the model returns checked before it reaches the form
- Prompt injection hardening, rate limits and daily caps

**The engineering**
- FastAPI backend, Next.js web app, Expo (React Native) mobile app, Supabase Postgres with row level security
- Live share prices, FX rates and treasury bill rates, refreshed on schedules (GitHub Actions)
- Web push, mobile push and email (Resend), including monthly reports and pay-day nudges
- Private file storage with signed links, account deletion that really deletes, an admin dashboard for growth and feedback
- Hundreds of tests guarding the money rules, the reports and the AI's behaviour

</details>

## Data engineering

- [Champions League 2025/26 analysis](https://github.com/Odurophilip/Champions_league_2026), and the [2024/25 scraper](https://github.com/Odurophilip/ucl-champs-league-stats) that pulls the season's stats from ESPN
- [Airbyte to Postgres to Metabase](https://github.com/Odurophilip/Airbyte-Metabase): syncing Google Sheets into Postgres and reporting on it
- [Metabase and Postgres on EC2](https://github.com/Odurophilip/EC2-Metabase-PostgreSQL-Setup): the same stack on AWS

## Tools I reach for

- **Data:** Python, SQL (Postgres, SQL Server, MySQL), ClickHouse, Amazon Redshift, Microsoft Fabric, Airflow, Airbyte, PeerDB, Metabase, Power BI, Docker, AWS
- **AI:** LLM tool calling, vision and speech models, multi-provider failover, prompt safety
- **Product:** TypeScript, React, Next.js, React Native (Expo), FastAPI, Supabase
- **Shipping:** Vercel, Railway, GitHub Actions, Resend, web and mobile push

## Say hello

[LinkedIn](https://www.linkedin.com/in/oduro-philip/)
