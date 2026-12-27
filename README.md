# agimmobiliarevalcalepio

Jekyll website for Ag. Immobiliare VALCALEPIO.

Live at [https://agenziavalcalepio.bg.it/](https://agenziavalcalepio.bg.it/)

## Technical notes

### Hosting

The site is hosted on GitHub Pages using the standard (dependency-based) version of Jekyll.

GitHub Pages settings:

- Settings → Pages → Source: GitHub Actions (with “Deploy from a branch”, GitHub would publish the site without the listings)
- Settings → Environments → `github-pages`: deployments allowed from the `master` branch

### Local development

Local development requires Jekyll and `@staticsiteitaly/gulp` installed on your machine. See the official Jekyll documentation for installing Jekyll, and the `@staticsiteitaly/gulp` README for setup, `package.json` scripts and `_config.yml`.

GitHub Pages does not run Gulp: run `npm run build:assets` and commit `_assets/` before every push.

For local development, `_data/properties-api.json` is a placeholder file that is not committed: on GitHub Pages, the build workflow writes the real listings to it.

### Property listings

The listings are not scraped by this repository. An external scraper running on Apify reads the agency’s website on a schedule, validates the result and stores it as ready-made JSON. It triggers the deploy workflow only when the listings have actually changed, so the site is rebuilt only when needed.

If the scraped data is invalid, the scraper reports the failure and does not trigger a build, so the published site stays as it is.

Everything about the Apify scraper is documented internally.

### GitHub Actions

The following workflow runs automatically:

1. GitHub Pages Build (`.github/workflows/github-pages-build.yml`)

   Triggers on push to `master` and manually. Two external services also trigger it through the GitHub API: the Apify scraper when the listings change, and a scheduled job on cron-job.org that runs every year on 1 January at midnight (Europe/Rome) so the copyright year in the footer is refreshed. Both authenticate with the same fine-grained access token, named `AVC-WORKFLOW-DISPATCH` in GitHub. The token is stored in both external services (Apify and cron-job.org) and expires periodically: when it is renewed, it must be updated in both.

   Before building the site it downloads the ready-made listings from Apify and writes them to `_data/properties-api.json`, which Jekyll uses at build time to render the listings section, with property images served through wsrv.nl. After the Jekyll build, it copies `_assets/` into `_site/assets/` and `public/` into the root of `_site/`.

   If the data is incomplete, the build stops with an error and nothing is deployed, so the live site is left untouched.

   At the end of every run, whether it succeeded or not, it deletes the older runs of this workflow, keeping the latest three. It requires two repository secrets: `APIFY_TOKEN` (the Apify access token) and `APIFY_PROPERTIES_URL` (the URL of the stored listings).
