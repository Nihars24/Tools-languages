# 🛠️ X-Tool: Technology & Architecture Analysis

A comprehensive deep-dive into the tools, languages, and architecture of [x-tool](https://github.com/Nihars24) — an AI-powered tweet/thread generator SaaS.

## 📄 Documents

### 1. [Detailed Codebase Analysis](./x_tool_detailed_analysis.md)
An exhaustive file-by-file analysis covering:
- 🏗️ Architecture layers with diagrams
- 🔬 Technology-by-technology deep dive (TypeScript, Next.js, React, Tailwind, Supabase, OpenRouter)
- 🗄️ Complete database schema (10+ tables, 16 migrations)
- 🔄 5 full request lifecycle diagrams (tweet generation, login, OAuth, posting, cron jobs)
- 🔒 Security analysis (middleware, RLS policies, OAuth PKCE)
- 🐛 Code quality observations with improvement suggestions

### 2. [Tech Stack + Prompting Guide](./x_tool_deep_dive_and_prompting_guide.md)
A beginner-friendly overview covering:
- 📊 Comparison tables for every technology choice
- 🏠 Real-world analogies for each concept
- 🗺️ Full architecture map
- 🎯 Prompting masterclass (how to write better AI prompts)
- ✍️ Grammar analysis and communication tips

## 📊 Project Stats

| Metric | Value |
|---|---|
| Source Files | 142 |
| Code Size | 401 KB |
| React Components | 26 |
| API Routes | 10 |
| Database Tables | 10+ |
| AI Models | 8 |
| SQL Migrations | 16 |

## 🧰 Tech Stack Summary

| Category | Technology |
|---|---|
| Language | TypeScript 5 |
| Framework | Next.js 16 (App Router) |
| UI | React 19 + Radix UI |
| Styling | TailwindCSS 4 + Framer Motion |
| Database | Supabase (PostgreSQL) |
| AI | OpenRouter (8 free models) |
| Auth | Supabase Auth + X/Twitter OAuth 2.0 |
| Validation | Zod |
| Extension | Chrome Extension (Vite + CRXJS) |
| Deployment | Vercel |
| Package Manager | pnpm (monorepo) |
