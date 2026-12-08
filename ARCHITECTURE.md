<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
GRADIENT-WITNESS — repository foundation
-->

# Architecture

## Current executable surface

The checkout contains:

- repository validation tooling;
- dedicated tests;
- workflow definitions;
- native documentation.

No domain component of Gradient Witness is implemented yet. The metadata keeps domain capabilities, claims and qualified record formats empty.

## Intended data flow

1. **Identify.** The program, parameter points, method, framework and backend are identified.
2. **Reference.** An independent derivative is computed with its stated bound.
3. **Compare.** Each component is compared within the tolerance set by the declared error model.
4. **Certify or refuse.** A certificate is sealed, or the scenario is refused with its registered reason.

## Ownership

**This project owns** the planned Gradient Witness records and their boundary rules.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| automatic differentiation | SCPN QC AD |
| quantum nodes and framework bindings | SCPN QC QNode |
| hardware execution | SCPN QC HAL |

## Interpretation

- **Tolerance from a model.** No tolerance is chosen after the fact.
- **Refusal is registered.** Unsuitable scenarios cite their reason.

Read [the documentation architecture](docs/ARCHITECTURE.md) for the planned records, domain rules and schema identifiers.
