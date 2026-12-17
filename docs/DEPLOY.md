# Deploys

- A push to `main` or `beta` deploys it. `.github/workflows/deploy.yml` runs the typecheck and tests, builds `dist/`,
  and pushes it as the one-commit branch `site-main` or `site-beta` (never push those by hand). A build whose tests
  fail is not published.
- The spunwave server checks those branches every minute and switches to a new build at once, so a push is live
  within about two minutes. `/SOURCE_COMMIT` on each site gives the commit it was built from.
- The beta is kept out of search engines.
- **Rollback:** revert the commit and push. Or, on the server, `nest-pull rollback main` (or `beta`) serves the build
  before it until the next push; `nest-pull list` shows the last five builds.
- `.github/workflows/pages.yml` still publishes `main` on GitHub Pages too (https://itsjupiter21.github.io/nest-bench/).

