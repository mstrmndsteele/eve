# eve web chat on Next.js

A Next.js app with an eve agent and a streaming web chat UI. The agent lives in
`agent/`, and the chat UI in `app/_chat/` talks to it through `useEveAgent()`
from `eve/react`.

## Run locally

```sh
pnpm install
pnpm dev
```

`next.config.ts` wraps the Next.js config with `withEve()` from `eve/next`. In
development it starts eve on an available port and rewrites same-origin eve
endpoints like `/eve/v1/session` to that server. Set `EVE_BASE_URL` to reuse an
already-running eve server instead.

The agent calls its model through the Vercel AI Gateway. Set
`AI_GATEWAY_API_KEY`, or link a Vercel project to use `VERCEL_OIDC_TOKEN`.

## Customize the agent

- `agent/agent.ts` selects the model.
- `agent/instructions.md` is the system prompt.
- `agent/tools/` holds typed tools. `get_weather.ts` is an example to replace.
- `agent/channels/eve.ts` decides who can reach the agent over HTTP.

## Before production

`agent/channels/eve.ts` ends with `placeholderAuth()`, which rejects browser
requests in production with a 401. Replace it with your app's auth provider,
such as Auth.js or Clerk, or with `none()` for a public demo.

## Deploy

On Vercel, `withEve()` writes the generated `services` and `routes` to
`.vercel/output/config.json`. The Next.js app stays the default app, and Vercel
routes public eve endpoints to the eve service before filesystem routing.

For other hosts, set `EVE_NEXT_PRODUCTION_ORIGIN` to the public origin that
serves the eve service namespace before running `next build`.
