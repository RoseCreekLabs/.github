# Security Policy

Rose Creek Labs LLC takes the security of our open-source tooling, reference code, and client systems seriously. This policy applies as the default across public repositories in the [`RoseCreekLabs`](https://github.com/RoseCreekLabs) GitHub organization unless a repository defines its own `SECURITY.md`.

## Supported Versions

Security fixes are prioritized for the latest code on each public repository's default branch (`main`) and its most recent tagged release, if applicable.

| Version | Supported |
| :--- | :--- |
| Default branch (`main`) | Yes |
| Latest tagged release | Yes |
| Earlier releases / unmaintained branches | No |

Private client deliverables and custom engagements are governed by the security and incident-response terms in the applicable Master Services Agreement (MSA) or Statement of Work (SOW).

## Reporting a Vulnerability

Please **do not** report security vulnerabilities through public GitHub issues, discussions, or pull requests.

1. **Preferred — GitHub Private Vulnerability Reporting:** Navigate to the affected repository's **Security** tab and select **Report a vulnerability** (if enabled on that repository) to submit a confidential advisory directly to maintainers.
2. **Email Fallback:** Send details to **[security@rosecreeklabs.com](mailto:security@rosecreeklabs.com)** with the subject line:
   `Security Report: <repository-name>`

### Helpful Details to Include

To help us reproduce and triage the issue quickly, please include:

- The affected repository, branch, commit SHA, or release version
- A concise description of the vulnerability and potential impact
- Step-by-step reproduction instructions or a minimal proof of concept
- Any suggested fix or mitigation you have identified

## Response Targets

- **Acknowledgment:** Within 2 business days of receipt
- **Initial Triage & Assessment:** Within 5 business days with severity classification and next steps
- **Remediation & Disclosure:** We aim to validate, patch, and coordinate a public disclosure timeline with the reporter before publishing advisories or exploit details.

## Safe Harbor & Good-Faith Research

We appreciate responsible security researchers who act in good faith. When reporting vulnerabilities in public `RoseCreekLabs` repositories, please:

- Test only against repositories or local sandboxes you control—never against client environments, production third-party services, or other users' data
- Avoid destructive actions, denial-of-service attempts, or unnecessary access to private data
- Give us a reasonable window to remediate before sharing findings publicly

If you comply with these guidelines, Rose Creek Labs LLC will treat your research as authorized and will not initiate legal action in response to good-faith vulnerability reporting.

*Effective Date: January 1, 2027*
