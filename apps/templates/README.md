# Template source apps

These apps are source material for generated project templates.

- `web-chat-next-template` is a Next.js app with an eve agent and a streaming web chat UI, built on `eve/next` and `withEve()`.

Each template should run as a standalone project after it is copied out of the monorepo: no auth providers or credentials beyond a model key, and a `placeholderAuth()` guardrail in `agent/channels/eve.ts` until the user wires up real auth. Framework wiring examples belong in `apps/frameworks`, and smoke-test-only behavior belongs in `apps/fixtures`.
