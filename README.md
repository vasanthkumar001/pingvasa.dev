# Vasanth Kumar M — Portfolio

Personal portfolio of **Vasanth Kumar M**, Network Engineer (IT Infrastructure & Operations) at the FDDI Chennai Campus, with a background in Flutter development.

**Focus areas:** Networking · Server Management · IT Asset Inventory

## Features

- Network-operations-console design with a live animated topology
- Dark and light theme toggle (remembers your choice)
- Domains, interface-style skills table, experience log and filterable work section
- Contact form via [Formspree](https://formspree.io)
- Responsive, accessible, respects reduced-motion settings
- Single static HTML file: no build step, no dependencies

## Project structure

```
.
├── index.html        # Main portfolio (console design)
├── classic/
│   └── index.html    # Earlier design, served at /classic
├── vercel.json       # Vercel config (clean URLs, security headers)
└── README.md
```

## Run locally

No tooling needed. Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Customise

Content lives in the `<script>` block at the bottom of `index.html`:

| What | Where |
| --- | --- |
| Domain cards | `DOMAINS` |
| Skills table | `IFACES` |
| Projects | `PROJECTS` |
| Contact form | `FORM_ENDPOINT` (add your Formspree form ID) |

## Deploy to Vercel

1. Push this repo to GitHub.
2. In Vercel, choose **Add New → Project** and import the repo.
3. Set **Framework Preset** to **Other**. Leave the build command and output directory empty.
4. Click **Deploy**. Every push to `main` redeploys automatically.

Or with the CLI:

```bash
npm i -g vercel
vercel --prod
```

## Contact

- Email: vasanthofficial2019@gmail.com
- LinkedIn: https://www.linkedin.com/in/vasanth-kumar-055114248/
- GitHub: https://github.com/vasanthkumar001
