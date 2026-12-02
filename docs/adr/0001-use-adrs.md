# 0001. Use ADRs

Date: 2026-09-24

## Status

Accepted

## Context

Architectural decisions need a durable, shared record of what was decided and why. Today, that reasoning is
scattered across Jira stories and spikes, meetings, and Slack conversations. Each of those is optimized for
something other than recording a decision: Jira tracks work to be done, not the tradeoffs weighed; meetings and
Slack are ephemeral and hard to search once the conversation has moved on. As a result, the reasoning behind a
decision is lost or hard to find later — especially once the people involved move on or forget the tradeoffs
they weighed. This applies to decisions inside a single codebase and to decisions that span multiple
repositories, teams, or systems alike.

Architecture Decision Records (ADRs) are a lightweight, well-established pattern for this: one short document
per significant decision, written at the time it's made, kept immutable once accepted. This practice is
recommended by [Microsoft's Well-Architected Framework](https://learn.microsoft.com/en-us/azure/well-architected/architect-role/architecture-decision-record).

## Decision

We will use ADRs as the standard way to record [architecturally significant decisions](https://en.wikipedia.org/wiki/Architecturally_significant_requirements).
ADRs about decisions local to this codebase will be kept in this codebase.

Each ADR is a short Markdown file named `NNNN-title-with-dashes.md`, numbered sequentially, following the
template in [template.md](template.md). Once accepted, an ADR is not edited to reflect new decisions; instead,
a new ADR supersedes it and links back to the one it replaces.

The `Proposed` status is not used here. A pull request already serves as the proposal, and review/approval of
that PR is the decision-making step, so an ADR is written with `Status: Accepted` from the start and merges as
accepted. If a decision is rejected, its PR is simply closed unmerged rather than merging a `Proposed` ADR and
then flipping its status.

## Consequences

- Anyone can see why an architectural decision was made, without needing to have been in the room.
- Decisions are versioned and reviewable via normal pull request workflow.
- Superseding rather than editing means the history of how a decision evolved stays intact.
- Adds a small amount of process overhead: significant decisions need a short write-up rather than just a
  Slack message or verbal agreement.
- This repository becomes the place to look for decisions that don't belong to any single repo; repo-local
  ADRs still live in their own repo's `docs/adr/`.
