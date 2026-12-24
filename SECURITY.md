# Security Policy

## Supported Versions

The app versions in this repository are those currently published in
the Home Assistant App store. Please make sure you are running the
latest version before reporting an issue.

## Reporting a Vulnerability

Please report security vulnerabilities by opening a private security
advisory:

1. Go to the [Security](https://github.com/iHost-Open-Source-Project/hassio-ihost-addon/security/advisories)
   tab of this repository and click "Report a vulnerability".

Alternatively contact the maintainers listed in `repository.json`.

Please include:

- Which app and version is affected
- Steps to reproduce or a proof of concept
- The impact you observed

We will respond as soon as possible. Please do not disclose
unresolved vulnerabilities publicly.

## Hardening notes for app users

- Several apps in this repository request `host_network`, the
  Supervisor API and a writable mount of `/config`. Review each
  app's `config.json` before installing it in a security-sensitive
  environment.
- See [PRIVACY.md](PRIVACY.md) for the network endpoints each app
  communicates with.

## AI involvement

Parts of this repository (documentation, CI workflows, build recipes)
were created or modified with the help of AI tools. All AI output is
reviewed before merging, but automated assistance can introduce errors
that human review does not catch. Judge every change like any other
third-party contribution.

## Liability

This repository is provided under the MIT License, **as is, without
warranty of any kind**. The maintainers and contributors — human or AI
assisted — accept no liability for damages, data loss, or security
incidents arising from its use. Each user is responsible for:

- Reviewing apps before installing them in a security-relevant
  environment
- Operating their own Home Assistant instance, including network
  isolation and egress controls
- Verifying that apps and images match their expectations before
  deployment
