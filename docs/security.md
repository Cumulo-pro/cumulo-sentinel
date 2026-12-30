# Security model

> **Current.** Back to the [README](../README.md).

Sentinel gives an AI assistant a view of production infrastructure. This page explains how that access is limited and what the design does not cover. Exact parameters, addresses and configuration are left out on purpose.

## What we protect against

| Risk | Answer |
|---|---|
| The assistant makes a mistake or is misled | It can only read. No function changes anything |
| Somebody finds the service | Every query needs a personal session |
| A password is stolen | A one-time authenticator code is also needed |
| A session is copied | Sessions are short-lived and renewal credentials are single-use |
| A person leaves or loses a phone | Their access is closed at once, without affecting the others |
| Internal addresses reach a third party | They are replaced before the answer leaves Sentinel |

## Read-only by design

Sentinel only sends read requests, to a fixed set of destinations in Prometheus and Grafana. It has no function to run a command, restart a service, edit a dashboard or silence an alert.

This does not depend on instructions given to the assistant. The capability does not exist in the server.

## Checks on the nodes

Some nodes do not publish everything we need to know. On their servers, a small check asks the node and leaves the result in Prometheus, where Sentinel reads it like any other metric.

- Sentinel does not connect to those nodes, and cannot start or change a check.
- When a node asks for a permission, the check uses one that can only read. It stays on that server, and neither Sentinel nor the assistant receives it.

## Identity

- Accounts are personal and by invitation. Nobody can register alone, and invitations expire and work once.
- Signing in needs a password and a code from an authenticator app. Each code works once.
- Sentinel has its own sign-in. It does not depend on an account with a third party.
- Failed attempts are limited by person and by origin, and the error does not say which part was wrong.

## Sessions

- The connection uses OAuth with PKCE, so the assistant never sees the password or the code.
- Access credentials are short-lived and renewed in the background. The operator signs in once and works normally.
- A renewal credential used again later is treated as copied, and the whole session is closed.
- Sessions end after a period without use, and always after a maximum time.
- Session credentials are stored only as hashes.

## Privacy

IP addresses are replaced with stable aliases, also when they are written inside a host name. The same address always has the same alias, so the assistant can follow one server through a conversation without knowing where it is.

Destinations of alert notifications, such as webhooks and tokens, are never included in an answer.

## Traceability

Every call is recorded with the person, the function, its arguments, the outcome and the time it took. Calls are also limited per person.

## Text that comes from the systems

Labels, alert texts and dashboard titles could contain sentences that look like instructions. The assistant is told to treat them as data. That reduces the risk but cannot remove it, so the real barrier is the first one: there is nothing to execute.

## What this does not cover

- **The assistant's provider receives the answers.** Names of nodes and networks, states and figures are part of the conversation. Addresses are not.
- **Read access is still access.** An authorized person can see the state of the whole infrastructure. That is why accounts are few and personal.
- **Sentinel is as reliable as its sources.** If a metric is wrong at its origin, the answer will be wrong too.

## Reporting a problem

If you think you have found a security problem, please contact Cumulo privately through [cumulo.pro](https://cumulo.pro) instead of opening a public issue.
