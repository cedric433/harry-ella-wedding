# Ella & Harry — Wedding Website

Static single-page wedding website for Saturday 29th May 2027 in Hampshire, UK (The Garden House at Norman Court, West Tytherley, followed by Test Lodge in Houghton).

Built as a plain, dependency-free `index.html` file and hosted on GitHub Pages. No third-party builders, tracking scripts, or watermarks.

## Structure

- `index.html` — All markup, styles, and basic client-side RSVP form validation.
- (Optional) Add compressed monochrome images to the repo root (or an `images/` folder) and update the `<div class="photo-placeholder">` block in `index.html`.

## To-Do Before Launch

- [ ] Replace the hero photo placeholder with a compressed monochrome image.
- [ ] Add step-by-step directions for the unmarked estate track at Norman Court.
- [ ] Add exact `what3words` address and Google Maps pin drop for The Garden House.
- [ ] Add parking notes for both The Garden House and Test Lodge.
- [ ] Replace placeholder taxi firm names and phone numbers with real local Hampshire firms.
- [ ] Add accommodation recommendations (Stockbridge, Winchester, Romsey, and local cottages/Airbnbs).
- [ ] Replace the on-the-day contact names and phone numbers.
- [ ] Swap the preview RSVP form for a live Tally.so embed (or equivalent form endpoint) to collect responses.
- [ ] Switch repository visibility to Public (required for free GitHub Pages hosting).
- [ ] Point custom `.co.uk` / `.uk` domain DNS records to GitHub Pages and enable **Enforce HTTPS** in repository settings.

## Deployment (GitHub Pages)

1. Go to **Settings > Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Select `main` and `/ (root)`, then click **Save**.
4. Under **Custom domain**, enter your domain name and save once DNS records have propagated.
5. Tick **Enforce HTTPS** once the certificate check passes.

## DNS Records (Apex Domain + `www`)

At your domain registrar:

- Four `A` records for `@`:
  - `185.199.108.153`
  - `185.199.109.153`
  - `185.199.110.153`
  - `185.199.111.153`
- One `CNAME` record for `www`:
  - `cedric433.github.io`

## Privacy Note

The page includes `<meta name="robots" content="noindex, nofollow" />` to keep it out of search engine results. Avoid committing private guest lists, addresses, or personal data to a public repository.
