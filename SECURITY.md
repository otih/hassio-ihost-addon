# Security Policy

## Supported Versions

The add-on versions in this repository are those currently published in
the Home Assistant Add-on Store. Please make sure you are running the
latest version before reporting an issue.

## Reporting a Vulnerability

Please report security vulnerabilities by opening a private security
advisory:

1. Go to the [Security](https://github.com/iHost-Open-Source-Project/hassio-ihost-addon/security/advisories)
   tab of this repository and click "Report a vulnerability".

Alternatively contact the maintainers listed in `repository.json`.

Please include:

- Which add-on and version is affected
- Steps to reproduce or a proof of concept
- The impact you observed

We will respond as soon as possible. Please do not disclose
unresolved vulnerabilities publicly.

## Hardening notes for add-on users

- Several add-ons in this repository request `host_network`, the
  Supervisor API and a writable mount of `/config`. Review each
  add-on's `config.json` before installing it in a security-sensitive
  environment.
- See [PRIVACY.md](PRIVACY.md) for the network endpoints each add-on
  communicates with.
