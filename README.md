# WorldCorp Realty – Marion & Citrus County Listings Map

Static interactive map of single-family homes for sale (no land/lots or pending homes) with per-property QR lead capture.

- `index.html` – the map (also served at `/listings/`)
- Leads are emailed to bc@southernhl.co, CC Krystal@wwaflorida.com (Resend via builderratespecial.com/api/lead; FormSubmit as backup).
- Deep link to a property: `/?home=<slug>` (QR codes use `&src=qr`).

No build step: Vercel serves the files as-is.
