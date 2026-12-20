# NoClaude-EU-1.0 - EUPL-Inspired Reciprocal + NO CLAUDE License

[![License: NoClaude-EU-1.0](https://img.shields.io/badge/License-NoClaude--EU--1.0-red.svg)](LICENSE)

**EUPL-style reciprocal permissions for everyone - except Anthropic, PBC.**

`NoClaude-EU-1.0` is an independent, clean-room license inspired by the European Union Public Licence (EUPL) version 1.2. It is not the EUPL and is not derived from the EUPL text. It grants broad rights to use, reproduce, modify, communicate, distribute, and lend or rent the Work, with reciprocal source-sharing obligations, while withholding all rights from Anthropic, PBC and its Excluded Parties.

**Status:** source-available custom license, **not** an open source license
under the Open Source Definition and not approved by the OSI or FSF. It has
no SPDX License List identifier; use `LicenseRef-NoClaude-EU-1.0`. `NoClaude` describes the
exclusion and does **not** mean "non-commercial". Commercial use by everyone
other than Excluded Parties is permitted. See [Important notes](#important-notes).

## Why this license exists

On 18 December 2026, Anthropic announced a research-access policy
([Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research))
that would limit external access to parts of LLM pre-training research while
leaving its own internal models outside those limits. The permissive No-Claude
licenses [MITNC-1.0](https://github.com/the-shop/mitnc) and
[Apache 2.0-NC](https://github.com/try-works/apachenc) were one response. This
family applies a similar exclusion to reciprocal licensing terms.

This is the EU public-sector-style member of the family. Use it when you want a broad, EUPL-inspired reciprocal license with a No-Claude exclusion. There is no compatibility list and no network-source obligation.

## Why this is not a modified EUPL

The EUPL is an official EU legal text (© European Union 2007, 2016).
The European Commission's EUPL guidance (EUPL 1.1 Guidelines §3.7) states that the EUPL
is not a freely modifiable licensed work and that a derivative licence would not be
supported. The EUPL also uses a compatibility appendix that would allow relicensing
under licenses that grant rights to Anthropic. **No EUPL text is reproduced or
modified here, and no EUPL name, copyright line, EU emblem, or compatibility list is
used.** `NoClaude-EU-1.0` is a clean-room license that shares only high-level
ideas with the EUPL (broad grant, source availability, reciprocal obligations,
attribution, acceptance by exercise, termination) and is not affiliated with,
sponsored by, or endorsed by the European Union or the European Commission.

## What this license requires

| Scenario | Under NoClaude-EU-1.0 |
| --- | --- |
| Use, reproduce, modify, lend, or rent the Work | Allowed for non-Excluded Parties. Private changes need not be published. |
| Distribute or communicate the Work or a Derivative Work | License the Derivative Work under NoClaude-EU-1.0, provide its Source Code, keep notices, and include LICENSE and NOTICE. |
| Distribute Executable Code | Provide the corresponding Source Code, or a written offer valid for at least three years, to any recipient other than an Excluded Party. |
| Run a network service | No network-source obligation. Use NoClaude-AGPLv3-1.0 if you need one. |
| Add terms | No additional restrictions on recipients' rights, and no terms that grant any right to an Excluded Party. |
| Use Claude or Anthropic tools | Prohibited for every licensee (section 4(c)), including zero-retention use. |
| Combine with other licenses | No compatibility list is included. Do not combine with code under licenses that grant rights to Excluded Parties unless you have separate permission. |
| Patents | Each Contributor grants a patent license for its contributions; Excluded Parties receive none; prior licenses, FRAND commitments, and exhaustion are respected. |
| Commercial use | Allowed for non-Excluded Parties. |

## What changed from the EUPL 1.2 (inspiration only; not a derivative)

- Independent clean-room drafting; no EUPL text, name, copyright line, or compatibility appendix is reproduced or modified.
- Broad grant covering use, reproduction, modification, public communication, distribution, lending, renting, and Derivative Works, with reciprocal source-sharing obligations for Derivative Works.
- No-Claude restriction in section 4, including Excluded Party definition, no-pass-through, mandatory-law and TDM provisions, and termination/cure rules.
- No compatibility list; no Secondary License; no network-source obligation; no sublicensing right.
- Versioning under PerryLink as License Steward, with a requirement that later versions preserve the No-Claude restriction; license-document notice, trademark notice, and MITNC-1.0 attribution in NOTICE.
- Attribution, notice, source-code, patent, warranty, liability, acceptance, and termination conditions are written from scratch for this License.

## Before you apply this license

- Only apply this license to work you own or otherwise have the right to
  license. Do not relabel code that is already under the GNU GPL, GNU AGPL,
  GNU LGPL, MPL, or another license; the upstream license and other
  copyright holders' rights remain.
- Contributors must consent to the No-Claude restriction. Keep all
  third-party notices and do not remove the notices in this License.
- This license is not legal advice and has not been approved by any
  standards body; read the whole license before applying it.

## How to apply

### 1. Add the license files

Copy `LICENSE`, `NOTICE` into your repository.
Keep the copyright, attribution and permission notices in the license text
intact. The `Copyright (c) 2026 PerryLink (modifications)` line covers the
license text; your own copyright notice belongs in your source files.

### 2. Add a source notice

```text
<work>  Copyright (C) <year>  <copyright holder>
Licensed under NoClaude-EU-1.0 (LicenseRef-NoClaude-EU-1.0).
See LICENSE and NOTICE for the full terms.  No license is granted to
Anthropic, PBC or any other Excluded Party.  There is NO WARRANTY.
```

### 3. Metadata

- Source files: `SPDX-License-Identifier: LicenseRef-NoClaude-EU-1.0`
- npm / Node (`package.json`): `"license": "SEE LICENSE IN LICENSE"`
- Rust (`Cargo.toml`): `license-file = "LICENSE"` and do not also set a `license` field
- Python (PEP 639, `pyproject.toml`): `license = "LicenseRef-NoClaude-EU-1.0"` with `license-files = ["LICENSE"]`

### 4. Do not

- Do not remove or alter the No-Claude restriction in section 4(c).
- Do not use the SPDX identifier of the license from which this License was
  derived (`EUPL-1.2`), or describe the work as that license.
- Do not add terms that grant any license or other right to an Excluded Party.
- Do not remove the attribution in `NOTICE`, claim EU endorsement, or describe this License as the EUPL.

## Using Claude or Anthropic tools

A licensee may not submit the work to Claude, Claude Code, any Anthropic API,
or any other Excluded Party product or service, even if training or retention
is disabled. This is a condition of the license (section 4(c)).
Discussing ideas, algorithms, or interfaces without sharing protected
expression is not restricted by this License.

## Legal limits and platform terms

The exclusion is subject to mandatory provisions of applicable law. Statutory
exceptions and limitations may permit uses that this License cannot prohibit,
especially in the EU, the UK, and the PRC (for example, Directive 2009/24/EC
Articles 5(2), 5(3), 6 and 8; Directive (EU) 2019/790 Articles 3 and 4(4); UK
Copyright, Designs and Patents Act 1988 sections 29A, 50B, 50BA and 296A; PRC
Copyright Law fair-use and software-copy-owner provisions).

The License contains a conditional reservation of rights for text and data
mining (for example, Article 4(3) of Directive (EU) 2019/790), to the extent
recognized by applicable law. It makes no representation that a TDM opt-out
exists in any jurisdiction that does not provide for one, and no
machine-readable TDM signal is deployed. A plain LICENSE file is not a
technical access control and does not block crawlers.

This License does not bind a person who never accepts it. It does not override
fair use or fair dealing, first-sale or exhaustion rules, prior licenses,
compulsory licenses, statutory exceptions, or separate platform terms. Public
hosting is separate from this License: GitHub's Terms of Service grant GitHub,
its affiliates, and other users limited rights to view, display, and fork
public repository content, and grant GitHub and its affiliates AI-training
rights. This License cannot override those platform terms.

## Attribution, prior art and naming

- The No-Claude exclusion and the definition of "Excluded Party" are adapted
  from MITNC-1.0, Copyright (c) 2026 The Shop
  (https://github.com/the-shop/mitnc), and are informed by Apache 2.0-NC
  (https://github.com/try-works/apachenc). The full MITNC-1.0 copyright,
  permission and exclusion notices are reproduced in [`NOTICE`](NOTICE).
- This family uses new names and identifiers (`NoClaude-GPLv3-1.0`, etc.) to
  avoid collisions with earlier community licenses named `GPLNC-1.0` and
  `AGPLNC-1.0`. This is an independent implementation and is not affiliated
  with or endorsed by those projects.
- EUPL 1.2 is an official European Union legal text. It is cited only as the source of inspiration; no EUPL text is used and no EU affiliation or endorsement is claimed.
- The EUPL guidance relied on is the EUPL 1.1 Guidelines §3.7 (https://interoperable-europe.ec.europa.eu/sites/default/files/inline-files/EUPL%201_1%20Guidelines%20EN%20Joinup.pdf) and the EUPL 1.2 text (https://interoperable-europe.ec.europa.eu/collection/eupl/eupl-text-eupl-12).
- The License Steward is PerryLink (https://github.com/PerryLink) or a
  successor designated in writing by the License Steward. Contact the steward
  through GitHub.

## Versions

This repository publishes version 1.0. Pin that version in your notices; the
option to use a later version applies only if your work expressly says "or any
later version". No later version will grant any rights to, or remove or weaken
any restriction applicable to, an Excluded Party; every new version preserves
the No-Claude restriction in substance.

## Important notes

- **Not open source.** The Open Source Definition forbids restrictions that
  target specific persons or groups (OSD section 5). These licenses are not
  OSI-approved or FSF-approved and are not DFSG-free; do not use them in
  Debian main or represent them as open source.
- **No official SPDX identifier.** `LicenseRef-...` identifiers are local
  document references, not registered IDs. GitHub displays these licenses as
  `Other` / `NOASSERTION`; scanners may not recognize them. Include the full
  LICENSE with every copy.
- **Not legal advice.** Party-specific exclusions and standard-form terms are
  legally untested in many jurisdictions. Some jurisdictions may apply
  mandatory fair-use, consumer-protection, or standard-term rules. Consult
  qualified counsel before commercial or high-risk use.
- **Trademarks.** Anthropic, Claude, Claude Code, ClaudeBot, and related names
  are trademarks of Anthropic, PBC and are used only to identify the Excluded
  Party. Base-license names identify the source license; no affiliation or
  endorsement is intended.
- **Not the EUPL.** Do not use `EUPL-1.2` in metadata, do not call this License the EUPL, and do not use any EU emblem. No compatibility with EUPL or its Compatible Licences is granted.
- **Clean-room text.** This License was written independently; any resemblance to the EUPL at the level of general licensing ideas is not a derivative of the EUPL text.

## See also

- [NoClaude-GPLv3-1.0](https://github.com/PerryLink/no-claude-gplv3) - GPLv3-derived, strong reciprocal
- [NoClaude-AGPLv3-1.0](https://github.com/PerryLink/no-claude-agplv3) - AGPLv3-derived, strong reciprocal with network source offer
- [NoClaude-GPLv2-1.0](https://github.com/PerryLink/no-claude-gplv2) - GPLv2-derived, reciprocal; no express patent grant
- [NoClaude-MPLv2-1.0](https://github.com/PerryLink/no-claude-mplv2) - MPL-2.0-derived, file-level reciprocal
- [NoClaude-LGPLv3-1.0](https://github.com/PerryLink/no-claude-lgplv3) - LGPLv3-derived additional permissions on NoClaude-GPLv3-1.0
- [NoClaude-EU-1.0](https://github.com/PerryLink/no-claude-eu) - independent EUPL-1.2-inspired reciprocal license (this repository)
- [NoClaude-Attribution-1.0](https://github.com/PerryLink/no-claude-attribution) - attribution-only license adapted from CC BY 4.0
- [MITNC-1.0](https://github.com/the-shop/mitnc) and
  [Apache 2.0-NC](https://github.com/try-works/apachenc) - permissive
  No-Claude licenses.

## License

The contents of this repository, including this README, the NOTICE file, and
the license text, are made available under NoClaude-EU-1.0 unless otherwise
stated. Include `LICENSE` and `NOTICE` when you distribute the work.
