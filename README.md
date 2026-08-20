# granitepv.com — static site

A one-page static replacement for the Granite Point Ventures Wix site, ready for GitHub Pages.
No build step: `index.html` carries its own CSS and the hero figure is inline SVG.

```
index.html              # the whole site
assets/icon.png         # favicon (the dark 32px variant of the mountain mark)
assets/logo.png         # full mountain mark — kept, but deliberately unreferenced (see Design)
assets/team/*.jpg       # three headshots, 240px
.nojekyll               # serve files as-is, skip Jekyll
```

## 1. Publish

1. Create a repo and push these files to `main`.
2. **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main`,
   folder = `/ (root)`.
3. Live at `https://<user>.github.io/<repo>/` in a minute or two. Check it there before touching DNS.

## 2. Move the DNS

1. **Settings → Pages → Custom domain**: enter `www.granitepv.com`, save. This writes a `CNAME` file.
2. **Squarespace** holds `granitepv.com` and also answers for it — there is no separate DNS host and
   no Google Cloud project, despite what older notes say. Edit the records there.
3. Point `www` at `<user>.github.io` (CNAME). For the apex, four A records:
   `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
4. Verify **from outside the Squarespace panel** — it has reported "saved" for records that never
   propagated. `ops/aws/check-dns.py` in the `accumatch-pro` repo does this.
5. Once the check passes, tick **Enforce HTTPS**.

## 3. Retire Wix

Wix is paid through **16 May 2027** and cancelling early refunds nothing, so there is no rush — but
do not leave it serving. While it is up, `granitepv.com/about` still publishes a **five**-person team
and a "© 2021 by James Consulting" footer, both of which contradict this page.

## Content status

This is a **placeholder**: accurate, publishable, and not yet doing everything a sales page could.

Verbatim from the old site: all body copy, and the three team bios (from `/about`). Written here:
the one-line gloss under each of the four deliverables, the three Approach steps, and the closing
contact paragraph.

Two claims to confirm when convenient:

- **Titles** are "Partner + practice area". *Partner* asserts partnership status — if Joshua and Ines
  are not partners, use "Principal" or "Senior Advisor" (not "Consultant", which undersells two
  20-year careers).
- **Approach steps** assert how engagements are run. They are extrapolated from the firm's own
  "fixed-price deliverables on tight deadline" line.

Two things would strengthen it later, neither a blocker:

- **A case-study outcome.** The Work paragraph says what a client *asked for*, never what happened.
  No Granite Point outcome exists in any repo, plan, transcript or the Windows `sales/` folder —
  the only engagement material found there belongs to DNA Analytics, a separate company.
- **An attributed client quote.** The "Good listener…" line is framed as the firm summarising what
  clients say, which is honest as written. A real one-line quote with a first name and role would
  be stronger. Do not invent one.

## Design notes

- **The mountain mark is unused, on purpose.** The only available version is low-resolution (real
  detail stops near 600px; larger renders are upscaled and blurry) and has no dark value — its
  darkest pixel is `#877795`. Hairline pale strokes vanish beside a wordmark and fall apart when
  enlarged, so the header is a typographic wordmark. To restore the mark, supply the original vector
  (`.ai`/`.eps`/`.svg`); as SVG its stroke weight can be increased at small sizes.
- **The hero figure** is three two-state melt curves sharing a Tm of 72 °C but differing in van't Hoff
  enthalpy (170 / 130 / 90 kcal·mol⁻¹), with the tangent at Tm dashed for each. Geometry comes from
  θ(T) = 1/(1 + exp((ΔH/R)(1/Tm − 1/T))); the tangent slope is the analytic −ΔH/(4RTm²), which matches
  the numeric derivative of the plotted curve to ~1e-11, so the dashed rays sit exactly on the curves.
- **No Wix stock photography was copied** — those licences belong to the Wix site.
- The contact form became a `mailto:` link; GitHub Pages is static and cannot process form posts.
  Formspree or Netlify Forms if a real form is wanted.
- Only external dependency is Google Fonts (Inter + Cormorant Garamond), both with fallback stacks.

## Structure

Sections follow the order a prospect asks questions in:

| # | Buyer's question | Section |
|---|---|---|
| 1 | What do you do, for whom? | Hero |
| 2 | Do you understand my problem? | The problem |
| 3 | What exactly can I buy? | Services |
| 4 | How do you work? | Approach |
| 5 | Does it work? | Work |
| 6 | Who are you? | Team |
| 7 | What happens next? | Contact |

The seven deliverables were buried inside the old Projects paragraph and are the actual service
line, so they now *are* Services — condensed to four, as a 2x2:

| Kept | Absorbed |
|---|---|
| Market sizing | competitive matrix, benchmarking |
| Due diligence & valuation | valuation |
| Pricing | — |
| Positioning | — |

"Benchmarking" and "competitive matrix" named the same work; the matrix is a component of market
work rather than a standalone engagement, so both fold into market sizing. Diligence and valuation
are one engagement sold to one audience — investor, acquirer, board — so they share a card. Pricing
stays separate because it is go-to-market work with a different buyer.

Note this is now an editorial restructuring, not the firm's own list: the Work paragraph still
quotes all seven verbatim, which is correct, since it describes one past engagement rather than the
standing service line. "Fixed-price deliverables on tight deadline" was the last line of
About and is the sharpest differentiator on the page, so it now heads Approach.

## SEO / semantics

Semantic landmarks, one `h1`, headings in order, and a `ProfessionalService` JSON-LD block in
`<head>` carrying address, founding date, the three people and subject keywords. That block is a
second copy of those facts — update it whenever contact details or positioning change.

The telephone number is deliberately absent from **both** the page and the JSON-LD, so nothing
publishes what the page withholds. To restore it, add the Telephone row back to `.contact-grid`
and `"telephone":"+1-301-318-5121",` to the JSON-LD — both, or neither.
