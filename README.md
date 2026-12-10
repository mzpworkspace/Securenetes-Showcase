<p align="center">
  <img src="docs/logo.svg" alt="Securenetes" width="96" height="96">
</p>

<h1 align="center">Securenetes</h1>

<p align="center">
  <b>Find every bug in your infrastructure, prove it on a mirror, heal it, lock it, and guard it live.</b><br>
  Every finding leads with its solution.
</p>

<p align="center">
  <a href="https://securenetes.storive.in/pay"><img alt="Start free" src="https://img.shields.io/badge/start-free-0b7a65"></a>
  <img alt="plans" src="https://img.shields.io/badge/plans-Free%20%C2%B7%20Starter%20%C2%B7%20Pro%20%C2%B7%20Enterprise-13202f">
  <img alt="one binary" src="https://img.shields.io/badge/one%20Go%20binary-all%20packs-00ADD8">
  <img alt="proprietary" src="https://img.shields.io/badge/licence-proprietary-lightgrey">
</p>

<p align="center">
  <a href="https://securenetes.storive.in/pay">Start free</a> ·
  <a href="#see-it-run">See it run</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#what-it-covers">What it covers</a> ·
  <a href="#plans">Plans</a> ·
  <a href="#get-started">Get started</a> ·
  <a href="SECURITY.md">Report a security issue</a>
</p>

---

## The solution, in one line

Securenetes maps your company, builds an exact **mirror** of it on an isolated network with no way out, attacks
**only the mirror**, heals every bug it proves, applies the same heal to your real systems, locks it so the bug
cannot come back, and then stays on guard to fight attacks while they happen.

It never attacks production.

- **A bug counts only when it is proven.** A scanner's report is a lead. It becomes a bug only when Securenetes
  replays it with its own payload on the mirror and sees its own canary, marker or database answer come back.
- **A heal ships only when it is proven.** The same attack must fail after the heal, and your service must still
  answer exactly as before.
- **One switch.** Securenetes reads what you have and turns on the packs that fit. Nothing to set up by hand.

## See it run

Every picture is a real run on a demo company with nine planted bugs. Nothing is mocked: the keys and the data are
throwaway, and so is the seller on the invoice.

**Three checks, one switch each.** Each runs the whole loop, with a check of up to 15 minutes, 1 hour or 6 hours.

![normal, deep, ultra](docs/screenshots/commands.png)

**`securenetes deep ./infra`.** In this run Securenetes:
- found the bugs, and proved nine of them on the mirror with its own attack;
- healed all nine there with a virtual patch: the same attacks fail through it, and the app's 17 requests answer
  the same as before;
- had a real Kubernetes API server judge the Kubernetes heal;
- had the runtime defences accepted;
- locked the healed rules.

![securenetes deep: the whole loop](docs/screenshots/run-deep.png)

**The report.** It opens with the solution, then shows what each scanner did, round by round: the crawl reaches a
page seven links deep in round 3. Every proven bug comes with its proof and its fix.

