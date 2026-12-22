# Power Up Solutions: site revamp

Live: https://jamesonflex.github.io/Power-Up-Solutions/

Static one-page site (no build step). GitHub Pages serves `main` from the repo root.

## Files
- `index.html`: whole site (pages switch by `#hash`)
- `img/`: photos, logo (white/black), icons, `share-preview.jpg` (1200x630 link preview)
- `favicon.ico`, `apple-touch-icon.png`, `site.webmanifest`: tab / home-screen icons
- `robots.txt`, `sitemap.xml`, `llms.txt` (plain-text facts for AI answer engines)
- `services/` and six service pages (`tesla-powerwall-installation/`, `home-battery-backup/`, `residential-solar-installation/`, `solar-system-maintenance/`, `solar-system-expansion/`, `solar-power-purchase-agreement/`)
- `compare-solar-quotes/`: crawlable guide page targeting "how to compare solar quotes" / PG&E checklist searches
- City pages for AI and local search: `solar-company-placer-county/` (hub), `solar-company-rocklin-ca/`, `solar-company-roseville-ca/`, `solar-company-lincoln-ca/`, `solar-company-granite-bay-ca/`. Each has a short answer, the city's utility and permit rules with official sources, Power Up's checkable facts, FAQ + Service + Breadcrumb schema, and a last-updated date. Re-check the Google rating, Roseville Solar 2.0 rate and permit rules when updating.

## Analytics
GA4 is pre-wired but off. Paste the Measurement ID into `window.GA4_ID=''` in the `<head>` of every page (`grep -rl "GA4_ID=''" --include=index.html .` lists them). Events sent: `generate_lead` (quote + other forms), `click_to_call`, `click_to_text`. Mark `generate_lead` and `click_to_call` as key events in GA4.

## Moving to a custom domain
Find-and-replace `https://jamesonflex.github.io/Power-Up-Solutions/` in every `.html` file, `llms.txt`, `robots.txt` and `sitemap.xml` with the new domain, fix the links in `404.html`, then add a `CNAME` file.

## Lead routing
- Quote funnel: each completed request is emailed through EmailJS (service_vg0buu1 / template_4okl5ze, sent from Jameson's Gmail to tmcmanuspowerup@gmail.com, Bcc solarjameson@gmail.com). Settings live in the `EMAILJS` constant near the top of the script in `index.html`. Free plan: 200 emails/month.
- If the email can't be sent, the visitor gets a text-message and call fallback to the Rocklin office, (916) 350-1417 (`LEAD_SMS`).
- Referral form: emailed through the same EmailJS template (subject reads "New solar quote: Referral: [friend] · referred by [customer]"); falls back to a text if email fails.
- Careers and Dealer forms still use the text-message handoff to (916) 350-1417.

## Short links (for QR codes, texts, door hangers)
- `quote/?src=NAME` opens the quote funnel and tags the lead, e.g. `quote/?src=doorhanger-lincoln`. The tag shows as **Lead source** in the lead email and in GA4.
- `review/` opens Google's "write a review" box for the Power Up Solutions listing.
- `refer/` opens the Refer a Friend form.
- Every quote also asks "How did you hear about us?" (optional), with a "Who referred you?" box for referrals.

## Rep quote sheet
`quote-sheet/` (not indexed by search engines) builds a one-page quote: the customer's PG&E bill next to the PPA or ownership numbers, year-1 difference, PPA payment by year from the contract escalator, cost per watt with the battery split out, a down-payment check against California's $1,000 / 10% limit, and PG&E's contractor checklist ticked. Print / Save PDF from the page. Inputs stay in the rep's browser only.

**Team login.** The footer's "Team login" link opens `quote-sheet/`. The tool is encrypted in the page (AES-GCM, key derived from the team password with PBKDF2-SHA256, 310,000 rounds), so nothing in it can be read without the password. The password is shared with reps directly and is never stored in this repo. "Keep me signed in" saves the key on that device; clearing site data signs them out.

To change the password or update the tool, edit the plaintext source (kept outside this repo) and re-encrypt:
`QS_PASS='new password' python3 encrypt_page.py quote-sheet.src.html quote-sheet/index.html`
Changing the password signs everyone out.
