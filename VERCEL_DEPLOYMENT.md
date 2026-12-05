# Vercel Deployment

## Required Environment Variables
- ENVIRONMENT=production
- DEBUG=false
- SECRET_KEY=<openssl rand -hex 32>
- DATABASE_URL=postgresql+asyncpg://... (Neon/Postgres)
- DEFAULT_ADMIN_EMAIL, DEFAULT_ADMIN_PASSWORD
- DEFAULT_COUNTER_EMAIL, DEFAULT_COUNTER_PASSWORD
- BACKEND_CORS_ORIGINS=https://your-frontend
- UPLOAD_ROOT=/tmp/data/uploads/documents
- LOG_DIR=/tmp/data/logs

## Deploy
1. Push to GitHub.
2. Import project in Vercel.
3. Set env vars.
4. Deploy.
