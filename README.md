# Luminary Technical Servers — frontend

Responsive static-first public website and console UI preview for Luminary Technical Servers (LTS), part of Luminary Technicals.

## Structure
- `index.html` — public platform overview
- `console/index.html` — noindex console interface preview
- `assets/` — shared styling, scripts and favicon
- `llms.txt`, `robots.txt`, `sitemap.xml` — discovery and crawler guidance

## Run locally
Open `index.html` in a browser or serve this directory with any static HTTP server. No package install or build step is required.

## Deployment
Deploy the repository root using GitHub Pages, Netlify or another static host. Configure the custom domain `lts.ltmp.qzz.io` and HTTPS with the hosting provider after DNS verification.

## Production integration required
The console is a frontend preview. It does not perform authentication, deployments, provisioning, billing, live telemetry, log streaming or incident management. These require backend APIs, identity and access management, infrastructure integrations, storage, audit logging and operational controls. Replace preview actions only after those services are implemented and security-reviewed.

The status interface is separately hosted at https://servers.luminarytechnicals.dpdns.org/; this frontend does not scrape it or invent uptime/metrics.
