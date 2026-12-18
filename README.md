# mayankdevs.tech

Personal portfolio for Mayank Gautam — a single static page, no build step.

## Structure

- `index.html` — the whole site (markup, styles and script in one file)
- `vercel.json` — routing: proxies `/moneymatters/*` to the MoneyMatters deployment

## Deploying

Import the repo in Vercel with **Framework Preset: Other** and no build command.
Then add the domain `mayankdevs.tech` to this project.

## Before going live

In `vercel.json`, replace `REPLACE-WITH-MONEYMATTERS-PROJECT` with the
`.vercel.app` hostname of the MoneyMatters deployment.
