# Deployment Checklist

Before deploying to production, ensure the following steps are completed:

1. Rotate secrets and tokens
   - Revoke any Supabase personal access tokens used during setup.
   - Rotate service_role keys, database passwords, and any API keys in .env.
   - Confirm no tokens are stored in docs or commit history. Use docs/SECRETS_REPORT.md to locate matches.

2. Verify DB migrations
   - Run `npm exec --yes supabase -- migration list --linked` and ensure local migration versions match remote.
   - Run a dry-run: `npm exec --yes supabase -- db push --linked --dry-run` and confirm no unexpected changes.

3. CI and platform checks
   - Ensure GitHub Actions/CI runs `npx tsc --noEmit`, `npm run lint`, `npm test`, and `npm run build`.
   - Ensure CI runs on ubuntu-latest (Linux) so native optionalDeps install correctly.

4. Dependency and security checks
   - Run `npm audit` and address high/critical issues.
   - Run `npm audit fix` where safe, re-run tests and build.

5. Smoke tests and health checks
   - Start the app in a staging environment and run basic smoke endpoints (/, /results, /admin if available).
   - Verify migrations are applied and the app can connect to the production Supabase instance with limited privileges.

6. Final steps
   - Take a final backup/snapshot of the production DB before any migration that modifies schema.
   - Deploy with a reversible deployment (blue/green or canary) where possible.
   - Monitor logs and alerts for errors after deployment.

MD