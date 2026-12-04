# Security policy

## Scope

The tool is designed to avoid including dotenv assignment values in normal audit reports. It does not execute or interpolate configuration values, send network requests, or modify configuration files. It still reads file contents into memory and reports variable names and line numbers. It is not a security boundary or a secret scanner: it cannot detect every leaked credential, remove secrets from memory, or guarantee that arbitrary malformed data will never contain sensitive information in a reported key name. Do not pass secrets as argument names or embed them in keys, and review reports before sharing them.

## Reporting a vulnerability

If private vulnerability reporting is enabled on GitHub, use the repository's Security tab. Otherwise contact the repository maintainer through a private channel if available. Avoid including real secrets, raw configuration files, or exploit details in public issues. Synthetic reproductions are preferred.

The current release line is 0.1.x; security fixes will be considered for the latest release. This is an early-stage project, not a formally audited security product.
