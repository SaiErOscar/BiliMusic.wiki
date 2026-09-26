[⬅ Back to Home](Home) · [中文：版本策略](版本策略)

# Versioning

## Version Numbering

Semantic versioning `MAJOR.MINOR.PATCH`:

- **MAJOR**: architectural or incompatible changes
- **MINOR**: a feature set (e.g. v1.3 = desktop lyrics and appearance system)
- **PATCH**: fixes and small improvements — the current iteration granularity (v1.3.9 → v1.3.10 → v1.3.11)

## Preview Workflow

Every patch release follows a fixed path:

```
beta series (polish) → pre series (preview) → stable
```

- **beta** (e.g. `v1.3.9-beta1~9`): multiple rounds of interaction fixes for one feature
- **pre** (e.g. `v1.3.10-pre1~2`, pattern `x.x.x-preN`): feature frozen, under preview validation
- **stable** (`v1.3.10`): tagged once pre builds pass validation; the tag triggers CI publishing

Every beta / pre / stable goes through the full loop: build → verify → commit / tag / push → report artifact paths.

## Iteration Loop

After a fix or feature lands:

1. Bump the version in `package.json`
2. Update `docs/CHANGELOG.md` (user-facing: what problem was solved, not which files changed)
3. Update README download links
4. git commit → tag → push (SSH `origin` as primary, HTTPS remote `https` as fallback)
5. Build the Windows installer locally to verify

## Changelog

Full history: [docs/CHANGELOG.md](https://github.com/SaiErOscar/BiliMusic/blob/master/docs/CHANGELOG.md), covering everything since the first release on 2026-08-04. Recent versions:

| Version | Date | Theme |
| --- | --- | --- |
| v1.3.11 | 2026-09-22 | Auto-color swatches show live colors |
| v1.3.10 | 2026-09-19 | Desktop lyric auto colors (cover + screen sampling) |
| v1.3.9 | 2026-09-12 | Global color picker; nine rounds of appearance-panel fixes |
| v1.3.8 | 2026-09-08 | Font options (three-panel split) |
| v1.3.1 | — | Desktop lyric visibility state-machine rewrite |

## Roadmap

- [ ] Full download manager (task list, pause / resume)
- [ ] Multiple lyric sources with fallback
- [ ] Mini player window
- [ ] Listening history statistics
- [ ] Continued HarmonyOS PC refinements

## Related

- [Build and Release](Build-and-Release) · [Development](Development)
