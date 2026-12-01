# gads — Google Ads, GA4 and Merchant Center CLI (curl-first)

One bash script that reads Google Ads, Google Analytics 4 and Google Merchant Center from the terminal or Claude Code, using a single service account. Sibling of [gsconsole](https://github.com/junixlabs/gsconsole) and [gsheet](https://github.com/junixlabs/gsheet).

- **Auth:** service account key → the script signs a JWT → short-lived token (~1h) per call. No SDK, no gcloud.
- **Deps:** `curl`, `jq`, `openssl`.
- **Key lookup order:** `GADS_KEY` (path to the JSON file) → `~/.config/gads/sa.json` → macOS Keychain item `gads-sa`. **Never commit the key.**

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/junixlabs/gads/main/gads -o ~/.local/bin/gads && chmod +x ~/.local/bin/gads
```

Make sure `~/.local/bin` is in your `PATH`.

## Set up (once)

1. **Google Cloud project:** enable *Google Ads API*, *Google Analytics Data API*, *Google Analytics Admin API* and *Merchant API*. Create a service account and download its JSON key.
2. **Store the key** (pick one):
   - Linux / any OS: `mkdir -p ~/.config/gads && mv key.json ~/.config/gads/sa.json && chmod 600 ~/.config/gads/sa.json`
   - macOS Keychain: `security add-generic-password -s gads-sa -a "$USER" -w "$(cat key.json)"`, then delete the file.
3. `gads whoami` prints the service account email. Add that email to each product:
   - **Google Ads:** Admin → Access and security → add user, access **Standard**. The Cloud project needs at least **Explorer/Basic** API access (Test access only reaches test accounts).
   - **GA4:** Admin → Account or Property access management → add the email as **Viewer**.
   - **Merchant Center:** Settings → People and access → add the email (Standard + Performance is enough to read). The Cloud project must also be registered with the Merchant API once (`developerRegistration:registerGcp` on the advanced/parent account, done by an Admin with a human developer email).
4. Check: `gads accounts`, `gads ga4-props`, `gads gmc-accounts`.

## Use

**Google Ads** (CID with or without dashes)
- `gads account <CID>`
- `gads report <CID> campaigns|keywords|terms|products|daily [START END]` — default last 30 days.
- `gads gaql <CID> "<GAQL>"` — any report.
- `gads mutate <CID> '<json>'` — **dry run (validateOnly)** by default; add `--confirm` to apply. Changes can spend money.

**GA4**
- `gads ga4-props` — accounts and properties the SA can see.
- `gads ga4 <PROPERTY_ID> <START> <END> <dims> <metrics> [LIMIT]`
  e.g. `gads ga4 123456789 28daysAgo today sessionDefaultChannelGroup sessions,purchaseRevenue`

**Merchant Center**
- `gads gmc-accounts`
- `gads gmc-products <MERCHANT_ID> [PAGE_SIZE]`
- `gads gmc-issues <MERCHANT_ID>` — products that are not eligible, with their issues.

**Anything else:** `gads api <METHOD> <PATH|URL> [BODY]`. Full GA4 / Merchant API URLs get the right scope automatically.

## Notes
- Money fields are micros: 100,000 = 100,000,000,000 micros.
- API version: `GADS_API_VERSION` (default in the script). Check the current one on developers.google.com/google-ads/api.
- Calling a client account through a manager (MCC): set `GADS_LOGIN_CID`. `GADS_DEV_TOKEN` only if Google still asks for one.
- Merchant Reports queries must select `id`.
