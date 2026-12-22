---
title: Architecture Decision Records
description: Index of architectural decisions
author: Tim Park
ms.date: 2026-12-09
ms.topic: reference
keywords:
  - adr
  - architecture
estimated_reading_time: 2
---

## Purpose

Architecture decision records capture consequential technical choices, the
alternatives weighed against them, and the trade-offs accepted. An ADR explains
why the application is built the way it is, so a later reader can tell a
deliberate decision from an accident.

Decisions that have not been made yet carry a story in the Github Backlog
alongside the delivery work they unblock.

Every subsystem shares this log and its numbering, including decisions that
affect only one subsystem. ADR and backlog numbers are independent. Each record
starts with a `Decision summary` so contributors and coding agents can read the
active rules without paging through rejected options, and lists the subsystems
it governs in its `subsystems` frontmatter repeated in the `Subsystems` column below.
When a new ADR amends one or more earlier ADRs, record the amendment
bidirectionally: list `amends [ADR NNNN](./NNNN-slug.md)` on the new ADR's
`Status` line and add `amended YYYY-MM-DD by [ADR NNNN](./NNNN-slug.md)` to
each amended ADR's `Status` line.

## Records

| ADR                                                                            | Title                                                                                                 | Subsystems                                    | Summary                                                                                                                                                                     | Status   |
|--------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|-----------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|
