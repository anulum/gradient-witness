<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
GRADIENT-WITNESS — repository foundation
-->

# Repository architecture

## Current executable tooling

**What it contains:** the repository's metadata, source-provenance, workflow, dependency-alignment, documentation, inventory and preflight controls.

**What each control does:** it inspects its fixed, declared local scope.

**What received metadata cannot do:** select another acceptance policy or grant domain authority.

Foundation qualification is in progress.

## Intended domain boundaries

| Record | Responsibility | Required evidence |
| --- | --- | --- |
| Certificate | The per-component comparison of a reported gradient with a reference, and the verdict | Program, method, framework, backend and shots recorded |
| Program identity | The program and parameter points by digest | Digest and parameter map |
| Reference derivative | An independent derivative with its method, step or shift and truncation bound | Method and its stated bound |
| Error model | The declared model from which every tolerance is derived | Model stated before comparison |
| Unsuitable scenario | A case in which a method must not be used, with its published reason | Cited source of the reason |

## Isolation

- **Independent references.** References never reuse the implementation under check.
- **Dependencies.** A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.

## Planned record schemas

- `gradient_witness.certificate.v1`
- `gradient_witness.program_identity.v1`
- `gradient_witness.reference_derivative.v1`
- `gradient_witness.error_model.v1`
- `gradient_witness.unsuitable_scenario.v1`

These are planned identifiers. None of them is registered or qualified here.

Read [validation tooling](validation-tooling.md) for the executable repository interfaces.
