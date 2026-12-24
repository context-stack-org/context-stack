---
type: project
title: ContextBoundary
description: "ContextBoundary, the data egress and action governance specification."
resource: https://github.com/context-stack-org/ContextBoundary
sources:
  - id: repo-map
    resource: https://github.com/context-stack-org/context-stack/blob/main/REPO_MAP.md
    title: REPO_MAP.md
    author: "human:kannan-o-kannan"
  - id: composition
    resource: https://github.com/context-stack-org/context-stack/blob/main/COMPOSITION.md
    title: COMPOSITION.md
    author: "human:kannan-o-kannan"
  - id: contextboundary-readme
    resource: https://github.com/context-stack-org/ContextBoundary/blob/main/README.md
    title: ContextBoundary README.md
    author: "human:kannan-o-kannan"
generated: { by: "chanakya/claude-opus-5-5", at: "2026-11-29T00:00:00Z" }
status: stable
stale_after: "2027-05-28T00:00:00Z"
x-contextops-owner: "human:kannan-o-kannan"
---

# ContextBoundary

ContextBoundary is a specification: data egress and action governance.

It owns:

- Egress Tier definitions
- vendor zones
- jurisdictional audit profiles
- data movement policy
- ContextOps bridge mapping

ContextBoundary is deployment-agnostic. It governs egress regardless of where AI runs.

## Related

- [Egress Tier](../terms/egress-tier.md)
- [ContextBoundary and Sthala](../relationships/contextboundary-sthala.md)
- [ContextOps](./contextops.md)
- [Sthala](./sthala.md)
