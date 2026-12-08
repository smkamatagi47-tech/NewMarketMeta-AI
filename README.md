# MarketMate AI
**Smart Marketing Assistant for Small Businesses**  
*"Your Business. Your Customers. Your Growth."*

## Overview
MarketMate AI is a full-stack React + TypeScript + Express + SQLite + Google Gemini AI web application built for local shops, cafes, bakeries, restaurants, and home-based businesses.

## Key Features
1. **Welcome, Authentication & Business Registration** — Secure `scrypt` password hashing, signed session tokens, 9-field business onboarding, and an isolated Demo Workspace.
2. **Connected Dashboard** — Live KPIs, recent campaigns, saved content, dynamic recommendations, and real-data growth chart (zero fabricated stats).
3. **Products & Services Catalog** — Add, edit, delete (with confirmation), search, and filter products; automatically available to all AI assistants.
4. **AI Content Generator (Google Gemini)** — Product-grounded captions, headlines, descriptions, hashtags, CTAs, and WhatsApp messages in 6 languages (`English`, `Kannada`, `Hindi`, `Telugu`, `Tamil`, `Marathi`) and 6 tones.
5. **AI Marketing Campaign Planner** — Generates strategies, platform recommendations, budget allocations, and clearly labeled AI-estimated goals with full save/edit/delete CRUD.
6. **AI Customer Segmentation** — Analyzes product, price, category, and location into visual buyer segments (explicitly marked as AI-generated suggestions).
7. **AI Promotional Offers & Discounts** — Generates 6 offer categories while strictly enforcing your Maximum Discount Budget percentage on the server.
8. **Marketing Analytics** — Manual campaign results entry (views, likes, comments, shares, clicks, conversions), safe engagement rate calculation `((Likes + Comments + Shares) / Reach) × 100`, and Recharts visualizations.
9. **AI Marketing Advisor** — Reviews saved campaigns and real logged metrics to recommend improvements, refusing to invent advice when insufficient data is present.

## Setup & Running Locally

### 1. Configure Gemini API Key (Required for AI features)
Copy `.env.example` to `.env` in `marketmate-ai/`:
```env
GEMINI_API_KEY=your_google_ai_studio_api_key
GEMINI_MODEL=gemini-3.5-flash-lite
PORT=3001
SESSION_SECRET=replace-with-a-long-random-secret
```
Get a Gemini API key from [Google AI Studio](https://aistudio.google.com/). The key is read **only on the server** (`server/gemini.ts`) and never exposed to frontend code.

### 2. Run in Development
```bash
npm install
npm run dev
```
- Frontend: `http://localhost:5173`
- Backend API: `http://localhost:3001`

### 3. Build & Run in Production
```bash
npm run build
npm start
```

### 4. Run Automated Tests
```bash
npm run test:api
```
