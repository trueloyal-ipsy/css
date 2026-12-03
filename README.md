# IPSY custom CSS scripts

The custom CSS running on IPSY's six TrueLoyal stores (US and MX, prod, staging and pre-prod). Each environment has its own folder with one `custom.css`. When the CSS changes, the file is overwritten, so the git history shows what changed and when.

## Layout

```text
MX-pre-prod/custom.css
MX-prod/custom.css
MX-staging/custom.css
US-pre-prod/custom.css
US-prod/custom.css
US-staging/custom.css
```

## Log

| Date | Envs | Notes |
|------|------|-------|
| 2026-10-12 | MX-prod, MX-staging, US-prod, US-staging | First copy. MX-prod and MX-staging are identical on this date. |
| 2026-12-03 | All six | All four existing stores updated to the 2026-12-03 store CSS. MX-pre-prod and US-pre-prod added. |

Only CSS goes in this repo.
