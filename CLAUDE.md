# clawengineering.com: context for Claude

Static site, no framework. Project pages are generated from the catalog.

## Run / verify

```
npm run build     # node scripts/build-project-pages.js
npm test          # node smoke.test.js
```

## Map

`index.html`, `projects.html`, `services.html` · `projects/` generated sheets · `assets/` css, js, img, docs · `code/` published source · `scripts/` build and image helpers.

## Rules

- Add a project the way README "Adding a project" says, then rebuild.

## Session protocol (CLAW repo standard v1)

- **Start:** read `docs/STATUS.md` before anything else. It's the hand-off: state, what's in flight, next up.
- **Finish:** in the same branch/PR as the work, add a dated entry at the top of `docs/LOG.md`
  (did / verified / left) and refresh `docs/STATUS.md` (In flight, Next up, Waiting on Caleb).
  `.claude/hooks/docs-check.sh` stops the session once if code changed and these didn't.
- Long-range plans stay in their own docs (`docs/ROADMAP.md` etc.); STATUS links to them, it doesn't copy them.
- Dated one-off reports (audits, reviews) go in `docs/archive/` once they're acted on.
