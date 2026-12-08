# Governance Commons Website

Astro site for [governancecommons.org](https://governancecommons.org), the public home of the maintainer-led Governance Commons initiative. It presents research, public explanations, discussion, and suggestions about human–AI governance. Protocols, practices, standards, and software linked here keep their own identities and authority; the site does not make them Governance Commons products.

## Repository Structure

This repository separates website source code from published content:

- `site/` — Astro website code licensed under MIT (`site/LICENSE`).
- `content/` — governance content licensed under CC BY 4.0 (`content/LICENSE`),
  except the republished Agent Dossier v1.0.2 schema copies, which retain
  Apache 2.0 with accompanying license text in their versioned directories.
  See [LICENSE.md](LICENSE.md) for the exact scope.

## Independent Work Discussed

- Agent Dossier, Agent Matrix, and Ontic Namespace Structure have their own
  specifications and release histories.
- Agent Project Orchestrator, Agent Team Protocol, Governance Record,
  ConformanceReport, and related tooling retain project-specific maturity and
  publication decisions.
- Historical Governance Commons release and package names remain documented for
  compatibility, without defining a future software or standards family.

The accepted RFC-0001 boundary remains inactive until gates G-1 through G-5 verify. The site must not describe Governance Commons as a certification authority or imply authority from ISO, NIST, IEEE, AAIF, or other external organizations.

## Development

```sh
npm install
npm run dev
```

## Build

```sh
npm run build
```

Astro writes the static site to `dist/`.

Verify that the Pages artifact contains the custom-domain marker and the five
Agent Dossier schemas with matching canonical `$id` values:

```sh
npm run verify:publication
```

## Deployment

- Code and build source: GitHub.
- Host: GitHub Pages, deployed by `.github/workflows/deploy-pages.yml`.
- Build command: `npm run build`.
- Publish artifact: `dist`.
- Custom domain: `governancecommons.org`.

The deployment workflow verifies the artifact before upload. GitHub Pages must
also have `governancecommons.org` configured as its custom domain, and public
DNS must point only to the records required by GitHub Pages. The checked-in
`public/CNAME` file is necessary but does not configure those external settings.

The last documented check (2026-10-07) reported `200` for five schemas at the
repository's default GitHub Pages address and `404` for canonical
`governancecommons.org` URLs. This is historical evidence, **not a current DNS
or HTTP result**. Keep RFC-0001 gate G-1 unverified until GitHub Pages custom-
domain settings, DNS, TLS, and all canonical schema URLs are tested again and
recorded with a timestamp and response evidence.

The legacy `netlify.toml` is retained as a portable static-host configuration,
but it is not the production deployment path.

## Live publication verification

After merging and deploying site changes, open GitHub Actions → **Verify live Governance Commons publication** → **Run workflow** on `main`. The read-only job records an actionable URL-by-URL report, runner DNS evidence, and a JSON artifact. A green run verifies the listed HTTPS requests and responses from that runner, **not** the full RFC-0001 G-1 acceptance gate or independent GitHub Pages ownership/DNS configuration.

Use `docs/www-18-browser-accessibility-checklist.md` to conduct and record hands-on keyboard, mobile, zoom, motion, contrast, and assistive-technology/browser reviews. These require actual browser observations; source changes alone do not establish WCAG conformance.
