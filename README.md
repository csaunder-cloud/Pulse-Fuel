# PulseFuel — Calories, Macros & Vitamins Tracker

A **single-file**, zero-dependency nutrition and fitness web app designed for active college students and young adults. Everything (HTML, CSS, JavaScript, SVG charts, and food database) is bundled into `index.html` — with zero backend, zero sign-up, and 100% browser-local privacy.

## Features

- **Today Dashboard**: Interactive SVG calorie ring, macro progress bars (Protein, Carbs, Fat, Fiber), workout calorie burn adjustment, hydration quick-tracker, 1-tap favorites, and meal-by-meal logging.
- **Vitamins & Micros**: Tracks 5 vitamins (A, C, D, B12, Folate) and 6 minerals/electrolytes (Iron, Calcium, Potassium, Magnesium, Zinc, Sodium) with % Daily Value progress and 1-click high-source food suggestions.
- **Food Library & Custom Meals**: 125+ built-in everyday foods & specific cooking ingredients (including an `Ingredients & Sauces` category for oils, sauces, condiments, flours, and seeds) with full macro + micronutrient profiles, search/category filtering, favorites pinning, and a custom food creator.
- **First-Time Guided Tour**: Interactive step-by-step walkthrough on first launch (and replayable anytime via the `?` button).
- **Goals & Trends**: Diet presets (*Lean Cut*, *Lean Bulk*, *Athletic Recomp*, *Low-Carb / Keto*, *Plant-Powered*, *Custom*), Mifflin-St Jeor BMR/TDEE calculator, 7-day calorie trend chart, dark/light mode, and JSON export/import backup.

## Run Locally

Double-click `index.html` to open it directly in any browser, or serve locally via Python:

```bash
python3 -m http.server 8000
```

## Host Online for Free

Because everything is bundled inside `index.html`, you only need to upload that single file:

1. **GitHub Pages**: Upload `index.html` to the root of a GitHub repository, then go to **Settings → Pages → Deploy from a branch (`main` / root)**.
2. **Netlify Drop**: Drag and drop the folder (or `index.html`) onto [app.netlify.com/drop](https://app.netlify.com/drop).
3. **Cloudflare Pages / Vercel**: Deploy with **no build command** and output directory set to `.` (root).
