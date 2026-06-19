# node-nuxt-ssr 🔴

Minimal **Nuxt 3 SSR** fixture.

- SSR (Nuxt default). `nuxt build` → Nitro server at `.output/server/index.mjs`.
- `start` script: `node .output/server/index.mjs`.

## Expected on deploy
**Nuxt SSR → NOT in the Procfile/framework heuristic; depends on the `start`
script. If no `start` script → skipped-unknown-stack. Verify.**

- Unlike Next.js, the platform does not special-case Nuxt.
- With a `start` script present, launch should resolve via the generic
  `npm start` (npm-start buildpack).
- Without it, the stack would be unrecognized (skipped / unknown).

## Run
```bash
npm install
npm run build
npm start
```
