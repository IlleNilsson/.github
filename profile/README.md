<p align="center"><img src="xmip-logo.png" alt="Xmip" width="360"></p>

<p align="center"><strong>Accountable messaging and integration, under your control.</strong></p>

<p align="center">
  <a href="https://github.com/xmip-io/Xmip/blob/main/doc/getting-started.md">Getting started</a> ·
  <a href="https://github.com/xmip-io/Xmip/blob/main/doc/terminology.md">Terminology</a> ·
  <a href="https://github.com/xmip-io/Xmip/blob/main/doc/architecture/estate-map.md">What is built</a> ·
  <a href="https://github.com/xmip-io/Xmip/blob/main/doc/decision/README.md">Decisions</a> ·
  <a href="https://github.com/xmip-io/Xmip/blob/main/CONTRIBUTING.md">Contributing</a>
</p>

Xmip accepts data, validates what it has accepted, records responsibility for
it, processes it, and attempts every configured delivery. A Message does not
disappear when something goes wrong: its Journey, evidence and outcome remain
available so an operator can see what happened and decide what happens next.

Written in Rust and licensed AGPL-3.0-or-later, Xmip runs on Windows, Linux
and macOS, from one server or edge device to a cluster of your own, and
operates without internet access.

## Why Xmip

| Need | Xmip's answer |
| --- | --- |
| Keep data and operations under your own control | On-premises first and able to run with no network beyond its own; no hosted control plane, and nothing phones home. |
| Know what happened to every accepted Message | Durable Messages, checkpointed Journeys, explicit outcomes and a persistent Audit. |
| Find integration failures without archaeology | One operational model on every surface: the worst scope, its mood and its evidence, so you drill straight to the cause. |
| Connect old, current and specialist systems | Transports, contracts and processing are independent Modules behind a stable C ABI. |
| Change the platform without replacing it | Small capability boundaries, explicit dependencies and one repository per Module. |
| Avoid another opaque integration black box | Open source, recorded architectural decisions and machine-checked rules. |

## Coming from BizTalk

The words are familiar on purpose. Xmip keeps the concepts that worked and
corrects the failure modes its decision records name.

| BizTalk | Xmip |
| --- | --- |
| Receive Port, Receive Location | Receive Port, Receive Location: one transport at one address |
| Send Port, Send Port Group | Send Port with its Send Locations, Send Port Group |
| MessageBox and subscriptions | Messages kept in Xmip Storage, picked up by Subscriptions on their context values |
| Promoted properties | Promoted properties, read by a Promote unit at receive |
| Pipelines and their components | Steps on the Port and the Location: Preparation, Contract, Validate, Promote, Transform |
| Orchestration | Xmip Work Process, designed in BPMN 2.0 and compiled |
| Parties and agreements | Parties: who a sender is on receive, and what Xmip presents on send |
| Tracking | Audit for accountability, retention for the content, a Journey for each delivery |

## What is inside

Xmip is an estate: the root repository,
[xmip-io/Xmip](https://github.com/xmip-io/Xmip), mounts every Module as a git
submodule, and each Module is a repository of its own in this organization.

| Area | Repositories | For example |
| --- | --- | --- |
| Transports | 89 | file, SFTP, FTPS, HTTP, SMB, Kafka, IBM MQ, AMQP, MQTT, mail, SQL databases, OPC UA, Modbus, PROFINET |
| Contracts | 25 | XML Schema, JSON Schema, EDIFACT, X12, HL7 v2, FHIR, Avro, Protobuf, OpenAPI |
| Authentication | 24 | mutual TLS, certificates, SCRAM, SSH keys, NTLM, Kerberos, OAuth 2.0, OpenID Connect |
| Identification | 20 | how a Stream says who sent it: certificate, API key, JWT, IP address, header |
| Message formats | 16 | XML, JSON, CSV, EDIFACT, X12, TRADACOMS, HL7 ER7, UBL, fixed width |
| Authorization | 15 | per Location, Party, role, claim and contract; policy engines such as Cedar and OPA |
| Archive | 11 | file, S3, Azure Blob, Google Cloud Storage, SQL databases, Parquet |
| Paths and routing | 18 | XPath, JSONPath, JSON Pointer, FHIRPath, EDI paths; routes by content, context and Party |

A repository is not a promise that its Module is finished:
[the estate map](https://github.com/xmip-io/Xmip/blob/main/doc/architecture/estate-map.md)
says, capability by capability, what is built and in the assembled service
today, and what is decided and not built yet.

## Operate it from where you are

Every surface reads the same runtime library, so they cannot disagree:

- `xmip`, the command line, with an MCP server for AI assistants;
- a PowerShell module, answering as objects;
- the web operations view, in any standard browser;
- the Desktop operations app, and the same app on Android phones;
- the VS Code extension, which edits and designs a cluster's configuration
  with the runtime's own answers.

## Try it

[Getting started](https://github.com/xmip-io/Xmip/blob/main/doc/getting-started.md)
takes you from a clone to a running node that carries a file in to a file out,
and shows you watching it.

## Status

There is no release yet; `main` evolves continuously, as the
[release model](https://github.com/xmip-io/Xmip/blob/main/doc/governance/release-model.md)
describes. Issues and questions are welcome in
[xmip-io/Xmip](https://github.com/xmip-io/Xmip/issues). Report a security
problem privately, as the
[security policy](https://github.com/xmip-io/.github/blob/main/SECURITY.md)
describes, never in a public issue.
