# Intermittent Fasting Calculator

A fast, single-file intermittent fasting calculator (16:8 / 18:6 / 20:4 / OMAD) with a built-in TDEE and calorie-deficit estimator. No frameworks, no build step, no external dependencies — just one `index.html`.

## Features

- Protocol selector: 16:8, 18:6, 20:4, OMAD
- Eating-window start time → exact eat/fast schedule
- TDEE via Mifflin-St Jeor (sex, age, weight, height, activity)
- Calorie target based on weight-loss goal, with safety floor
- Metric/Imperial toggle
- Mobile-first, fast-loading, accessible
- SEO: optimized title/meta, H1–H3 structure, `WebApplication` + `FAQPage` schema

## Deploy to GitHub Pages (step by step)

1. **Create a repo** on GitHub, e.g. `if-calculator`.

2. **Push these files** from this folder:
   ```bash
   git init
   git add .
   git commit -m "Intermittent fasting calculator"
   git branch -M main
   git remote add origin https://github.com/themoneyhunterJ/if-calculator.git
   git push -u origin main
   ```

3. **Enable Pages:** Repo → **Settings** → **Pages** → under *Build and deployment*, set **Source: Deploy from a branch**, **Branch: `main`**, folder **`/ (root)`** → **Save**.

4. **Wait ~1 minute.** Your site goes live at:
   ```
   https://themoneyhunterj.github.io/if-calculator/
   ```

5. **Update the URLs:** In `index.html`, replace `YOUR_USERNAME` in the `<link rel="canonical">` and the two schema blocks with your GitHub username (helps SEO + correct indexing).

## Add your affiliate link

In `index.html`, find the placeholder:

```
[CLICKBANK_AFFILIATE_LINK]
```

Replace it with your ClickBank hoplink. It already uses `rel="nofollow sponsored noopener"`, which is the Google-recommended attribution for paid/affiliate links.

## Customize

- Colors live in the `:root` CSS variables near the top of `index.html`.
- Calorie math: `7700 kcal ≈ 1 kg` of fat; safety floor is 1500 kcal (male) / 1200 kcal (female).
- Edit FAQ copy in both the visible `.faq` section **and** the `FAQPage` JSON-LD so they stay in sync.

## Disclaimer

Educational tool only — not medical advice. Encourage users to consult a healthcare professional before starting a fasting or calorie-restriction program.
