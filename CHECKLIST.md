# Production Readiness Checklist

Work through it top to bottom before launch. Tick an item only when you can show the evidence. If an item doesn't apply, mark it `N/A` and write one line on why.

## 1. Auth & Access Control

- [ ] Every non-public page and API endpoint checks authentication on the server, not only in the UI.
- [ ] Authorization is checked per request and per record: a user can only read or change data they own or are allowed to see, and changing an ID in a URL or request body doesn't expose someone else's record.
- [ ] Roles and permissions are defined in one place and enforced on the server.
- [ ] Admin features sit behind a separate role, and every admin account uses multi-factor authentication (MFA).
- [ ] Passwords are hashed with a slow, salted algorithm (Argon2, bcrypt or scrypt), or sign-in is handled by a proven identity provider.
- [ ] Sessions and tokens expire, can be revoked, and are invalidated on sign-out and on password change.
- [ ] Session cookies are `HttpOnly`, `Secure` and `SameSite`.
- [ ] Sign-in, sign-up, password reset and one-time code endpoints are rate limited and don't reveal whether an account exists.
- [ ] Password reset and email verification links are single-use and expire quickly.
- [ ] Default, demo and test accounts are removed or disabled in production.
- [ ] Team access to production systems (cloud console, database, hosting, DNS, CI) uses individual accounts with MFA, follows least privilege, and is reviewed when someone leaves.
- [ ] OAuth apps and third-party API keys request only the scopes they need.

## 2. Secrets & Environment Config

- [ ] No secrets in the repository or its history: API keys, database URLs, private keys, tokens. A secret scanner runs in CI.
- [ ] Secrets live in the hosting platform's secret store or environment settings, never in committed `.env` files.
- [ ] Every secret that was ever committed, pasted into a chat or shared in a screenshot has been rotated.
- [ ] Development, staging and production use separate credentials, databases and third-party accounts.
- [ ] Client-side code contains only keys that are designed to be public, and those keys are restricted by domain, origin or access policy.
- [ ] The app refuses to start when a required environment variable is missing, instead of failing later at runtime.
- [ ] Debug modes, verbose error pages and development-only tools are off in production.
- [ ] An `.env.example` file with placeholder values documents every variable the app needs.
- [ ] You know who can read each production secret and how to rotate it without downtime.

## 3. Database & Backups

- [ ] Automated backups run at least daily, with point-in-time recovery where the database supports it.
- [ ] A full restore has been tested into a separate environment, and you know how long it takes.
- [ ] Backups are encrypted and stored outside the primary database's account or region.
- [ ] If the app relies on row-level security (RLS), it is enabled on every table that holds user data, and the policies are tested as the owner, as another user and as an anonymous visitor.
- [ ] Admin or service-role database credentials are used only on the server and never shipped to a browser or mobile app.
- [ ] Every schema change is a versioned migration committed to the repository. Nobody edits the production schema by hand.
- [ ] Migrations are tested against a realistic copy of production before they run there, and destructive ones have a written rollback plan.
- [ ] All queries are parameterised. No SQL is built by concatenating user input.
- [ ] The queries behind the main screens have indexes, and slow-query logging is on.
- [ ] Connection limits and pooling are configured for the expected concurrency, especially on serverless platforms.
- [ ] Personal and sensitive data is identified, kept to the minimum needed, encrypted in transit and at rest, and has written retention and deletion rules.
- [ ] Production data is never copied into development or test environments without masking.

## 4. Rate Limiting & Abuse Protection

- [ ] Public endpoints have per-IP and per-user rate limits, with stricter limits on sign-in, sign-up, one-time codes, email, SMS and search.
- [ ] Anything that costs money per call (AI model requests, SMS, email, maps, payments) has per-user quotas, and spending alerts are set with each provider.
- [ ] Forms likely to attract spam have bot protection: a honeypot field, a CAPTCHA or the platform's bot filtering.
- [ ] Request bodies, uploads and file types are limited and validated on the server, and uploads are stored outside the web root or served from a separate domain.
- [ ] All input is validated on the server against a schema, and output is encoded to prevent cross-site scripting (XSS).
- [ ] List endpoints enforce a maximum page size, so one request can't dump a whole table.
- [ ] CORS allows only the origins that need access.
- [ ] Incoming webhooks verify their signatures and reject replayed events.
- [ ] AI features treat model output and retrieved content as untrusted input, guard tool calls against prompt injection, and send user data to a model provider only where the terms allow it.
- [ ] A CDN or web application firewall with DDoS protection sits in front of the app if it is a likely target.

