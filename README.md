# CreaValue

> What your creatine *actually* costs — per effective dose, across the whole tub.

Most supplement apps tell you whether things are safe to combine. **CreaValue answers a different question: of the products on the shelf, which is actually the best value?**

Sticker price is misleading. A bigger tub at a higher price is often far cheaper *per dose*. CreaValue computes the number that actually matters — **cost per effective daily dose** and **cost per month** — and ranks products by it.

v1 covers exactly one category — **creatine monohydrate** — on purpose. One category done well beats ten done shallowly.

---

## Run it

No install. No build step. **Open `index.html` in any browser** (double-click it).

Once GitHub Pages is turned on, the live version will be at:
`https://<your-username>.github.io/creavalue/`

---

## How it works

Every product in the database stores only **raw facts off the label**:

| Field    | Meaning                                              |
|----------|------------------------------------------------------|
| `name`   | product name                                         |
| `brand`  | brand name                                           |
| `grams`  | total grams of creatine in the container             |
| `price`  | price of the whole container (USD)                   |
| `tested` | third-party certification (`"NSF Sport"`, etc.) or `null` |
| `url`    | where to buy (an affiliate link goes here later)     |

Everything else — cost per gram, cost per dose, cost per month, days of supply, the rankings — is **computed**, never hand-typed. The only category-specific input is the **effective daily dose** (5 g for creatine). Change that one constant and the same engine can compare any other supplement.

That's the rule worth internalizing: **never store a number you can derive.**

---

## Add a product (this is how you practice a pull request)

The entire database is the `PRODUCTS` list near the top of `index.html`. Adding a real product is the perfect first PR — a tiny, obvious, instantly-visible change.

1. Make a branch: `git checkout -b add-<brand>-creatine`
2. Add one line to the `PRODUCTS` list with a **real price you looked up**.
3. Commit, push, open a pull request.
4. Look at the diff — one clean line. Merge it. Refresh the page. Done.

See [`BUILD_SPEC.md`](./BUILD_SPEC.md) for the full step-by-step.

---

## Roadmap

- **v1** — creatine, single file, value ranking + trust badges *(here now)*
- Move the data into its own `products.json` file *(teaches why you separate data from code)*
- Turn on GitHub Pages so the site is live
- Add a second category by abstracting the daily-dose constant into a per-category config
- Later: real price-per-effective-ingredient across multiple retailers — the genuinely hard, genuinely open part

---

## Disclaimers

- **The data shipped with v1 is illustrative sample data, not live prices.** Replace it with real values before trusting any number.
- This is an educational tool for comparing value. It is **not medical advice** and does not diagnose, treat, or recommend any supplement regimen. Talk to a healthcare professional about what to take.
- Statements about supplements have not been evaluated by the FDA.
