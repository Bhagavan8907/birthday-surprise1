# Birthday Surprise Website

A simple static site served with Express, ready to deploy on Railway.

## Deploy Steps

### 1. Push to GitHub
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

### 2. Deploy on Railway
1. Go to https://railway.app and sign in (with GitHub).
2. Click **New Project** → **Deploy from GitHub repo**.
3. Select the repo you just pushed.
4. Railway will auto-detect Node.js, run `npm install`, then `npm start`.
5. Once deployed, go to the service **Settings** → **Networking** → **Generate Domain** to get your public link.

That's it — you'll get a live URL like `https://your-app.up.railway.app` to share.

## Local test (optional)
```bash
npm install
npm start
```
Then open http://localhost:3000
