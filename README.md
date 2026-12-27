# Makers — Global Marketplace

A bilingual (Korean/English) marketplace prototype for physical products, digital goods, and creative services.

## Run in GitHub Codespaces

1. Open this repository on GitHub.
2. Select **Code → Codespaces → Create codespace on main**.
3. In the terminal, run:

```bash
python3 -m http.server 8000
```

4. Open port **8000** from the **Ports** panel.

## Current features

- Korean / English language toggle
- Browse demo listings
- Search by listing, seller, or description
- Filter physical products, digital products, and services
- Add a listing and view its details
- Save listings in the current browser using localStorage

## Important limitations

This is a front-end prototype. Listings are stored only in the browser where they were created. There is no shared database, user authentication, real payment processing, seller verification, or order management yet. Do not enter sensitive personal or payment information.

## Next development milestones

1. Add a backend API and shared database.
2. Add secure user accounts and seller profiles.
3. Add image uploads and listing moderation.
4. Integrate a suitable payment provider after legal, tax, and age/eligibility requirements are reviewed.
5. Add order, refund, shipping, and customer-support workflows.
