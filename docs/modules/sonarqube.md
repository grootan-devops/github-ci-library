# sonarqube

| Workflow · Job | Description |
| --- | --- |
| `sonarqube.yml` · `sonarqube` | Runs in `sonarsource/sonar-scanner-cli:12.5.0.4351_8.5.0`, pinned in the library. Fetches full history (Sonar attributes issues to authors and measures new code against a baseline), downloads any `*-test-reports` artifacts for coverage, and waits on the quality gate. A monorepo child analyses as its own project, keyed by its subpath. |

[Documentation index](../../README.md)
