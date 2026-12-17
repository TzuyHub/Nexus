# NEXUS UNIFIED AI

NEXUS is a Vietnamese-first chat interface deployed as a Cloudflare Worker with a Workers AI binding. It does not require a separate AI provider API key. Cloudflare account setup and Workers AI usage limits still apply.

## What is included

- `src/worker.js`: Worker API and AI orchestration prompt.
- `public/`: chat interface.
- `ethical-core.json`: ethical style and mandatory safety policy.
- `nexus.config.json`: application settings.
- `wrangler.jsonc`: Worker, static assets, and Workers AI binding.

## Important capability notes

This starter uses **one Workers AI model** with different task lenses (coding, reasoning, analysis, research planning). It does not merge proprietary model weights or call ChatGPT, Claude, Gemini, or DeepSeek.

YouTube, X, and live web search are marked unavailable because this no-key build does not include their data connectors. Do not present planned searches as completed searches.

The Humanity toggle changes optional response style. Mandatory safety rules stay enabled in both modes.

## Deploy

1. Create a Cloudflare account.
2. Create a GitHub repository and upload this project.
3. In Cloudflare Dashboard, open **Workers & Pages** → **Create application** → **Connect to Git**.
4. Authorize GitHub, select this repository, and deploy.
5. Keep the root directory as `/`. The repository already includes `wrangler.jsonc`.
6. Ensure the Workers AI binding named `AI` is enabled. The config declares it as `env.AI`.
7. Open the generated `https://<worker-name>.<subdomain>.workers.dev` URL.

For an existing Worker, use **Settings → Builds → Connect** to connect the repository.

## Test

- `GET /api/health`
- `POST /api/chat` with JSON body:

```json
{
  "message": "Xin chào NEXUS",
  "history": [],
  "humanity": true
}
```

## Free usage

Workers AI has a free daily allocation, not unlimited usage. Cloudflare's current published pricing page lists 10,000 Neurons/day at no charge on the Workers Free plan. Usage beyond free allocation may require upgrading. Model availability and pricing can change; check the current Cloudflare dashboard.

## Local development (optional)

Requires Node.js and Wrangler:

```bash
npm install --save-dev wrangler
npx wrangler dev
```

Workers AI inference runs on Cloudflare's network, even during local development. Authenticate Wrangler when prompted.

## Security

- Do not put secrets in frontend files or GitHub.
- This starter has no user login; anyone who knows the public Worker URL can send requests.
- Add authentication and stricter rate limiting before exposing it to a large audience.
- Browser localStorage history is stored on the user's device only.
