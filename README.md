# ViaFortis

Production website for a UK carpentry and aluminium fencing company.

**Live:** https://www.viafortis.co.uk

[![Home page of the ViaFortis website](docs/home.jpg)](https://www.viafortis.co.uk)

## What it does

- Product catalogue with detail pages, cart and checkout
- Card payments with Stripe, and checkout contact details sent by e-mail
- Services, project gallery, FAQ and contact form
- Policy pages for privacy, terms, refunds and delivery
- Sitemap and robots rules for search engines

## Built with

Next.js 16, React 19, TypeScript, Tailwind CSS, Stripe, Nodemailer, Framer Motion, hosted on Vercel

## Run locally

```bash
npm install
npm run dev
```

Payments and e-mail need Stripe and SMTP credentials in `.env.local`. No credentials are stored in this repository.

## Author

Designed and developed by [Ali Toprak Tuğtekin](https://github.com/alitopraktug).
