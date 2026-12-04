# Cross-platform CI/CD | Node.js & GitHub Actions

Academic operating systems project demonstrating automated quality checks, multi-platform builds, dependency scanning, releases and deployment.

## Architecture

- Node.js and Express application exposing `/`, `/info` and `/env` for system and runtime information.
- `src/app.js`, `src/server.js`, `src/logger.js`: application, server and file logging.
- `__tests__/`: Jest and Supertest checks.
- `.github/workflows/`: CI, security scan, release and deployment workflows.

## Getting started

```bash
npm ci
npm start
# open http://localhost:3000
npm test
npm run test:coverage
```

## Automation and reports

| Workflow | Purpose |
| --- | --- |
| [CI pipeline](actions/workflows/ci-pipeline.yml) | Ubuntu, Windows and macOS; Node 18/20 matrix; tests, coverage and artifacts |
| [Security scan](actions/workflows/security-scan.yml) | npm audit and OS-specific permission checks |
| [Release](actions/workflows/release.yml) | Tag-based releases and distribution artifacts |
| [Vercel deployment](actions/workflows/deploy-vercel.yml) | Deployment configuration and git-ref-based rollback |

See the [Actions history](../../actions) for actual run status and available artifacts. A configured workflow is not evidence that every build or deployment succeeds.

## Operating system concepts

Ephemeral runners, processes, file systems, runtime environment variables, POSIX permissions and Windows ACLs.

## Configuration

Deployment requires authorized Vercel credentials configured as repository secrets. Never commit secrets. The original project is an academic demonstration, not a production service; deployment availability has not been verified.
