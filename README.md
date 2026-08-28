# 🥟 Kung Fu Chow

The legendary food directory for **JEM**, **Westgate** and **Jurong Point** — 300+ F&B
stalls in one Kung Fu Panda-themed page, with mall/cuisine/price filters, a
cuisine-colour-coded "wheel of fortune" to pick where to eat, and one-tap call,
WhatsApp and Google Maps buttons for every stall.

This is a single static page (`index.html`) — plain HTML, CSS and vanilla JS.
No build step, no dependencies, no backend.

## Run it locally

Just open `index.html` in a browser, or serve it:

```bash
npm run dev
```

Then visit `http://localhost:3000`.

## Deploy to Vercel via GitHub

**1. Push this folder to a new GitHub repo**

```bash
cd kung-fu-chow-app
git init
git add .
git commit -m "Kung Fu Chow food directory"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

**2. Import the repo into Vercel**

- Go to [vercel.com/new](https://vercel.com/new)
- Choose **Import Git Repository** and select the repo you just pushed
- Framework preset: **Other** (Vercel will detect it automatically — there's no
  build step, `index.html` is served as-is)
- Leave Build Command and Output Directory blank
- Click **Deploy**

That's it — Vercel gives you a live URL immediately, and every future push to
`main` redeploys automatically.

## What's inside

| File | Purpose |
|---|---|
| `index.html` | The entire app (markup, styles, data, logic) |
| `vercel.json` | Static deployment config (clean URLs) |
| `package.json` | Local dev script only — no runtime dependencies |
| `.gitignore` | Standard ignores for Vercel/Node tooling |

## Data notes

Stall names, units and cuisine tags were pulled from the official JEM,
Westgate (CapitaLand) and Jurong Point (Link REIT) store directories. Ratings,
phone numbers and precise map pins are cross-checked against Google for the
most prominent stalls; the rest still list correct unit numbers but show
"Not yet rated" and a Maps-search link instead of guessed data. Hours, numbers
and stalls change — always double-check before a special trip.

Fan-made theme inspired by Kung Fu Panda's spirit — original mascot art, not
affiliated with or endorsed by DreamWorks.
