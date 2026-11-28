# Clamp — Insurance Claims and Policy Prototype

Clamp is a browser-based prototype for exploring an insurance customer experience. It brings together policy analysis, policy comparison, claim filing, and a claim-tracking dashboard in a set of standalone HTML pages.

> **Prototype notice:** This repository uses a local mock database and browser-side demo flows. It is not connected to an insurer, does not submit real claims, and must not be used with real identity, policy, or claim data.

## Prototype areas

- **Policy analyzer** — upload a policy document in the interface and explore a sample analysis flow.
- **Policy comparator** — compare policy information in a dedicated view.
- **Claim filing** — walk through a guided claim experience with sample data.
- **Claim tracker** — view a dashboard-style claims experience.
- **Access and intro screens** — sign-in and visual introduction pages for the prototype.

The main page files are `index.html`, `analyzer.html`, `compare.html`, `fnol_flow.html`, `dashboard.html`, `login.html`, and `open.html`.

## Run locally

The prototype is static HTML, CSS, and JavaScript. No package installation or build step is needed. Because the flows load local JSON data, serve the repository over HTTP rather than opening files directly:

```bash
git clone https://github.com/atulgupta-dev/clamp.git
cd clamp
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000). Choose a page such as `index.html` or `analyzer.html` from the local server.

## Mock data and integrations

- `mock_db.json` contains demonstration records.
- `mock_api.js` reads that JSON file and provides simulated lookups.
- Some pages load libraries such as GSAP, Three.js, and PDF.js from public CDNs, so those parts need an internet connection.

The repository's mock records include realistic-looking personal and policy fields. Treat them strictly as test fixtures: do not use them as real customer information, and do not add real personal data to the repository.

## Before building a real service

A production claims product would need a secure backend, real identity and insurer integrations, access controls, audit logging, privacy safeguards, and tested document-processing workflows. None of those should be assumed to be provided by this static prototype.

## License

No license file is currently provided. All rights remain with the repository owner unless a license is added.
