# What the published pages ask for and do not have

Found by `node gate-kit.js links` on 2026-12-22: 15 references across 2 pages.

| Page | Broken | First few |
|---|---|---|
| `docs/index.html` | 1 | `play/icon.svg` |
| `docs/play/index.html` | 14 | `app/assets/img/favicon.svg`, `app/`, `docs/screenshots/today-desktop.png`, `docs/screenshots/day-desktop.png` |

**The copies link to the repository root, not to themselves.** The `docs/play/` copy
of the app sits below the root and its relative references still say `assets/…`, which resolves to
`docs/play/assets/…`, where nothing is; every file it names exists at the repository root. It is the
same defect `holistic`, `kinemorph` and `LARGE_GLOBE` carry.

**Why it is recorded rather than rewritten.** Re-basing the references is mechanical, but whether the
copy is produced by a build or hand-made decides where the fix belongs — a hand edit to a generated
file is undone by the next build. That question is the owner's.

Until the question is answered, `links` stays red. **A blocked red beats a false green.**
