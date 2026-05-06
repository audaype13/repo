# Frontend Deployment

## Deploy to Vercel (Recommended)

1. Go to [Vercel.com](https://vercel.com) and sign in with GitHub
2. Click "Add New..." → "Project"
3. Import your GitHub repository (you need to push this folder first)
4. Add environment variable:
   - `NEXT_PUBLIC_API_URL` = Your Railway backend URL (e.g., `https://deployment-production-a958.up.railway.app`)
5. Click "Deploy"

## Or Deploy to Railway

1. Go to Railway dashboard
2. Click "New" → "GitHub Repo"
3. Select your repository
4. Select "Next.js" as the service type
5. Add environment variables:
   - `NEXT_PUBLIC_API_URL` = Your Railway backend URL

## Build Locally

```bash
cd frontend-deploy
npm install
npm run build
```