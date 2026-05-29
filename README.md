# HPM 883 — Course Landing Page

Landing page for **HPM 883: Advanced Quantitative Methods** (UNC Gillings, PhD course in Health Policy & Management). Deployed at <https://hpm883.ssylvia.io>.

Per-semester course sites live under semester subdomains:

| Semester | URL | Source repo |
|----------|-----|-------------|
| Spring 2027 | `spring-2027.hpm883.ssylvia.io` *(when live)* | `unc-hpm-quant/HPM883-Spring2027` |
| Spring 2026 | `spring-2026.hpm883.ssylvia.io` | `unc-hpm-quant/HPM883-Spring2026` |
| Spring 2025 | `spring-2025.hpm883.ssylvia.io` | `unc-hpm-quant/HPM883-Spring2025` |

## Local preview

```bash
quarto preview
```

## Deploy

`main` auto-deploys to Netlify via `.github/workflows/deploy.yml`. Requires `NETLIFY_AUTH_TOKEN` and `NETLIFY_SITE_ID` secrets on the repo.