![the deep check's report](docs/screenshots/sweep-report.png)

**The virtual patch.** One rule for each proven page, field and kind of bug, written only after it passed on the
mirror.

![the virtual patch](docs/screenshots/heal-patch.png)

**Team dashboard.** Where you stand, the attack graph with the cut that breaks the most paths, every bug with its
solution and whether the mirror proved it, your team, the activity and your invoices.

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

```mermaid
flowchart LR
  A["Map your company<br/>(read-only)"] --> B["Build the mirror<br/>isolated, no way out"]
  B --> C["Attack the mirror<br/>scanners + AI hunters"]
  C --> D{"Proven?<br/>own canary came back"}
  D -- "no" --> L["Stays a lead,<br/>never called a bug"]
  D -- "yes" --> E["Heal on the mirror"]
  E --> F{"Attack again:<br/>fails? service same?"}
  F -- "no" --> E
  F -- "yes" --> G["Apply to your<br/>real systems"]
  G --> H["Lock: the bug<br/>can't come back"]
  H --> I["Guard live:<br/>WAF, runtime, quarantine, respawn"]
  I -. "every new change" .-> A
```

Securenetes always does two jobs together:

1. **Bind the bugs.** Heal, apply and lock, with a gate on every new change so a fixed bug cannot return.
2. **Fight live.** It writes the live defence that fights an attack while it happens: WAF at the edge, runtime
   enforcement and quarantine, and respawning a compromised workload. Containment that only blocks runs on its
   own. Anything destructive waits for your approval.

### Three checks

| Check | Time budget | What it adds |
|---|---|---|
| **Normal** | up to 15 min | Code, secrets, configuration and exposure checks, plus a daily rotating pool of extra scanners |
| **Deep** | up to 1 hour | Crawls every app on the mirror and fuzzes every request it finds, query and form fields alike |
| **Ultra** | up to 6 hours | The deepest crawl, the most aggressive fuzzing and every port checked |

Each check runs many scanners one after another inside its budget, and keeps going round by round, attacking only
what is new, until a round finds nothing new.

### AI hunters

On paid plans, AI attackers work in parallel on the mirror, each on its own: access, privilege, files and services.
Securenetes re-runs every claim they make and counts it only if its planted canary shows. Confirmed attacks are
healed, attacked again, and replayed on every later run. The AI runs on Securenetes's side, inside your plan's
monthly AI budget: you never bring a model key, and when the budget is used up it stops rather than switching to a
weaker model.

## What it covers

| Area | What it does today |
|---|---|
| **Kubernetes** | Rules covering the OWASP Kubernetes Top 10 and databases, the attack graph and the fewest fixes that cut every path, heals judged by a real API server |
| **CI/CD** | GitHub Actions, GitLab CI, Jenkins, Azure Pipelines, Bitbucket Pipelines and Drone, with safe fixes |
| **Code and dependencies** | npm, composer, pip, poetry and pipenv; safe same-major upgrades; secrets and code scanning |
| **Web apps** | Crawled on the mirror, every request fuzzed round after round; bugs proven by its own attack; a virtual patch proven before it ships |
| **Linux hosts and their network** | Read-only snapshot (no hashes or keys); a same-OS mirror with the same subnets; heals run inside it and are checked again |
| **AWS** | Read-only account snapshot (no secrets); configuration heals proven on an AWS API twin first |
| **Attack knowledge** | Over 130 red-team tools mapped to MITRE ATT&CK, each with a layered heal plan; the catalog grows every day |
| **Live defence** | Runtime enforcement, quarantine, WAF and respawn plans, accepted by a real Kubernetes API server before they ship |

**Honest about the rest.** GCP, Azure, Active Directory, Windows hosts and IoT are not covered yet. A live
Kubernetes cluster, a live AWS account and the live defence on a running cluster have not yet been tested end to
end. Anything Securenetes cannot read yet is shown as **collector needed**, never as covered.

## For AI agents (MCP)

Securenetes speaks the Model Context Protocol, so an AI coding agent can run it: ask your agent to *do a Securenetes
scan* and it gets the bugs with their solutions, the heal plan and the mirror proof. MCP access is **free and
limited**, with nothing to buy. No MCP tool changes real files or live systems: the agent hands you the command to
apply. The guard that stays on inside your company comes with a plan.

## Plans

| Plan | India (GST included) | Everywhere else |
|---|---|---|
| **Free** | ₹0 | $0 |
| **Starter** | ₹4,999 / month | $59 / month |
| **Pro** | ₹10,999 / month | $129 / month |
| **Enterprise** | ₹29,999 / month | $349 / month |

**Free** runs the whole loop on your own machine: every bug in detail, the heal, the mirror proof and the report.
It is never metered and needs no card.

**A paid plan** keeps Securenetes on guard inside your company for as long as you are subscribed:
- the lock and the gate on every change;
- live defence and fight-back;
- the AI hunters, with a monthly AI budget included;
- the team dashboard with more seats and longer history;
- the Mirror Proof Certificate, the one gift with every plan.

Plans differ in how much they cover. Yearly billing is 20% off. Every payment gets a GST tax invoice.

## Get started

1. Get your company key at **[securenetes.storive.in/pay](https://securenetes.storive.in/pay)**. A Free key needs
   only your company name and work email.
2. Sign in with the key on your machine:
   ```bash
   securenetes license login
   ```
3. Run the whole loop on your infrastructure folder:
   ```bash
   securenetes deep ./infra
   ```
4. On a paid plan, switch on the guard so Securenetes stays on watch:
   ```bash
   securenetes guard on .
   ```

## Who built it

Securenetes is designed and built by **Mhdali Palsaniya**, founder of **[Ideolect](https://www.storive.in)**,
an independent developer from India, on his own.

## About this repository

This repository shows what Securenetes does. The product's source code, rules and catalogs are private.
To report a security issue, see [SECURITY.md](SECURITY.md).

© 2026 Ruwad Enterprises. All rights reserved. See [LICENSE](LICENSE).
"Kubernetes" is a registered trademark of The Linux Foundation. Securenetes is not affiliated with or endorsed by
The Linux Foundation or the CNCF.
