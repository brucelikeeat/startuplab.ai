# 🚀 Startup Intelligence MVP
An AI-assisted platform that evaluates startup ideas with structured analysis, deterministic scoring, and shareable reports.

## 🎯 Product Goal
Ship in ~2 weeks with one rule:
**LLMs do reasoning. Deterministic code does structure + scoring.**

## 🧱 Architecture
```text
User
 ↓
Next.js Frontend
 ↓
API Gateway (Express)
 ↓
Agent Pipeline Orchestrator
 ↓
LLM + Research Tools
 ↓
Scoring Engine (deterministic)
 ↓
PostgreSQL + Redis
 ↓
Report Generator + Leaderboard
```

## 🖥️ Frontend
- ⚛️ Next.js + React + Tailwind CSS
- 📄 Pages: Landing, Submit Idea, Loading, Report, Leaderboard, Dashboard, Pricing
- ▶️ Main action: `POST /analyze-startup`

## 🔌 Backend API
- 🟢 Node.js + Express.js
- 🐘 PostgreSQL
- Endpoints:
  - `POST /analyze-startup`
  - `GET /report/{id}`
  - `GET /leaderboard`
  - `POST /vote`
  - `POST /subscribe`

## 🤖 Agent Pipeline (Controlled, Not Autonomous)
```text
Idea Parser
 ↓
Market Research
 ↓
Competitor Analysis
 ↓
Business Model Analysis
 ↓
Risk Analyzer
 ↓
Strategy Advisor
 ↓
Score Generator
```

Each stage is one prompt with structured output (JSON-first).

## 🧠 Orchestration
- Use `LangGraph` or `CrewAI`
- Pipeline flow:
  1. Parse idea
  2. Run market/competitor/business/risk/strategy stages
  3. Score with deterministic engine
  4. Return report JSON + HTML

## 📊 Deterministic Scoring Engine
Never let the LLM assign final score.

Categories:
- market_opportunity
- competition
- business_model
- scalability
- risk

Formula:
```text
score =
0.30 * market
+ 0.20 * differentiation
+ 0.20 * scalability
+ 0.15 * business_model
+ 0.15 * risk
```

Example output: **Startup Score = 74 / 100**

## 🗄️ Data Model
Tables:
- `users` (auth + subscription)
- `startup_submissions` (idea + metadata)
- `reports` (component scores + `report_json`)
- `leaderboard` (score + votes + timestamp)

## 🏆 Leaderboard Logic
```text
leaderboard_score =
0.7 * viability_score
+ 0.3 * user_votes
```
Weekly reset to drive repeat submissions and sharing.

## 💳 Monetization
- Free: 3 analyses/week
- Premium: $6.99/month
  - Unlimited analyses
  - Deep reports
- Payments via Stripe

## ⚡ Cost Control
Use Redis caching for similar submissions:
- If idea similarity is high, reuse prior report
- Saves latency and reduces LLM cost dramatically

## 📄 Report Sections
- Startup Summary
- Market Opportunity
- Competitor Landscape
- Business Model
- Risk Analysis
- Strategy Recommendations
- Startup Score

Output format: **JSON + formatted HTML**

## 🚢 Deployment
- Frontend: Vercel
- Backend: Render
- Database: Supabase Postgres
- Cache: Redis

## 🗓️ 2-Week MVP Plan
### Week 1
- Day 1-2: Frontend UI + submission flow + dashboard
- Day 3-4: API + database + report storage
- Day 5-7: Prompt pipeline + report generation

### Week 2
- Day 8-9: Leaderboard + deterministic scoring engine
- Day 10-11: Stripe + premium gating
- Day 12-14: Testing, polish, deployment

## ⚠️ Biggest Trap
Do not build an LLM essay generator.
Build a **structured decision system**.

Structure creates trust. Consistency creates product quality.
