# Attendance

Attendance records who was expected at an activity, who was present and which findings are verified: registers, invitations and responses, presence observations, adjudication, correction and authorised disclosure, with or without an events or booking system.

This repository contains the public contract and declarations only, without implementation or release.

> **AI-driven development.** This repository is part of Nuxt Layers, an experimental initiative in which AI does the principal architecture, development, testing, security assessment and documentation, under human direction. The project owner decides requirements, governance, acceptance and releases. Every contribution meets the same standards, whatever its origin; the method is the *Development protocol* entry in [Resources](RESOURCES.md).

## What the contract provides

- Activity registers, participant rosters, invitations and responses.
- Check-in, check-out and other presence observations with provenance.
- Computed, versioned findings that distinguish absence from unknown, with disputes and corrections.
- Participants without full application accounts (specified, not yet activatable).
- Exports, imports, summaries and committed events.
- A framework-independent TypeScript service, with an optional Nuxt layer for HTTP routes and screens.

It does not reserve places, admit learners, decide completion or calculate worked time.

## Using it

A host composes the service once, supplying its database pool and providers for identity, access, time, activity facts, configuration, policy, audit and privacy; guest access, delivery, external evidence and controlled entry need further providers. See [Install](CONTRACT.md#install) and [Host passes](CONTRACT.md#host-passes). Consumers and test doubles need only the [public contract](CONTRACT.md).

## Documents

- [Public contract](CONTRACT.md)
- [Capability declaration](capability.json), [infrastructure requirements](infrastructure-requirements.json) and [toolchain](toolchain.json)
- [Contributing](CONTRIBUTING.md), [agent instructions](AGENTS.md), [changelog](CHANGELOG.md) and [resources](RESOURCES.md)
- [Licence](LICENSE)