## 5. Error Monitoring & Logging

- [ ] An error tracker captures unhandled exceptions in the frontend and the backend, tagged with the release version.
- [ ] Alerts for error spikes, failed jobs and downtime go to a channel someone actually watches.
- [ ] Logs are structured, collected in one place and kept long enough to investigate an incident.
- [ ] Logs never contain passwords, tokens, full card numbers or personal data you don't need.
- [ ] Each request carries an ID that appears in the logs of every service it touches.
- [ ] Background jobs, queues and scheduled tasks report failures, not only successes.
- [ ] An audit log records security-relevant actions: sign-ins, permission changes, data exports and admin actions.
- [ ] Users see a friendly error page. Stack traces and internal messages never reach the browser in production.

## 6. CI/CD & Rollbacks

- [ ] Every change reaches production through version control and an automated pipeline. Nobody deploys from a laptop.
- [ ] CI runs on every pull request: build, type checks, lint, tests and a secret scan.
- [ ] The main branch is protected: merging needs a pull request with passing checks.
- [ ] Builds are reproducible: dependencies are pinned with a lockfile, and nothing depends on one machine's local state.
- [ ] Dependencies are scanned for known vulnerabilities, and someone owns keeping them updated.
- [ ] A staging or preview environment is close enough to production to catch configuration mistakes.
- [ ] Rollback is documented and tested: the previous version can be redeployed in minutes.
- [ ] Database migrations stay compatible with the previous release, so rolling the app back doesn't break against the new schema.
- [ ] Risky features ship behind flags that can be switched off without a deploy.
- [ ] Each deploy records what changed, who shipped it and when.

## 7. DNS/SSL & Security Headers

- [ ] HTTPS everywhere: HTTP redirects to HTTPS, and certificates renew automatically.
- [ ] Domain registrar and DNS accounts use MFA, the domains auto-renew on a valid payment method, and someone tracks the expiry dates.
- [ ] DNS records are documented, and no record points at a deleted service that someone else could claim (subdomain takeover).
- [ ] Every domain that sends email has SPF, DKIM and DMARC records.
- [ ] `Strict-Transport-Security` is set, starting with a short `max-age` and raising it once HTTPS is stable everywhere.
- [ ] A `Content-Security-Policy` is in place, in report-only mode at first if needed, and tightened over time.
- [ ] `X-Content-Type-Options: nosniff`, a `Referrer-Policy` and a `Permissions-Policy` are set.
- [ ] Clickjacking is blocked with `frame-ancestors` in the CSP or with `X-Frame-Options`.
- [ ] Directory listing is off, and source maps, `.git`, `.env` and backup files can't be downloaded from the public site.
- [ ] Headers are checked against the live site, not only in configuration.

## 8. Post-Launch Health Checks

- [ ] Uptime monitoring checks the home page and at least one critical user flow from outside your own network.
- [ ] A health-check endpoint reports the state of the app and its dependencies: database, queues and third-party APIs.
- [ ] Page performance (Core Web Vitals) and API latency are measured, with a baseline recorded at launch.
- [ ] Someone is on call for the first weeks after launch, and the escalation path is written down.
- [ ] A short runbook covers the common incidents: site down, database full, third-party outage, leaked key.
- [ ] Simple targets for uptime and response time are agreed, so you know when something is bad enough to act on.
- [ ] Costs are reviewed weekly at first: hosting, database, AI usage, SMS and email, bandwidth.
- [ ] Backup restores are re-tested on a schedule, not just once before launch.
- [ ] Analytics, cookies and consent meet the privacy rules for the regions your users are in.
- [ ] A post-launch review is booked: what broke, what was noisy, and what to fix next.
