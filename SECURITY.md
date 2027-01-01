# Security policy

This repository currently has no executable source code or dependencies. Review this guidance when the first project is added.

## Reporting

If available, use **Security → Report a vulnerability** to report security concerns privately. Otherwise, contact the repository owner privately. Never publish secrets or personal information in public issues.

## Safe development

- Do not commit credentials, API keys, tokens, private keys, or private data.
- Use environment variables or a secret manager, and provide examples containing placeholders only.
- Add ecosystem-specific ignore rules, dependency auditing, and automated dependency updates once code and dependencies exist.
- If a secret is accidentally committed, revoke or rotate it; deleting a file does not remove it from Git history.
