# Prototype to Production Checklist

A practical checklist and pull request template for taking an AI-built or MVP prototype to production.

A prototype proves an idea. A production system has to survive real users, real data and the occasional attacker. The gap between the two is nearly always the same short list: who can reach what, where the secrets live, whether the data can be restored, what happens under abuse, how you find out something broke, and how you undo a bad deploy. This repository turns that list into checkboxes you can work through before launch and keep honest afterwards.

## What's inside

| File | What it's for |
| --- | --- |
| [`CHECKLIST.md`](CHECKLIST.md) | The full pre-launch checklist, in eight sections. |
| [`.github/pull_request_template.md`](.github/pull_request_template.md) | A short production readiness checklist that GitHub adds to every new pull request. |

## Quick start

**Before a launch**

1. Copy `CHECKLIST.md` into your repository, for example as `docs/production-checklist.md`.
2. Go through it with the people who own the code and the infrastructure. Tick an item only when you can point to the evidence: a config file, a dashboard, a passing test, a restore you actually ran.
3. Write down anything you decide not to do, and why. A conscious "not yet" is fine. A silent gap is not.

**On every pull request**

1. Copy `.github/pull_request_template.md` to the same path in your repository.
2. GitHub now pre-fills it in the description of each new pull request. Delete the lines that don't apply to the change.

## The eight sections

1. Auth & Access Control
2. Secrets & Environment Config
3. Database & Backups
4. Rate Limiting & Abuse Protection
5. Error Monitoring & Logging
6. CI/CD & Rollbacks
7. DNS/SSL & Security Headers
8. Post-Launch Health Checks

## Who it's for

Teams that built fast, with AI coding tools, a no-code platform or a weekend hackathon, and now have users, payments or sensitive data depending on the result. The checklist is stack-agnostic: each item describes an outcome to reach, not a vendor to buy.

## Contributing

Suggestions are welcome. Open an issue or a pull request with the item you would add or change, and one sentence on why it matters in production.

## License

[MIT](LICENSE)

---

Maintained by [Techveus](https://techveus.com) — taking prototypes to production and keeping them running.
