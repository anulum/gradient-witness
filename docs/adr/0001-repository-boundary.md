<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
GRADIENT-WITNESS — repository foundation
-->

# Decision: keep independent gradient certification in Gradient Witness

## Context

Gradients are usually trusted because two implementations agree, which can hide a shared mistake. An independent tool with reference derivatives and a declared error model turns agreement into a measured, bounded comparison.

## Decision

**What Gradient Witness owns:**

- certificate;
- program identity;
- reference derivative;
- error model;
- unsuitable scenario.

**What it imports:** none from the group's other repositories; it reads their public records by digest.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| automatic differentiation | SCPN QC AD |
| quantum nodes and framework bindings | SCPN QC QNode |
| hardware execution | SCPN QC HAL |

## Consequences

**What can be qualified now:** repository governance and validation tooling, before domain code exists.

**What it cannot qualify:** unimplemented schemas, checks or records.

**Architectural consequences:**

- Tolerances come from a declared error model.
- Unsuitable scenarios are registered with their reasons.
- A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.
