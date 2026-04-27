# api-template

Lean GitHub template for shipping a typed JSON API + a web UI that
dogfoods that API, in a single Next.js project.

```
app/
├── api/v1/
│   ├── <resource>/route.ts   ← POST handler with CORS + validation
│   └── openapi.json/route.ts ← OpenAPI 3.1 spec
├── _components/              ← UI that calls the API
├── docs/page.tsx             ← Renders the spec
└── page.tsx                  ← Demo home
lib/api/
├── types.ts                  ← Wire types (Request / Response / ApiError)
└── validate.ts               ← Boundary input validation
```

The template ships with one placeholder endpoint, `POST /api/v1/echo`,
so you can `npm run dev` and see the loop work end-to-end before
swapping in your real domain logic.

## Use this template

GitHub: click **Use this template → Create a new repository** on the
repo page.

CLI:

```bash
gh repo create my-new-tool \
  --public \
  --template gabe-kafka/api-template \
  --clone
cd my-new-tool
cp .env.example .env.local
npm install
npm run dev
```

Open <http://localhost:3000> for the demo UI and <http://localhost:3000/docs>
for the rendered spec.

## Replace the echo endpoint

1. Edit `lib/api/types.ts` — define your `Request` / `Response` shapes.
2. Edit `lib/api/validate.ts` — fail fast at the boundary.
3. Rename `app/api/v1/echo/` → `app/api/v1/<your-resource>/` and update
   `route.ts` to call your domain logic.
4. Update `app/api/v1/openapi.json/route.ts` so `/docs` reflects reality.
5. Update the UI in `app/_components/`.

Keep:

- The `{ ok: true, … } | { ok: false, error, message }` discriminant on
  every response — clients can branch on `error` cleanly.
- The CORS allowlist (localhost any port + `NEXT_PUBLIC_APP_HOSTNAME`).
  Add more prod hostnames there.

## Adding auth or persistence later

Not in the lean template by design — most projects don't need them.
When you do, follow the pattern from `gabe-kafka/statics`:

- **Auth (NextAuth + Google):** add `next-auth` + `@auth/prisma-adapter`,
  drop in `auth.ts`, create `app/api/auth/[...nextauth]/route.ts`,
  protect routes with `await auth()`.
- **Persistence (Prisma + Postgres on Neon):** add `prisma` + `@prisma/client`,
  put schema in `prisma/schema.prisma`, expose `lib/prisma.ts`, add
  `prisma generate && prisma db push` to the `build` script. Provision
  Neon via the Vercel marketplace integration.

## Deploy

The repo is ready to deploy on Vercel as-is. Push to a Vercel-linked
project and the Next.js framework preset handles the rest. Set
`NEXT_PUBLIC_APP_HOSTNAME` in Vercel env to your prod domain so the
CORS allowlist accepts cross-origin clients.
