---
name: license-compatibility-matrix
description: "Open source license compatibility matrix, per-license obligations, dual-licensing strategy, and an SPDX identifier guide. Use this skill for open source license decisions: 'license compatibility', 'license selection', 'MIT', 'Apache', 'GPL', 'LGPL', 'BSD', 'dual license', 'SPDX', 'license conflict', and similar. It strengthens the license analysis capabilities of license-specialist. However, legal counsel and generating the actual license file are out of scope for this skill."
---

# License Compatibility Matrix — Open Source License Compatibility Guide

A practical guide for choosing an open source license, analyzing compatibility, and resolving dependency license conflicts.

## Major License Comparison

| License | Type | Commercial use | Source disclosure on modification | Patent protection | Network clause |
|---------|------|----------|----------|----------|-------------|
| MIT | Permissive | O | X | X | X |
| Apache 2.0 | Permissive | O | X | O | X |
| BSD 2-Clause | Permissive | O | X | X | X |
| BSD 3-Clause | Permissive | O | X | X | X |
| MPL 2.0 | Weak copyleft | O | Per file | O | X |
| LGPL 2.1/3.0 | Weak copyleft | O | Library only | X | X |
| GPL 2.0/3.0 | Strong copyleft | Conditional | O (whole) | O(v3) | X |
| AGPL 3.0 | Strong copyleft | Conditional | O (whole) | O | O |

## Compatibility Matrix

```
Project license ↓  |  Dependency license →
                    | MIT | Apache | BSD | MPL | LGPL | GPL | AGPL
────────────────────┼─────┼────────┼─────┼─────┼──────┼─────┼──────
MIT                 | ✅  | ✅     | ✅  | ✅  | ✅   | ❌  | ❌
Apache 2.0          | ✅  | ✅     | ✅  | ✅  | ✅   | ❌  | ❌
BSD                 | ✅  | ✅     | ✅  | ✅  | ✅   | ❌  | ❌
MPL 2.0             | ✅  | ✅     | ✅  | ✅  | ✅   | ✅* | ❌
LGPL 3.0            | ✅  | ✅     | ✅  | ✅  | ✅   | ✅  | ❌
GPL 3.0             | ✅  | ✅     | ✅  | ✅  | ✅   | ✅  | ❌
AGPL 3.0            | ✅  | ✅     | ✅  | ✅  | ✅   | ✅  | ✅

✅ Compatible | ❌ Incompatible | ✅* Conditionally compatible
```

**Core rules:**
- Using a GPL dependency → the whole project becomes GPL (viral effect)
- Using an AGPL dependency → network services must also disclose source
- Apache 2.0 ↔ GPL 2.0 incompatible (patent clause conflict)

## License Selection Decision Tree

```
Project goal
├── Want maximum adoption → MIT or Apache 2.0
│   ├── Need patent protection → Apache 2.0
│   └── Want maximum simplicity → MIT
├── Want modifications disclosed (per file) → MPL 2.0
├── Library, linking allowed → LGPL 3.0
├── Want all derivatives disclosed → GPL 3.0
├── Want disclosure including SaaS → AGPL 3.0
└── Dual license (OSS + commercial) → GPL + Commercial
```

## Resolving Dependency License Conflicts

### Conflict patterns and resolutions

| Conflict | Problem | Resolution |
|------|------|------|
| MIT project + GPL dependency | GPL propagation | Find an alternative package or switch to GPL |
| Apache + GPL 2.0 | Patent clause incompatibility | Use the GPL 3.0 version |
| Commercial product + AGPL dependency | Source disclosure obligation | Alternative package or purchase a license |
| Mixed multiple GPL versions | Version compatibility | Use "GPL 2.0 or later" |

### License audit tools

```bash
# Node.js
npx license-checker --json --production

# Python
pip-licenses --format=json --with-urls

# Go
go-licenses check ./...

# General-purpose
scancode-toolkit --json-pp output.json src/
```

## SPDX License Expressions

```
# Single license
SPDX-License-Identifier: MIT

# OR (choice allowed)
SPDX-License-Identifier: MIT OR Apache-2.0

# AND (both licenses must be complied with)
SPDX-License-Identifier: MIT AND BSD-3-Clause

# WITH (exception included)
SPDX-License-Identifier: GPL-2.0-only WITH Classpath-exception-2.0
```

## Dual-Licensing Strategy

```
Community Edition: AGPL 3.0
├── Free to use
├── Source disclosure required when modified + offered as a service
└── Suited to individual / small open source projects

Enterprise Edition: commercial license
├── AGPL obligations waived
├── Additional features/support included
└── Targets enterprise customers

Success stories: MongoDB(SSPL), Redis(RSALv2), MySQL(GPL+Commercial)
```

## License Obligation Checklist

```markdown
Confirm before project distribution:
- [ ] All dependency licenses identified
- [ ] License compatibility matrix verified
- [ ] All third-party licenses included in the LICENSE file
- [ ] Copyright notice (NOTICE) file written (required by Apache 2.0)
- [ ] Source disclosure prepared when using GPL dependencies
- [ ] SPDX identifiers included in source files
- [ ] License field specified in package.json/pyproject.toml
```
