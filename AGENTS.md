# AGENTS.md

greekfi/docs: the Docusaurus site behind https://docs.greek.fi, served by Vercel (`vercel.json`, `.vercel/`). Cross-repo
facts (versions, addresses) are in `~/_greek/AGENTS.md`.

## Layout and commands

- The docs are one long page, `docs/index.md`. Nothing outside `docs/`, `src/` and `static/` (audit PDFs in
  `static/audits/`) is part of the site; `web/`, `wp-ghz/` and `wp-gk/` are old planning notes and whitepapers.
- `npm install`, `npm start` (dev server), `npm run build` (static site in `build/`). The README's
  `npm run deploy` to `gh-pages` is stale: there is no `gh-pages` branch.
- New branches start from a freshly fetched `origin/main` (`.cursor/rules/branch-from-origin-main.mdc`).

## API reference

The API reference between the `API:BEGIN` and `API:END` markers in `docs/index.md` is generated; don't edit it by
hand. Nothing regenerates it automatically (the old workflow lived in greekfi/protocol and is gone). To regenerate:

```bash
# in a greekfi/contracts checkout of tag 1.3 (~/_greek/contracts may be on a feature branch)
forge doc --out docs
# in docs/
FOUNDRY_DIR=<path to that checkout> npm run gen-reference
```

Without `FOUNDRY_DIR` the script looks for a sibling `../foundry`, which doesn't exist here.

## Writing style (the user's rules)

- Readers are market makers integrating quickly. Structure by persona: numbered start-to-finish paths for "I'm a
  holder" and "I'm a writer", with setup first.
- Write instructions: "this is how to X". Cut motivation sentences, design praise and benefit tails. State each fact
  once.
- No em dashes. No edge cases the reader will never hit: boundary, window and modifier mechanics belong in the
  settlement section, the API reference or NatSpec, so link there.
- Don't restate a table in prose, and don't build a table for what a two-line list covers.
- Leave out: legacy or deprecation warnings for old deployments, "Why this matters" / "When it fires" / "Opting in"
  sections, permission-row mechanics, and sentences about what doesn't exist ("there is no X to register").
- Verify claims against the contracts, then report only the part that changes what the reader does.
- Look: stock Docusaurus (system fonts, right-hand TOC, github/dracula prism) with the brand blue (`--greek-blue` in
  `src/css/custom.css`) as the only accent. Don't bring back custom theming.
