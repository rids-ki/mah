# My Almighty Home — Garden Waste Collection (Recreation)

Open **`index.html`** in any browser to view the site. Everything (HTML, CSS, JS) is
self-contained in that single file, so no server or build step is needed.

---

## Pricing model included in this build

| Plan | Price | What it covers | Effective per-collection |
|------|-------|----------------|--------------------------|
| **Single Collection** | **$31** one-off | One pickup, no commitment | $31.00 |
| **1 Month** ⭐ | **$108 / month** | 4 pickups + Kingdom Intelligence, billed monthly | $27.00 (save $4) |
| **3 Months** | **$288 / quarter** | 12 pickups + Kingdom Intelligence, prepaid quarterly | $24.00 (save $7, ~23%) |

All values are shown as AUD incl. GST on the page. You can edit them in two spots in
`index.html`: the `.tier` pricing cards and the `PLANS` object in the `<script>`.

---

## My suggestions on price & rules

**1. Keep the single collection as your anchor, not your best deal.**
$31 is your reference point. Every recurring plan should be visibly cheaper *per collection*
so the customer feels rewarded for committing. The current spread ($31 → $26 → ~$24.75) does this.

**2. Reward commitment with depth, not just a token discount.**
A 5–10% saving rarely changes behaviour. The weekly plan saves $5 (~16%) and the monthly
plan ~20% — enough to make the choice feel worth it. If margins allow, a 3-month prepay tier
at ~$22/collection (~30% off) is a strong loyalty hook for your best customers.

**3. Match cadence to the actual product.**
Garden waste for most households suits a roughly weekly pickup, which is why the 1-Month plan
(4 pickups) is the natural default and is marked **Most Popular**. The 3-Month plan (12 pickups)
is the same cadence but prepaid — position it as the loyalty/value play for committed customers,
not the entry point.

**4. Bundle the Kingdom Intelligence value into recurring plans only.**
The $19/mo AI assistant is a great retention tool. Including it free in the Monthly plan
makes the $99 feel like ~$80 of service + ~$19 of software, which justifies the price and
raises switching costs. Single-collection customers can be offered it as an upsell.

**5. Rules worth keeping crisp:**
- **Cancellation:** free with 10+ days notice — keep this; it lowers signup friction.
- **Pause over cancel:** let recurring customers *pause* instead of cancelling. A paused
  account is far easier to win back than a closed one.
- **Auto-discounts on the invoice:** transparent and trust-building — leave it as-is.
- **Pricing transparency:** state GST inclusion and currency up front (done in the footnote).
- **Skip credits:** if a weekly customer skips a week, credit it rather than refund — keeps
  cash in the system and reduces admin.

**6. Things to A/B test once live:**
- Whether the 1-Month plan converts better at **$108 (4 pickups)** vs **$99**.
- Whether a 3-Month prepay at **$288** outperforms a month-to-month plan with no lock-in.
- A small one-off "first collection" intro price (e.g. $19) to lower the barrier to the first pickup.

---

## Notes on the recreation

- The original site's exact CSS/fonts aren't publicly downloadable, so the visual design is a
  faithful interpretation of its **"Your Home, Your Kingdom"** heraldic theme (forest green +
  royal gold on parchment) rather than a pixel copy.
- The logo is rendered as a styled crest emblem (🏰) since the original logo image is a
  separate hosted asset. Drop in a real `logo.png` and swap the `.crest` span if you have it.
- "Sign Up", "Customer Portal", "Staff Login", and the Stripe checkout are placeholder links —
  wire these to your real endpoints before launch.
- Fully responsive (mobile menu, stacked cards), keyboard-accessible modal, and
  reduced-motion respected.
