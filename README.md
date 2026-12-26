
# DevSecOps Pipeline Lab

An academic cybersecurity project exploring the integration of automated security analysis into a Jenkins-based CI/CD pipeline.

## Project Overview

This project uses Snyk's intentionally vulnerable Node.js Goof application as a controlled training environment for exploring DevSecOps practices, software vulnerability detection and static code analysis.

## Pipeline Architecture

```mermaid
flowchart TD
    A[Source Code Checkout] --> B[Install Dependencies]
    B --> C[Run Tests]
    C --> D[Generate Coverage Report]
    D --> E[NPM Security Audit]
    E --> F[SonarCloud Analysis]
    F --> G[Security and Quality Review]
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Jenkins | CI/CD pipeline orchestration |
| Node.js and npm | Application runtime and dependency management |
| SonarCloud | Static code analysis |
| Snyk | Vulnerability detection |
| Docker | Containerized application environment |
| PowerShell | Scanner setup and automation |
| GitHub | Source control |
| CodeQL and SARIF | Inherited security analysis configurations |

## My Contributions

- Implemented a declarative Jenkins pipeline.
- Configured repository checkout and dependency installation.
- Integrated npm vulnerability auditing.
- Configured SonarCloud project analysis.
- Automated SonarScanner setup using PowerShell.
- Used Jenkins credential binding for authentication.
- Troubleshot pipeline configuration and execution issues.

## Security Considerations

The underlying application contains intentional vulnerabilities and is intended exclusively for isolated, authorized laboratory environments.

This application must not be deployed to an internet-accessible production environment.

## Current Limitations

- Selected pipeline stages intentionally tolerate failures.
- Coverage generation requires further configuration.
- Successful end-to-end pipeline execution requires verification.
- Inherited security workflows require modernization.
- Production-grade security quality gates have not yet been implemented.

## Future Improvements

- Implement enforceable security quality gates.
- Introduce automated application testing.
- Modernize dependency and container scanning.
- Strengthen secret management.
- Document vulnerability remediation and validation.


## Attribution

The underlying Goof application originates from [Snyk's Node.js Goof project](https://github.com/snyk-labs/nodejs-goof).

My individual contributions primarily consist of Jenkins pipeline implementation, SonarCloud integration and DevSecOps configuration.

The original Apache 2.0 [license](LICENSE) is retained.

The original application documentation is preserved in [UPSTREAM_README.md](UPSTREAM_README.md).

This academic project was originally developed in September 2025 and migrated to this professional portfolio in December 2026, preserving the original Git commit history.

[Original academic repository](https://github.com/nilupul990/8.2CDevSecOps)

## Author

Nilupul Perera  
Cybersecurity Undergraduate | Victoria University, Australia
