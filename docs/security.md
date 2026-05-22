# Security And Publication Notes

This repository should remain safe to publish.

## Do Not Commit

- API keys, tokens, passwords, cookies, or access tokens.
- `.env` files or local credential files.
- Local memory files or private user profiles.
- Temporary build outputs such as `.aux`, `.log`, `.toc`, generated PDFs, or packaged reports.
- Third-party installed skills unless their license and redistribution boundary are clear.
- Course templates, logos, papers, or vendor materials unless publication rights are confirmed.

## Environment Variables

If a skill needs an external service, read credentials from environment variables:

```text
SERVICE_API_KEY
SERVICE_SECRET_KEY
```

Do not provide real default credentials in source code. If a default is needed, use an empty string and fail with a clear setup message.

## History Hygiene

If a credential is committed by accident:

1. Make the repository private immediately.
2. Revoke or rotate the credential at the provider.
3. Remove the credential from the current tree.
4. Rewrite public history or force-push a clean root commit.
5. Reopen the repository only after checking the cleaned tree.
