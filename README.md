# AI Radar Lite

AI Information Scanning Service - Lightweight AI news scanner.

Collects AI information from trusted sources, classifies into News/Articles, extracts keywords, and generates issue summaries.

## Sources

| Source | Type | Method |
|--------|------|--------|
| AI Times | News | RSS Feed |
| Hacker News | News | JSON API |
| arXiv | Article | XML API |
| GitHub Trending | Article | Web Scraping |

## Local Development

### Backend

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload --port 10000
```

API available at `http://localhost:10000`

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Edit `frontend/.env.local`:
```
NEXT_PUBLIC_API_URL=http://localhost:10000
```

Dashboard at `http://localhost:3000`

## Deploy to Render (Backend)

1. Create a new **Web Service** on [render.com](https://render.com)
2. Connect your GitHub repository
3. Settings:
   - **Root Directory**: `backend`
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `uvicorn main:app --host 0.0.0.0 --port 10000`
4. (Optional) Add environment variables: `ANTHROPIC_API_KEY` or `OPENAI_API_KEY`
5. Deploy

## Deploy to Vercel (Frontend)

1. Import project on [vercel.com](https://vercel.com)
2. Settings:
   - **Root Directory**: `frontend`
   - **Framework Preset**: Next.js
3. Add environment variable:
   - `NEXT_PUBLIC_API_URL` = your Render backend URL (e.g., `https://ai-radar-lite-api.onrender.com`)
4. Deploy

## Sharing

After deployment, share the Vercel URL. The dashboard is fully public and requires no authentication.
