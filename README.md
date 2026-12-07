# Ramen genealogy

Production: https://ramen.databrew.co.kr/

## Checks

Use Node.js 20.19+ (or a supported newer version) and the committed npm lockfile:

```sh
npm ci
npm test
npm run lint
npm run build
```

## Production release

GitHub Pages publishes the root of the `gh-pages` branch (Settings > Pages >
Deploy from a branch). The `github-pages` environment allows only `gh-pages`.
Keep both settings aligned; `main` is the source branch, not a Pages deployment
branch. The workflow in `.github/workflows/deploy.yml` validates `main` and does
not deploy directly to that environment.

From a clean, verified checkout of the latest `origin/main`, using an existing
GitHub login with repository push permission:

```sh
npm ci
npm test
npm run lint
npm run deploy -- --message "Deploy source <full-main-commit-SHA>"
```

`predeploy` builds `dist`, and `gh-pages` pushes that output to `gh-pages`.
`public/CNAME` preserves `ramen.databrew.co.kr` in every release. GitHub then runs
its existing **pages build and deployment** workflow for the published branch.
Do not switch Pages to an Actions source or broaden environment branch access
for the validation workflow.

Record the exact published `gh-pages` SHA and its Pages workflow run URL. Wait
for that run to succeed, then verify the public HTML, its referenced JS/CSS,
`CNAME`, and representative product images against the same build output.
