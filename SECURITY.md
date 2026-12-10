# Security Policy

## Supported versions

Security fixes are applied to the latest version on the default branch and the latest published release.

## Reporting a vulnerability

Please do not publish exploitable vulnerability details in a public issue. Contact the repository owner through the private vulnerability reporting feature on GitHub.

Include the affected version or commit, impact, reproduction steps, and any suggested mitigation. Do not include real credentials, personal data, or third-party secrets.

## Deployment guidance

- Keep the HTTP listener on loopback unless a protected deployment is configured.
- Use HTTPS and an authentication layer for public deployments.
- Restrict hostnames and origins.
- Store secrets in environment variables or a secret manager; never commit them.
- Apply rate limits and request-size limits at the edge.
- Review every tool for side effects before exposing it to an AI client.
