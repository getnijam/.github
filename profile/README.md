# Nijam

Open source test reporting for Playwright, pytest and Vitest: run history, flaky-test scoring, failures with their traces and artifacts, and a verdict on every pull request, from every CI run.

Nijam is MIT licensed. Run it on your own infrastructure with every feature and no limits, or try it on [nijam.dev](https://nijam.dev).

## Get started

- **Run your own instance.** [getnijam/nijam](https://github.com/getnijam/nijam) holds a Compose file and an example env file: the API, the dashboard, Postgres and storage, up with one `docker compose up -d`. Guide: [docs.nijam.dev/self-hosting/deploy](https://docs.nijam.dev/self-hosting/deploy/).
- **Try the hosted sandbox.** [nijam.dev](https://nijam.dev) is free, with 1,000 tests a month and one organization per account. [What it allows](https://docs.nijam.dev/self-hosting/hosted-sandbox/).
- **Read the docs.** [docs.nijam.dev](https://docs.nijam.dev)

## Repositories

| Repository | What it is |
| --- | --- |
| [nijam](https://github.com/getnijam/nijam) | Deploy files for your own instance: Compose file, example env and guide |
| [api](https://github.com/getnijam/api) | The API: ingestion, analytics, auth and integrations (Node.js, Hono, Postgres) |
| [web-app](https://github.com/getnijam/web-app) | The dashboard |
| [pw-reporter](https://github.com/getnijam/pw-reporter) | Playwright reporter, [`@nijam/pw-reporter`](https://www.npmjs.com/package/@nijam/pw-reporter) |
| [vitest-reporter](https://github.com/getnijam/vitest-reporter) | Vitest reporter, [`@nijam/vitest-reporter`](https://www.npmjs.com/package/@nijam/vitest-reporter) |
| [pytest-reporter](https://github.com/getnijam/pytest-reporter) | pytest plugin, [`pytest-nijam`](https://pypi.org/project/pytest-nijam/) |
| [mcp-server](https://github.com/getnijam/mcp-server) | MCP server that lets AI agents read your runs, [`@nijam/mcp-server`](https://www.npmjs.com/package/@nijam/mcp-server) |
| [docs](https://github.com/getnijam/docs) | The documentation site, [docs.nijam.dev](https://docs.nijam.dev) |

## Integrations

GitHub checks and pull request comments, GitLab commit statuses and merge request notes, Slack notifications, and Google and GitHub sign-in. Single sign-on (OIDC: Okta, Entra ID, Auth0 and others) is available on your own instance.

## License

[MIT](https://github.com/getnijam/nijam/blob/main/LICENSE). The license covers the code, not the Nijam name or logo: see [TRADEMARKS.md](https://github.com/getnijam/nijam/blob/main/TRADEMARKS.md).
