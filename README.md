# Comic Book Generator (application only)

SvelteKit app: **UI**, **HTTP API**, disk storage, and CLI. Pipeline libraries live in **sibling repositories**, not in this tree.

## Sibling repos (same parent directory)

| Repo | npm name |
|------|----------|
| `../creative-foundation` | `creative-foundation` |
| `../creative-agents` | `creative-agents` |
| `../story-engine` | `story-engine` |
| `../comic-framework` | `comic-framework` |

This app declares `file:../…` deps on all four libraries plus **comic-framework**. **`postinstall`** runs **`scripts/install-sibling-libs.mjs`**, which runs `npm install` in each sibling so their **real-path** imports (e.g. from `../comic-framework/src/…`) resolve `node_modules` next to each repo.

Recommended folder layout:

```text
projects/
  creative-foundation/    ← its own git repo
  creative-agents/
  story-engine/
  comic-framework/
  comic-book-generator/   ← this repo
```

## Setup

```bash
cd comic-book-generator
npm install
npm run dev
```

```bash
npm run build
npm start
npm run cli:pipeline -- "Your premise"
```

See **DEPENDENCY-MAP.md** for how the repos fit together and how other apps can reuse the same libraries.

Optional: `.env` with `OPENAI_API_KEY`, `OPENAI_MODEL`, `OPENAI_BASE_URL` (used by **creative-agents**, pulled in via **comic-framework**).
