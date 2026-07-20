# Security Policy

## Reporting a vulnerability

Please report security issues privately to **security@issueops.io**.

Do not open public GitHub issues, discussions, or pull requests for security vulnerabilities — those channels are public and would expose users to risk before a fix is available.

When reporting, include:

- A description of the issue and the impact you observed.
- Reproduction steps (or a minimal proof of concept).
- The affected repository and version or commit.
- Your contact preference for follow-up.

We will acknowledge your report within **5 business days** and provide an initial assessment within **10 business days**.

## Coordinated disclosure

We follow coordinated disclosure with a **90-day** embargo from the date the report is acknowledged. This window is used to develop, test, and ship a fix and to notify downstream operators. We may extend the window with the reporter's agreement when a fix requires more time, and we may shorten it if a vulnerability is being actively exploited in the wild or has been independently disclosed.

We will credit reporters in release notes and the published advisory unless the reporter requests anonymity.

## Supported versions

Repositories in this organization that publish packages ship security fixes for the **latest minor of each currently maintained major**. Older majors receive fixes only for vulnerabilities rated High or Critical, and only for as long as the major remains in the supported window announced on release.

## Scope

In scope: code in the official `issueops-io` repositories where this policy is shown. Out of scope: third-party plugins, hosted services that wrap the kernel, and infrastructure operated by anyone other than the maintainers of these repositories.
