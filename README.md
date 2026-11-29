# AI Receptionist offer site

Single-file landing page (`index.html`, no dependencies, no external requests) for the
$97/month AI receptionist offer to US home services businesses.

## Deploy

Any static host works. Pick one:

- **Vercel:** `npx vercel deploy --prod` from this folder (or import the repo in the Vercel dashboard).
- **Cloudflare Pages:** `npx wrangler pages deploy . --project-name receptionist-offer`
- **GitHub Pages:** push to a repo, then Settings > Pages > deploy from branch, root.
- **Netlify:** drag this folder onto app.netlify.com/drop.

Recommended: serve it on its own domain (a lookalike domain used for cold email sending,
or a subdomain such as `offer.fullstackagency.net`). Buying the domain is a separate decision.

## UTM tracking

The page reads `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`,
`gclid` and `fbclid` from the URL, saves them in the visitor's browser, and appends them
to every booking-link click. That means the UTM values ride along into the booking flow,
so a booked call can be attributed to the exact email that produced it.

### Links for the four-email cold sequence

Base URL below is a placeholder. Replace `OFFER-DOMAIN` with the final domain.

| Email | Link |
|---|---|
| Email 1 (day 0)  | `https://OFFER-DOMAIN/?utm_source=cold-email&utm_medium=email&utm_campaign=ai-receptionist-launch&utm_content=email-1` |
| Email 2 (day 3)  | `https://OFFER-DOMAIN/?utm_source=cold-email&utm_medium=email&utm_campaign=ai-receptionist-launch&utm_content=email-2` |
| Email 3 (day 7)  | `https://OFFER-DOMAIN/?utm_source=cold-email&utm_medium=email&utm_campaign=ai-receptionist-launch&utm_content=email-3` |
| Email 4 (day 12) | `https://OFFER-DOMAIN/?utm_source=cold-email&utm_medium=email&utm_campaign=ai-receptionist-launch&utm_content=email-4` |

Use one `utm_campaign` per outreach push (e.g. `ai-receptionist-launch`,
`ai-receptionist-jan`) so batches can be compared.

## Server-side tracking (optional, next step)

Without a backend the page still passes UTMs to the booking link, but visit and
click counts need an endpoint. The page already sends `page_view` and `cta_click`
events; set one line before the script to activate them:

```html
<script>window.OFFER_BEACON_URL = "https://your-endpoint/track";</script>
```

A Supabase edge function, Vercel function or Cloudflare Worker that appends the JSON
body to a table is enough. Payload: `event`, `page`, `referrer`, `ts`, plus the UTM
keys and `cta` (which button was clicked).

## Editing

Everything is in `index.html`. Prices, the demo phone number and the booking URL are
marked in the HTML. The booking link currently points at the Votel scheduler on
`app.profitlead.agency`; update it if the booking page moves to fullstackagency.net.
