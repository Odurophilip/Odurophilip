# Hi, I'm Oduro Philip

Data engineer and AI engineer in Accra. I build data pipelines (ELT) and dashboards, I build AI that does real work inside products, and I ship whole products on my own: the backend, the web app, the mobile app, the AI and the launch.

## Wealthpadi

**[wealthpadi.com](https://www.wealthpadi.com)** is a free personal finance app used around the world. I designed, built and run all of it.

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

**The launch**
- Blog, newsletter, flyers and product films, the films cut in my own editor below

## Also built and running

- **[Pathaxis](https://pathaxis.io)**: a learning platform for getting into tech, with structured courses in SQL, Python, R, Excel, AI, analytics and product, practice you write in the browser, and an AI tutor that knows where you are in the course
- **[TBGAME](https://tbgame.space)**: football analysis, score predictions, live scores and transfer news across Europe's top five leagues

## FilmCraft and PhotoCraft

**[FilmCraft](https://github.com/Odurophilip/filmcraft)** and **[PhotoCraft](https://github.com/Odurophilip/photocraft)** are an open-source video editor and photo editor written from scratch in Rust.

## Data engineering

- [Champions League 2025/26 analysis](https://github.com/Odurophilip/Champions_league_2026), and the [2024/25 scraper](https://github.com/Odurophilip/ucl-champs-league-stats) that pulls the season's stats from ESPN
- [Airbyte to Postgres to Metabase](https://github.com/Odurophilip/Airbyte-Metabase): syncing Google Sheets into Postgres and reporting on it
- [Metabase and Postgres on EC2](https://github.com/Odurophilip/EC2-Metabase-PostgreSQL-Setup): the same stack on AWS

## Tools I reach for

**Data:** Python, SQL (Postgres, SQL Server, MySQL), Airflow, Airbyte, Metabase, Power BI, Docker, AWS
**Product:** TypeScript, React, Next.js, React Native (Expo), FastAPI, Supabase, Rust
**AI:** LLM tool calling, vision and speech models, multi-provider failover, prompt safety
**Shipping:** Vercel, Railway, GitHub Actions, Resend, web and mobile push

## Say hello

[LinkedIn](https://www.linkedin.com/in/oduro-philip/)
