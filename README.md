<div align="center">

<img src="assets/banner.png" alt="Cumulo Sentinel: blockchain infrastructure intelligence, by Cumulo. The operator asks if everything is fine and Sentinel confirms that validators are signing, RPC nodes are synced and no alerts are firing" width="100%">

![Protocol](https://img.shields.io/badge/protocol-MCP-FFA500?labelColor=321A0C)
![Sources](https://img.shields.io/badge/sources-Prometheus%20%2B%20Grafana-606C37?labelColor=321A0C)
![Access](https://img.shields.io/badge/access-read--only-606C37?labelColor=321A0C)
![Status](https://img.shields.io/badge/status-in%20production-A86A24?labelColor=321A0C)

**[What it answers](#-what-it-answers)** &nbsp;·&nbsp; **[Example conversations](docs/examples.md)** &nbsp;·&nbsp; **[Security model](docs/security.md)** &nbsp;·&nbsp; **[Limitations](#%EF%B8%8F-limitations)**

</div>

**Blockchain infrastructure intelligence.** One way to monitor very different architectures, and to ask how they are doing.

Cumulo Sentinel is an MCP server, designed and built by Cumulo, that gives an AI assistant secure, read-only access to the monitoring of our validators, RPC nodes, IBC relayer, signers and servers. It runs in production on our own infrastructure.

It is not a chatbot placed on top of a dashboard. Sentinel understands what a healthy node looks like in each architecture, joins data from several sources before the assistant sees it, and says "unknown" when a measurement is missing.

> This repository documents what Sentinel does and the principles behind it. The source code is private.

---

## 🧩 One view for a mixed infrastructure

Cumulo runs networks with very different architectures, and the services around them. Each one has its own software, its own metrics and its own idea of what "healthy" means:

| Architecture or service | Being up is not enough. It also has to... |
|---|---|
| BFT chains with validator signatures | sign blocks |
| Proof of stake with a separate finality vote | vote on finality and keep up with it |
| Zero-knowledge rollups with staking | attest on time |
| Confirmation layers for rollups | vote in consensus |
| Chains that publish few metrics | keep receiving blocks and keep their peers |
| RPC, archive and snapshot nodes | stay synced with the network |
| IBC relayers | deliver packets, and have funds to pay for them |
| Distributed signers | have enough co-signers available |

Without a common layer, every architecture means another dashboard, other metric names and another set of habits. Sentinel makes the monitoring homogeneous: **the same questions, the same vocabulary and the same criteria for the whole infrastructure**.

Whatever the architecture, every monitored node, relayer and group of signers ends in one of four states:

| State | Meaning |
|---|---|
| 🟢 **Healthy** | It meets every criterion that can be measured |
| 🟡 **Degraded** | It works, with an anomaly |
| 🔴 **Critical** | Signing or an essential service is affected, and somebody has to look at it |
| ⚪ **Unknown** | There is not enough information to say, and Sentinel explains why |

**Healthy means that every available check passes.** It does not mean that every possible aspect of the service has been verified. Each node also shows its coverage, and it should be read together with the state.

A state never comes alone. It carries its reason, the measured value and the limit it was compared with. That knowledge is in the server, not in the prompt, so the verdict does not depend on how well the assistant knows each piece of software.

---

## 🧠 An intelligent layer, open to other AI tools

A dashboard shows data and leaves the interpretation to the reader. With Sentinel, the operator asks a question, and the assistant relates nodes, servers, alerts and history to answer it.

Sentinel uses the [Model Context Protocol](https://modelcontextprotocol.io), an open standard, so it does not have to work alone. An assistant can use it together with other AI tools in the same conversation. For example, Sentinel sees an RPC node from the inside, and [check_d](https://github.com/Cumulo-pro/check_d), our public endpoint checker, sees it from the outside and from several regions. Today we use Sentinel with Claude.

What this brings to our daily operation:

| | |
|---|---|
| **Monitoring** | One question covers what used to need several dashboards. The full report shows only what is wrong or has changed |
| **Planning** | Disk growth by node, disks on course to fill up and the load of each server help us decide before it is urgent |
| **Versatility** | Detecting, measuring and interpreting are different steps. A new node of a known architecture is interpreted as soon as it is measured. Any other service with metrics can be consulted at once, but has no state of its own until we add its criteria |
| **Security** | Operators can check the state of the infrastructure without opening a session on any server. Every query is personal, read-only and logged |

---

## 💬 What it answers

| Area | Questions it can answer |
|---|---|
| **Consensus** | Are all validators signing or voting? How many blocks were missed in the last day? Did any attestation fail? |
| **Synchronization** | Is any node behind, stuck or without peers? |
| **Relayers and signers** | Is the IBC relayer sending, are packets waiting, and does it have funds? Do the signers have enough co-signers? |
| **Disk by node** | How much does each node use, how much has it grown, and which disks are on course to fill up? |
| **Servers** | Which servers are short of CPU, memory or disk? Has any restarted? Is a service not running? |
| **Alerts** | What is firing now in Prometheus and Grafana? Is any alert rule paused, failing or without data? |
| **History** | How has this metric moved over the last hours, days or weeks? |
| **Coverage** | What is checked on each node, and what is not? |
| **Full report** | What is wrong, and what has changed, across the whole infrastructure? |

A short example, with fictional data:

> **Operator:** Is everything fine with the validators?
>
> **Assistant:** Eleven of the twelve validators are healthy. `validator-c` is **critical**: it answers and is synced, but it is not signing. Its backup on `server-07` is healthy.
>
> I cannot confirm the state of `bridge-a`: it publishes no metrics, so I only know its disk use. Data from 09:42 UTC.

More in **[Example conversations](docs/examples.md)**: a morning report, a node that falls behind, data that is missing, a request that Sentinel cannot carry out and a problem that spreads through a server.

---

## 🌐 How it fits together

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/overview-dark.png">
  <img src="assets/overview-light.png" alt="The operator asks an AI assistant. The assistant calls Sentinel over MCP. Sentinel checks identity, limits and logs the call, reads Prometheus and Grafana, and hides addresses before answering" width="100%">
</picture>

1. The operator asks in plain language, from any computer.
2. The assistant calls Sentinel over MCP.
3. Sentinel checks who is asking, reads the monitoring systems and joins the results.
4. Addresses are hidden before the answer leaves Sentinel.

The assistant never connects to a server, to a node, or directly to Prometheus or Grafana.

---

## 🛠️ Engineering principles

**Unknown is never healthy.** If a data source does not answer, Sentinel returns an error, not an empty list that looks like good news. If a node does not publish a figure, that field is left out and the assistant is told to call it unknown. A missing signal is not treated as a failure either.

**A node that stops does not vanish.** In many monitoring systems, a node that goes silent drops out of the query. In Sentinel it stays in the report as a problem, unless we have marked it as retired.

**Severity depends on the role.** The same symptom does not weigh the same everywhere. A validator that stops is critical. An RPC node or a backup that stops is degraded, because signing continues.

**Healthy says how much was checked.** Each node shows its coverage: what is watched and what its software does not publish. A node with gaps never looks the same as one without them.

**Facts and hypotheses are kept apart.** The assistant is instructed to present figures as facts, to call any cause a hypothesis, and to say what would confirm it.

**No false alarms from our own setup.** A node that was added minutes ago is not reported as stuck. A node measured twice is counted once.

**The server does the arithmetic.** Sentinel joins and filters the data, and the assistant receives conclusions with their figures. Answers are more consistent and use fewer tokens.

**On demand.** The full report runs when somebody asks for it. It lists what is wrong or has changed, and only counts the rest.

**Every figure can be traced.** The origin of a result is part of the answer:

| What | How it is shown |
|---|---|
| **When** | Every answer carries the time of the check |
| **Period** | Counts and forecasts say how many hours or days they cover |
| **Criterion** | Every reason gives the measured value and the limit applied |
| **Source** | Alerts are identified as coming from Prometheus or Grafana. Direct queries return their PromQL, ready to be repeated |
| **Age** | A signal that stops arriving becomes unknown, and an old disk measurement is marked as old |

---

## 🔐 Security

Connecting an AI assistant to production monitoring needs a stricter design than a dashboard does. In short:

| | |
|---|---|
| **Read-only by design** | No function can change a server, a node or an alert |
| **Named people** | Individual accounts by invitation, with password and authenticator code. No shared keys |
| **Revocable** | Access can be withdrawn from one person at once, without affecting the others |
| **Traceable** | Every query is logged with who made it, what was asked and the outcome |
| **Private addresses** | IP addresses are replaced with stable aliases before the assistant sees them |
| **Contained** | If the assistant is misled, there is still nothing it can change through Sentinel |

The full reasoning, including what this does not protect against, is in the **[Security model](docs/security.md)**.

---

## 🧪 Tests

Automated tests cover the sign-in, the monitoring logic and the privacy of the answers. Among other things, they check that:

- every function is read-only and hides addresses;
- a reused or copied session credential is refused;
- each criterion gives the expected state, and a missing signal gives unknown;
- guessing passwords is blocked, also when attempts run in parallel or come from many addresses;
- revoking a person takes effect at once and only on that person;
- a failed data source is reported as an error, never as an empty answer.

---

## ⚠️ Limitations

- **It does not act.** Sentinel explains what is happening. Restarts, upgrades and any other change are made by a person.
- **It does not replace alerts.** Grafana sends them. Sentinel reads them and gives them context.
- **The depth is not the same everywhere.** Some architectures publish less than others. Sentinel shows that difference as coverage instead of hiding it.
- **It knows what is measured.** Some nodes publish no metrics. Sentinel then knows only how much disk they use, and says so.
- **It sees the network through our own nodes.** Sentinel reports what our infrastructure measures. It is not an external view of each network.
- **The assistant writes the final text.** Sentinel controls the data, not the wording. That is why figures come with their time and can be checked.

---

## 📚 Documentation

| Document | Content |
|---|---|
| [Example conversations](docs/examples.md) | Six realistic conversations with fictional data |
| [Security model](docs/security.md) | Principles, controls and what they do not cover |

---

## 💬 Feedback

Questions from networks, foundations, delegators and other operators are welcome. Please open an issue in this repository.

<sub>© Cumulo. Documentation published for information. No license is granted to the software, which is private.</sub>

<div align="center">

Built and operated by **[Cumulo](https://cumulo.pro)**

</div>
