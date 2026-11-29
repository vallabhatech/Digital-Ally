# Digital Ally

Digital Ally (formerly BizBoost) is a web app that helps small businesses create a basic online presence. It can generate a website, draft newsletter copy, and provide a short AI-generated summary based on the business information entered in the current session.

**Live site:** [digital-ally.xyz](https://digital-ally.xyz/)  
**License:** MIT

## Features

- **Website generation:** Enter business and contact details, describe the site, choose a color palette, and preview generated HTML.
- **Refine and export:** Ask for changes, switch between preview and code, copy the result, or download it as an HTML file.
- **Newsletter drafts:** Generate marketing copy from the business name and prompt.
- **Business dashboard:** Review the entered business profile and generated website. The optional AI summary uses only the current business name and whether a site has been generated. Traffic, sales, campaign, and review analytics are not connected.
- **Voice tools:** Dictate prompts and listen to text using browser speech APIs. Availability depends on the browser.
- **Language and style options:** English, Telugu, and Hindi interface options, plus curated color palettes.
- **Privacy modes:** Choose remote AI processing through Gemini or local template generation. The choice is versioned and can be changed or deleted.

Generated websites are model output and may need editing. Review links, contact details, accessibility, mobile layout, and code before publishing.

## How it works

1. The React app validates the form and collects the business details and website prompt.
2. In remote mode, the app sends the request to the Express AI gateway.
3. The gateway calls Google Gemini using a server-side API key and returns generated content.
4. The browser sanitizes the content for preview and offers copy/download controls.

In local-only mode, the browser uses deterministic templates; it does not call Gemini. Form fields and generated content are kept in the current tab's memory. The privacy preference and consent timestamp are stored in browser storage. See [PRIVACY.md](PRIVACY.md).

## Technology

- React 19, TypeScript, and Vite
- Tailwind CSS
- Express and Node.js
- Google Gemini via `@google/genai`
- Zod validation, DOMPurify preview sanitization, Helmet, and rate limiting
- Optional Redis for caching and quota tracking
- Vitest, React Testing Library, and Playwright

The server uses `gemini-2.5-flash` by default. Model selection can be overridden with server environment variables.

## Run locally

Requirements: Node.js 20 or newer and npm.

```bash
git clone https://github.com/vallabhatech/Digital-Ally.git
cd Digital-Ally
npm install
cp .env.example .env
cp server/.env.example server/.env
```

Set the server variables in `server/.env`:

- `GEMINI_API_KEY`: Gemini API key, server-side only.
- `SERVER_CLIENT_TOKEN`: Must match `VITE_SERVER_CLIENT_TOKEN` in the root `.env`.
- `GEMINI_MODEL`: Optional default model; per-task model variables can override it.
- `AI_CONSENT_VERSION`: Keep aligned with `CONSENT_VERSION` in `src/shared/privacy.ts`.
- Redis and quota variables are optional for local use; see `server/.env.example`.

Then start the backend and frontend in separate terminals:

```bash
npm run start:server
```

```bash
npm run dev
```

The frontend is served at [http://localhost:5173](http://localhost:5173); the API defaults to [http://localhost:5174](http://localhost:5174). Vite proxies API calls during development.

> **Token note:** `VITE_SERVER_CLIENT_TOKEN` is included in the built frontend, so it is visible to visitors. It is not a secret and must not be used as the security boundary for a public deployment. Keep the Gemini key server-side and configure server-side rate limits, quotas, and abuse controls.

## Checks

```bash
npm run lint:structure
npm run check:translations
npm run lint
npm run typecheck
npm run build
npm run test:unit
npm run test:unit:coverage
npx playwright install
npm run test:e2e
```

GitHub Actions runs structure and translation checks, lint/format validation, type checking, production build, unit tests, and Playwright E2E tests on pushes and pull requests to `main`, `master`, or `dev`.

## Project layout

- `src/app/`: App shell, context, and styles
- `src/components/`: Form, preview, privacy, and shared UI
- `src/features/generation/`: Gemini generation client
- `src/hooks/`: Generation, validation, and browser speech hooks
- `src/pages/`: Home, result, and dashboard pages
- `src/shared/`: Types, translations, validation, and privacy helpers
- `src/utils/`: Sanitization, retry, logging, and helper utilities
- `server/`: Express AI gateway, Gemini client, validation, quotas, and audit logging
- `e2e/`: Playwright browser tests

## Known limitations

- Remote generation requires a working Gemini API key and internet access.
- Generated content quality varies with the prompt and should be reviewed before use.
- Local mode uses templates and is not equivalent to Gemini generation.
- Dashboard traffic, sales, campaign, page-view, and review analytics are not implemented.
- Voice features depend on browser speech API support.
- Redis-backed quota tracking is unavailable when Redis is offline.
