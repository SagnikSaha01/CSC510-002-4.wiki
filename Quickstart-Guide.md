Frontend
1) run: npm install --legacy-peer-deps
2) run: npm run dev

Backend:
1) make .env file
- paste this info:

SUPABASE_URL=https://xoworgfijegojldelcjv.supabase.co
SUPABASE_KEY=sb_publishable_spawqJpYwnOS48MJVyvYpQ_QOgEHQgf


2)run this only first time setting up: python -m venv venv 

3)run: .\venv\Scripts\activate

4)run: pip install -r requirements.txt

5)run: python run.py <-- this starts backend

Tests:

type: pytest