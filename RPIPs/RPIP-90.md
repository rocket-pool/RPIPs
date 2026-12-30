---
rpip: 90
title: Reduce Protocol Upgrade Delay
description: Temporarily lower the protocol upgrade delay to 1 day to give more time for the PQAI upgrade.
author: knoshua (@knoshua)
discussions-to: <TBD>
status: Draft
type: Protocol
category: Core
created: 2026-12-30
requires: 33, 60
---

## Abstract

This RPIP documents and explains on-chain pDAO proposal #15, which lowers the protocol upgrade delay parameter (`upgrade.delay` in `rocketDAOProtocolSettingsSecurity`, introduced as `upgrade_delay` in [RPIP-60](RPIP-60.md)) from `7 days` to `1 day` (`86400` seconds), the lowest value allowed by its existing contract guardrail.
The lowered delay grants Rocket Pool additional time to develop and audit the PQAI (post-quantum and post-AI) protocol upgrade, which is more challenging due to the accelerated Ethereum consensus-layer timeline proposed on ACDE #252.

Once deployed, `upgrade.delay` is intended to be restored to `7 days` via a follow-up on-chain pDAO proposal or directly by the upgrade.

## Motivation

At ACDE #252 on December 29, 2026, Ethereum core developers adopted a new default fork order that pulls the consensus-layer PQAI migration ahead of the Bogotá frame-transactions fork.
Under the updated plan, EIP-8483 (post-quantum validator key registration) moves out of Bogotá into a small execution-layer companion fork shipping with Heze, followed directly by Izar (post-quantum consensus with `leanXMSS`).
The tentative fastest-case timeline presented on the call targets Heze on mainnet around January 27, 2027, and Izar in a window of late January to early February 2027 (with exact dates still TBD, depending on audits and staker readiness).
Unregistered validators are expected to be exited at Izar rather than permitted late registration.

To prepare for Heze and Izar, Rocket Pool needs to develop, audit, and deploy a PQAI-ready protocol upgrade so validators can register post-quantum keys through their withdrawal-credential contracts and remain compatible with post-Izar consensus changes.
Under the current setting, deploying a contract upgrade through the oDAO requires at least 1 week of oDAO voting delay (`proposal.vote.delay.time`) plus `7 days` of `upgrade.delay` before execution.
Lowering `upgrade.delay` to `1 day` frees up 6 days that can instead be spent on implementation, testing, and auditing.
A separate oDAO vote may lower the oDAO voting delay, which could buy up to ~7 additional days.

The on-chain pDAO parameter change vote ([RPIP-33](RPIP-33.md)) takes 3 weeks to complete (1 week of vote delay followed by two 1-week voting phases).
Because proposal #15 was created on December 29, 2026 at 19:49:35 UTC, it cannot execute until January 19, 2027 at 19:49:35 UTC.

## Specification

This specification documents the following pDAO protocol parameter change:

| Contract                            | Setting Path    | Type    | Current Value       | New Value         | Guardrail               |
| ----------------------------------- | --------------- | ------- | ------------------- | ----------------- | ----------------------- |
| `rocketDAOProtocolSettingsSecurity` | `upgrade.delay` | uint256 | `7 days` (`604800`) | `1 day` (`86400`) | `>= 1 day & <= 30 days` |

- `upgrade.delay` in `rocketDAOProtocolSettingsSecurity` SHALL be set to `86400` seconds (`1 day`) via on-chain pDAO proposal #15.
- The PQAI upgrade MAY set `upgrade.delay` back to `604800` seconds (`7 days`). If it doesn't, `upgrade.delay` SHOULD be set back via a follow-up on-chain pDAO proposal.

## Rationale

`1 day` (`86400` seconds) is the lowest value permitted by the existing guardrail (`>= 1 day & <= 30 days`).
Choosing the guardrail minimum maximizes the time recovered (6 days) without needing a smart contract upgrade.

Given the compressed PQAI schedule coming out of ACDE #252, additional time for development and security audits directly lowers the risk of shipping bugs in the PQAI upgrade.
In this situation, reducing implementation and audit risk outweighs the temporary reduction in post-vote upgrade delay.

This change is intended as a temporary measure for the PQAI upgrade.
Once the PQAI upgrade is deployed on mainnet, returning `upgrade.delay` to `7 days` restores the protocol's normal upgrade guardrail posture.

## Process and Timing

The established governance process for changing a pDAO parameter (as used for [RPIP-78](RPIP-78.md)) is:

- Publish a forum post with a sentiment poll and an RPIP in Draft status.
- Once the sentiment poll shows promising community sentiment and the RPIP is finalized, start the on-chain vote.

Following this process would have pushed execution of the proposal back to at least January 27, 2027, which may have been too late to matter for the protocol upgrade.
Therefore, proposal #15 was started immediately on December 29, 2026 at 19:49:35 UTC, and the sentiment poll will run in parallel:

- **Proposal created:** December 29, 2026 at 19:49:35 UTC
- **Phase 1 voting:** January 5, 2027 at 19:49:35 UTC to January 12, 2027 at 19:49:35 UTC
- **Phase 2 voting:** January 12, 2027 at 19:49:35 UTC to January 19, 2027 at 19:49:35 UTC
- **Earliest execution:** January 19, 2027 at 19:49:35 UTC

Because voting does not open until January 5, 2027 and Phase 1 runs through January 12, 2027, pDAO members can wait for the sentiment poll to close and show promising community sentiment before voting on the on-chain proposal.

## Security Considerations

### Shorter Exit Window for Protocol Participants

[RPIP-60](RPIP-60.md) originally chose a 7-day `upgrade_delay` so participants would have at least ~14 days (`proposal.vote.delay.time` plus `upgrade.delay`) to exit ETH positions ahead of an adverse upgrade.
[RPIP-58](RPIP-58.md) and [RPIP-61](RPIP-61.md) also note the 7-day upgrade delay as a reaction window if a compromised oDAO attempts to remove those guardrails through a contract upgrade.

Lowering `upgrade.delay` alongside a potential oDAO vote to reduce `proposal.vote.delay.time` can shorten this window to ~2 days. This leaves insufficient time for node operators to exit validators prior to upgrade execution, making the protocol entirely dependent on the Security Council veto during this period.

### Shorter Security Council Veto Window

During `upgrade.delay`, a passed oDAO upgrade remains in the `Pending` state and can be vetoed by the Security Council. Lowering `upgrade.delay` to `1 day` reduces the window for the Security Council to propose, vote on, and execute a veto.

Because this change is temporary and is intended to be reverted to `7 days` after the PQAI upgrade is deployed, this increased exposure is time-limited.
The Security Council must remain able to react to proposals within the reduced window for the duration of this change.

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
