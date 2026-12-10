# Securenetes

**Find every hole in your infrastructure, prove it on a mirror of your systems, heal it, lock it, and fight attacks
while they happen.** Every finding leads with its solution.

Securenetes attacks a **mirror**: a duplicate of your systems on an isolated network with no way out. It never
attacks production. A hole counts as proven only when Securenetes's own attack works on the mirror. A heal ships only
when the same attack fails after it and your service still answers as before. Then the same fix is applied to the real
systems and locked, so a later change cannot bring the hole back.

[Start free](https://securenetes.storive.in/pay) · [Plans](#plans) · [See it run](#see-it-run) ·
[What it covers](#what-it-covers) · [Report a security issue](SECURITY.md)

## See it run

Every picture is a real run on a demo company with nine planted holes. Nothing is mocked: the keys and the data are
throwaway, and so is the seller on the invoice.

**Three checks, one switch each.** Each runs the whole loop with a check of 15 minutes, 1 hour or 6 hours.

![normal, deep, ultra](docs/screenshots/commands.png)

**`securenetes deep ./infra`.** What this run did:
- found the holes, and proved nine of them on the mirror with its own attack;
- healed all nine there with a virtual patch: the same attacks fail through it, and the app's 17 requests answer the same as before;
- had a real Kubernetes API server judge the Kubernetes heal;
- had the runtime defences accepted;
- locked the healed rules.

![securenetes deep: the whole loop](docs/screenshots/run-deep.png)

**The report.** It opens with the solution. It then shows what each scanner did, round by round: the crawl reaches a
page seven links deep in round 3. Every proven hole comes with its proof and its fix.

![the deep check's report](docs/screenshots/sweep-report.png)

**The virtual patch.** It has one rule for each proven page, field and kind of hole. It is written only after it has
passed on the mirror.

![the virtual patch](docs/screenshots/heal-patch.png)

**Team dashboard.** It shows:
- where you stand;
- the attack graph, with the cut that breaks the most paths;
- every bug with its solution, and whether the mirror proved it;
- your team, what happened and when, and your invoices.

| | |
|---|---|
| ![overview](docs/screenshots/app-overview.png) | ![attack graph](docs/screenshots/app-graph.png) |
| ![bugs](docs/screenshots/app-bugs.png) | ![team](docs/screenshots/app-team.png) |
| ![activity](docs/screenshots/app-activity.png) | ![invoices](docs/screenshots/app-invoices.png) |

**Plans, a GST tax invoice for every payment, and the Mirror Proof Certificate.** The certificate is public and
signed, and anyone can check it offline.

| | | |
|---|---|---|
| ![pay](docs/screenshots/pay.png) | ![GST invoice](docs/screenshots/invoice.png) | ![certificate](docs/screenshots/certificate.png) |

## How it works

```
map your systems ──> build the mirror ──> attack the mirror ──> heal ──> attack again ──> apply ──> lock ──> keep guard
                     (isolated, no way out)   (proof = its own      (must fail, service must
                                               canary comes back)    still answer the same)
```

- **One switch.** It reads what you have (Kubernetes, CI/CD, code and dependencies, hosts and their network, cloud,
  web apps) and turns on what fits. You do not set anything up by hand.
- **Proof, not guesses.** A scanner's report is a lead. A lead becomes a hole only when Securenetes replays it with its
  own payload on the mirror and sees its own canary, marker or database answer come back.
- **Heal you can trust.** Every heal is judged on the mirror by the same attack and by your service's own requests,
  before anything touches the real systems.
- **Two jobs, always both.** It binds the holes (heal and lock), and it writes the live defence that fights an
  attack while it happens: WAF on the edge, runtime enforcement and quarantine, respawning a compromised workload.
  Containment that only blocks runs on its own. Anything destructive waits for your approval.

## What it covers

| Area | What it does today |
|---|---|
| Kubernetes | Rules covering the OWASP Kubernetes Top 10 and databases, the attack graph and the fewest fixes that cut every path, heals judged by a real API server |
| CI/CD | GitHub Actions, GitLab CI, Jenkins, Azure Pipelines, Bitbucket Pipelines, Drone; safe fixes |
| Code and dependencies | npm, composer, pip, poetry, pipenv; safe same-major upgrades; secrets and code scanning |
| Web apps | Crawled on the mirror, every request fuzzed (query and form fields), round after round until nothing new turns up; holes proven by its own attack; a virtual patch proven before it ships |
| Linux hosts and their network | Read-only snapshot (no hashes or keys); a same-OS mirror with the same subnets; heals run inside it and are checked again |
| AWS | Read-only account snapshot (no secrets); config-level heals proven in an AWS API twin |
| Attack knowledge | Over a hundred red-team tools mapped to ATT&CK, each with a layered heal plan; the knowledge grows every day |
| Live defence | Runtime enforcement, quarantine, WAF and respawn plans, accepted by a real Kubernetes API server before they ship |

**Honest about the rest.** These are not covered yet: GCP, Azure, Active Directory and Windows hosts. A live
Kubernetes cluster, a live AWS account and the live defence on a running cluster have not yet been tested end to end. Anything Securenetes cannot read yet is
shown as **collector needed**, never as covered.

## Plans

| Plan | Price (GST included) |
|---|---|
| **Free** | The whole loop once, on your own machine: every hole in detail, heal, mirror proof, apply, report. Never metered. |
| **Starter** | ₹4,999 / month |
| **Pro** | ₹10,999 / month |
| **Enterprise** | ₹29,999 / month |

Yearly billing is 20% off. A plan keeps Securenetes on guard inside your company for as long as you are subscribed:
- the lock and the gate on every change;
- live defence and fight-back;
- the Mirror Proof Certificate.

Plans differ only in how much they cover. Every payment gets a GST tax invoice. Pay by UPI or PayPal (USD).

**[Get your company key](https://securenetes.storive.in/pay)**: a Free key needs no card.

## About this repository

This repository shows what Securenetes does. The product's source code, rules and catalogs are private.
To report a security issue, see [SECURITY.md](SECURITY.md).

© 2026 Ruwad Enterprises. All rights reserved. See [LICENSE](LICENSE).
