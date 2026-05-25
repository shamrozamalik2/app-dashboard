# GHL Custom Dashboard — Vercel Deploy

## Project Structure
```
ghl-dashboard/
├── public/
│   └── index.html      ← Your dashboard page
└── vercel.json         ← Headers config (allows GHL iframe embedding)
```

## Deploy to Vercel

### Option A — Vercel CLI (fastest)
```bash
npm i -g vercel
cd ghl-dashboard
vercel
```
Follow the prompts. Your live URL will be something like `https://ghl-dashboard.vercel.app`.

### Option B — GitHub + Vercel Dashboard
1. Push this folder to a GitHub repo
2. Go to https://vercel.com/new
3. Import the repo → click **Deploy**
4. Done — auto-deploys on every push

---

## Configure in GHL Marketplace

In your app's **Custom Page** settings, set the URL to:

```
https://your-project.vercel.app?fname={{user.first_name}}&lname={{user.last_name}}&email={{user.email}}&location_id={{location.id}}&location_name={{location.name}}&city={{location.city}}&state={{location.state}}&country={{location.country}}&location_email={{location.email}}&location_phone={{location.phone}}
```

Replace `your-project.vercel.app` with your actual Vercel domain.

---

## Why vercel.json matters
The `Content-Security-Policy: frame-ancestors` header tells browsers that only GHL domains
are allowed to embed this page in an iframe. Without it, GHL may block the page from loading.

GHL domains covered:
- `*.gohighlevel.com`
- `*.msgsndr.com`
- `*.leadconnectorhq.com`
