# secret-scanning

| Workflow · Job | Description |
| --- | --- |
| `secret-scanning.yml` · `secret-scan` | betterleaks over git history. On a pull request only the branch range is scanned; elsewhere the full history. Findings are redacted in the log. |

Exceptions for whole paths or rules go into `.betterleaks.toml` (or `.gitleaks.toml`) in the project root, as `prefilter` and
`filter` expressions of [Betterleaks 2](https://github.com/betterleaks/betterleaks/blob/v2.0.3/docs/config.md#filtering). Keep
`useDefault = true` under `[extend]`, or no built-in rule runs. A `.betterleaksignore` lists the SHA-256 fingerprints of single
reviewed values (`betterleaks fingerprint`). Inline `gitleaks:allow` comments are ignored, and found secrets are never tried
against their provider.

[Documentation index](../../README.md)
