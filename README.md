# Brio3

Marketing site for **Brio3** — a voice-AI platform for B2B lead pre-qualification.
The agent calls, listens, and pre-qualifies your outbound list before a human ever
picks up the phone, so only leads that said yes reach your reps.

## Pages

| File | Page |
|------|------|
| `index.html` | Home |
| `use-cases.html` | Use cases |
| `pricing.html` | Pricing |
| `company.html` | Company |

## Stack

Static HTML. Each page is fully self-contained — all CSS and JS are inline, with
fonts loaded from Google Fonts. No build step, no dependencies.

## Local preview

Open any `.html` file directly in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy (Vercel)

`vercel.json` sets `cleanUrls: true` so pages resolve without the `.html`
extension (e.g. `/pricing` instead of `/pricing.html`). Deploy by importing the
repo into Vercel, or:

```bash
vercel --prod
```

## Notes

- Demo CTAs currently point to `mailto:hello@brio3.com`. Swap these for your
  booking link (e.g. a Google Calendar URL) when ready.
- Footer links to Privacy, Terms, and a DNC policy are placeholders — add those
  pages before launch.
