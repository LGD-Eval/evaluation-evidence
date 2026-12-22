# Deprecated: `badge-a-plus.svg`

**Status: deprecated 2026-11-29. Do not use on new material.**

The asset is kept at this path so that existing links keep resolving. It must not be
displayed, and it must not be described as a certification.

## What it said, and why that is withdrawn

The file's own `<title>` and `aria-label` read:

```
LGD Certified A+ 100
```

Three separate claims, none of which this project can support:

| Claim in the asset | Rule it conflicts with |
|---|---|
| "Certified" | `LGD-Eval/evaluation-protocol/BADGES.md`: these badges "are **not certificates**, confer no certification, accreditation, or regulatory status" |
| "A+" | `BADGES.md` defines seven **outcome labels** (`VERIFIED`, `SUBSTANTIATED`, `UNRESOLVED`, `REJECTED`, `FAIL-OPEN`, `FAIL-CLOSED`, `REPRODUCIBLE`). There is no graded tier, and never was an official one |
| "100" | A score on a ceiling cannot discriminate: `scores.md` lists three items at `100/100`, so the scale reports "everything perfect" and hides which dimension was weak. Public critique of aggregate scoring (OpenSSF Scorecard's own documentation and the ICSE-SEIP 2023 study of 2,422 packages) is the standing evidence that aggregate scores mislead |

`LEADERBOARD.md` also instructed projects to embed this asset with the link text
`LGD Certified A+`, and the snippet carried no disclaimer — while `BADGES.md`
requires the disclaimer to be "visible wherever the badge is shown".

## What replaces it

Nothing at this path. A report carries the outcome label it earned, in text, with its
report URL and the `BADGES.md` disclaimer. Text labels do not get screenshotted into
procurement decks without their qualifier; images do.

## Existing links

Old links to `badge-a-plus.svg` now 404 unless they follow the redirect of a move; where
they resolved, they resolved to an image that made three claims this project withdraws.
A broken image is the correct outcome: it is visibly absent, rather than quietly
overstating.
