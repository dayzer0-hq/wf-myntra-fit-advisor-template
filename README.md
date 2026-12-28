# Myntra · Fit advisor (DZ0 simulation)

This is the DZ0 starter, as your own repository or a ZIP. It is a starting point, not the answer.

> **Practice project on made-up data.** We wrote these size charts and returns. They are not Myntra’s or any brand’s real charts, and they must not be used to choose a real size.

## What is here

| Path | What it is for |
|---|---|
| `data/myntra-sample-size-charts.csv` | The Myntra Sample Size Charts. Some rows are wrong on purpose (ticket 1). |
| `data/myntra-sample-returns.csv` | The Myntra Sample Returns — 60 returns to tie back to the chart rows (ticket 1). |
| `lib/data.ts` | Reads the CSVs. Your code goes in `lib/charts.ts` and `lib/fit.ts`: `sizesFor` and `sizeFor` (ticket 1). |
| `tests/` | An example test so `npm test` runs. Your tests go beside it (ticket 1). |
| `docs/` | `docs/chart-rules.md` goes here (ticket 1). |
| `app/api/fit/route.ts` | The fit route: a free OpenRouter model calling `sizeFor` (ticket 2). A stub for now. |
| `app/page.tsx` | The product page with the fit advisor. Build it from the Figma design (ticket 3). |
| `.github/workflows/ci.yml` | Runs `npm ci`, `npm test` and `npm run build` on every pull request, if you use GitHub. |
| `.env.example` | The one setting you need: `OPENROUTER_API_KEY`. |

## Run it

You need Node.js 22.12 or a later 22, any 24, or 26 and above. Versions 23 and 25 are not supported. The easiest choice is the LTS version from [nodejs.org](https://nodejs.org). Check yours with `node -v`.

1. `npm install`
2. Get a free key at [openrouter.ai/keys](https://openrouter.ai/keys). Copy `.env.example` to `.env.local` and paste the key there. Never commit `.env.local`.
3. `npm run dev` and open http://localhost:3000.

The model is OpenRouter's free router, `openrouter/free`, called through the Vercel AI SDK (`ai` + `@openrouter/ai-sdk-provider`). It costs nothing; free models have a daily limit, so your app should say so plainly when a call is refused.

## Put it live

Deploy free on [Vercel](https://vercel.com), either way:

- **From your repository:** in Vercel, Add New → Project → import it. Add `OPENROUTER_API_KEY` under Environment Variables in the sidebar, then redeploy.
- **From this folder, no GitHub:** `npx vercel login`, `npx vercel`, `npx vercel env add OPENROUTER_API_KEY --environment production`, then `npx vercel --prod`.

A new key only reaches a new deploy. The `….vercel.app` link is what you submit on the last ticket.

## Test it

`npm test` runs the tests with Vitest. In your own repository, GitHub Actions runs the same tests on every pull request, with no key. Handing in a ZIP? Run them yourself before you send it.

## How work is handed in

I give you the work in the project chat on DZ0, one ticket at a time. When a ticket is ready, press **Submit** at the top of the ticket, next to Brief, and send me one of these:

- a link to your own public pull request or repository, or
- a ZIP of this folder, without `node_modules`, `.next` or `.env.local`.

You do not need a GitHub issue, and you do not connect GitHub to DZ0. I review the work, then ask you a few questions about why you built it that way. The last ticket puts that reviewed code online: press **Submit**, choose Live link and paste it. The link does not replace the code, so if you changed anything since the review, send me the changed code first.
