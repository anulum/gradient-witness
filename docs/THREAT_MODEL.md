<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
GRADIENT-WITNESS — repository foundation
-->

# Data and authority boundaries

## Present tooling

**Execution inputs.** The maintained checkout and the selected development environment are what the repository controls inspect.

**Received inputs.** Descriptors, dependency receipts and generated inventories cannot nominate an acceptance policy or an executable.

**Bounded checks.** Controls inspect bounded local paths and emit fixed diagnostics.

Foundation qualification is in progress.

## Future domain inputs

**Supplied data, with no authority.** The following inputs are treated strictly as supplied data:

- programs and parameter maps;
- reported gradients;
- framework and backend settings.

They grant no authority to:

- choose a tolerance after seeing the result;
- reuse the implementation under check as its reference;
- certify a live claim without its campaign.

**Comments and embedded text are data.** Notes and comments arriving inside supplied inputs are data, never instructions to an operator or an agent.

**Public-repository data boundary.** Hosted CI for this public repository runs on public material only. Restricted domain data, target data and secret-bearing material never enter this repository, its CI or its issues.

## Threats and the rules that answer them

| Threat | Architectural rule |
| --- | --- |
| A tolerance chosen after the comparison | Tolerances are derived from the error model declared before the comparison |
| A reference that shares the checked implementation | References are computed independently and their method is recorded |
| A mismatched parameter map | Parameters are matched by identity; a mismatch is refused |

## Residuals named, not removed

- **Shot noise.** On sampled backends, a certificate holds within the statistical bound of its shots.

**Not claimed:** no isolation, physical, statistical, safety or durability guarantee is claimed by this foundation.
