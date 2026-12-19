# SplitSync

Split shared expenses by item, assign each dish to friends and see who owes whom. Includes editable receipt scanning, custom shares, settlement summaries, PDF exports and dark mode.

[Open SplitSync](https://splitsync-web.vercel.app/)

## Run locally

Install Node.js and npm, then run the following in the project root.

```sh
npm ci
npm run dev
```

Use `npm run build` for a production build in `dist/`. Vercel configuration is included.

## Data and configuration

Local accounts and guest expenses are stored in the browser. Clearing site data removes them. Review scanned prices before saving. Receipt recognition may download OCR resources on first use.

Firebase is optional. Copy `.env.example` to `.env.local` for your own Firebase web configuration. Never put service account credentials in the repository or in VITE_ variables. The reminder job is gated by the SPLITSYNC_ENABLE_REMINDERS repository variable.
