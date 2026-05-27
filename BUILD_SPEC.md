# CreaValue — Build Spec

*Hand this file to Claude Code to start the project. It is self-contained.*

---

## 0. How to work with us (read this first)

Two of us are building this together (a parent and a teenager) and **we are beginners at git, GitHub, and pull requests.** This project is partly a real product and partly our way of learning that workflow. So:

- **Work in small, reviewable steps.** One feature or fix per branch, per pull request. Keep diffs small enough that a beginner can read the whole change.
- **Narrate the git.** When a step involves git/GitHub, show the exact commands and say what each does — don't just do it silently.
- **No heavy machinery for v1.** No frameworks, no bundler, no package manager, no Node. Plain HTML, CSS, and JavaScript in one file. We can add tooling later *when there's a reason*, and you should explain the reason when we get there.
- **Optimize the code for readability over cleverness.** Comment the non-obvious parts. We need to be able to read and change every line.
- **Don't over-build.** If something isn't in this spec, ask before adding it.

There is already a **working reference implementation: `index.html`** (provided alongside this spec). Use it as v0 — don't rebuild from scratch. The job is to get it into a clean repo, get us deploying it, and grow it one small PR at a time.

---

## 1. What we're building

A value-comparison tool for supplements. The wedge: most supplement apps check *interactions* ("are these safe together?"). We answer the *buying* question — **"of the products available, which is the best value?"**

The core metric is **cost per effective dose**, normalized across the whole container. The insight we're showing: the cheapest tub on the shelf is usually *not* the best value per dose.

**v1 scope: creatine monohydrate only.** One category, done well.

---

## 2. Goals and non-goals

**Goals (v1)**
- A single static page that lists creatine products and ranks them by real cost per month at an effective dose.
- An adjustable "effective daily dose" input that recomputes everything live.
- A third-party-tested trust badge surfaced inline.
- Clean separation of *raw label data* from *computed value metrics*.
- Deployable free on GitHub Pages.
- Code simple enough to be our git/PR practice ground.

**Non-goals (explicitly out of scope for now — do not build these)**
- No backend, database, accounts, or login.
- No interaction checker / medical-advice engine (crowded space + liability; not our wedge).
- No multi-retailer price scraping yet (this is the hard part; it comes much later).
- No second supplement category yet.
- No analytics, no cookies, no tracking.

---

## 3. Tech constraints

- Vanilla **HTML + CSS + JavaScript**, single `index.html` file for v1.
- No build step. The page must run by opening the file in a browser.
- Deploy target: **GitHub Pages** from the repo's default branch.
- Keep it dependency-free except web fonts loaded via `<link>`.

---

## 4. Data model

Each product stores **only raw label facts**:

```js
{
  name:   "Micronized Creatine",   // product name
  brand:  "Optimum Nutrition",     // brand
  grams:  600,                     // total grams of creatine in the container
  price:  34.99,                   // price of the whole container (USD)
  tested: "Informed Choice",       // third-party cert, or null
  url:    "#"                      // buy link (affiliate link goes here later)
}
```

**Rule:** never store a derived number. Cost per gram, cost per dose, cost per month, days of supply, and all rankings are **computed at render time** from the fields above.

---

## 5. The value engine

One pure function does the math. The only category-specific input is the **effective daily dose** (5 g for creatine), passed in as a parameter — *not* hard-coded inside the function. This is deliberate: swapping that constant (e.g. 300 mg elemental magnesium) lets the same engine serve future categories.

```
costPerGram  = price / grams
costPerDose  = costPerGram * dosePerDay
costPerMonth = costPerDose * 30
daysSupply   = grams / dosePerDay
```

---

## 6. v1 features + acceptance criteria

1. **Product list** — renders every item in `PRODUCTS` as a row showing brand/name, tub size, sticker price, cost per dose, and cost per month.
   - *Done when:* adding an item to `PRODUCTS` makes a new row appear with no other code changes.
2. **Value ranking** — default sort is ascending cost per month; the #1 value is visually highlighted.
   - *Done when:* the best-value product is clearly marked and sits on top by default.
3. **"Cheapest tub" vs "Best value" markers** — both are labeled, and they're allowed to be different products (that contrast is the whole point).
   - *Done when:* with the sample data, the cheapest sticker price and the best cost-per-month are different rows, both labeled.
4. **Adjustable dose** — a numeric input (default 5 g) recomputes all values live.
   - *Done when:* changing the input updates every number instantly.
5. **Trust badge** — products with a `tested` value show a certification badge inline.
   - *Done when:* tested products are visually distinguishable from untested ones.
6. **Honest disclaimer** — visible note that data is illustrative sample data and this is not medical advice.

---

## 7. The build plan (one PR per step)

Do these as separate branches/PRs so we practice the workflow. Pause after each so we can review and merge.

- **PR 1 — Repo setup.** Put `index.html`, `README.md`, and this spec in a clean repo. Walk us through creating the GitHub repo and pushing the first commit.
- **PR 2 — Turn on GitHub Pages.** Get the site live. Confirm the URL works.
- **PR 3 — Add a real product.** We look up a real current price; you help us add one line to `PRODUCTS` via a branch and PR. (This is mostly *us* practicing — keep your part minimal.)
- **PR 4 — Small feature.** One incremental UI improvement we pick together (e.g. a "days supply" sort, or a filter for tested-only).
- **PR 5 — Data refactor.** Move `PRODUCTS` out of `index.html` into a separate `products.json` and load it. Note: this will *break* opening the file directly (browsers block local file loads), which is the natural reason we now rely on GitHub Pages — explain that when it happens.

---

## 8. Later (not now)

- Per-category config so one engine compares creatine, magnesium, protein, etc.
- A real cost-per-effective-ingredient layer across multiple retailers (the hard, defensible part).
- Affiliate links in the `url` field as the revenue model.

Keep all of this out of v1. Mention it only if we ask.
