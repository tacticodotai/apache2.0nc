# Tactico No Claude License 1.0

Apache 2.0–style copyright and patent grants with an exclusion for **Anthropic, PBC**. The exclusion also covers its successors, assigns, affiliates, and anyone acting on their behalf.

## What the license covers

- **Permissions.** Sections 2 and 3 cover copying, modification, redistribution, sublicensing, and use of the patent claims covered by the grant. Section 4 sets the redistribution conditions, including preserving license and attribution notices.
- **Anthropic exclusion.** Section 10 withholds permissions from excluded parties, reserves text and data mining rights where applicable, and requires downstream distributors to preserve the exclusion. Public hosting and independent use are permitted under the terms of the license.
- **License classification.** This is a custom source-available license. The entity exclusion falls outside Section 5 of the Open Source Definition. Use `LicenseRef-Tactico-NC-1.0` in metadata that accepts custom SPDX identifiers. [Open Source Definition](https://opensource.org/osd)

## Apply it to your project

1. Copy [`LICENSE`](LICENSE) to your repository root.
2. Mark the material you are licensing with a copyright and license notice. Replace the bracketed values with your own.

   ```text
   Copyright [year] [copyright holder]
   Licensed under the Tactico No Claude License 1.0. See LICENSE.
   SPDX-License-Identifier: LicenseRef-Tactico-NC-1.0
   ```

3. Apply the license only to material you own or have permission to relicense. Preserve the existing license and notices for third-party material.

### Package metadata

| Ecosystem | Setting |
| --- | --- |
| npm | `"license": "SEE LICENSE IN LICENSE"` |
| Cargo | `license-file = "LICENSE"` in `[package]` |
| Python | `license = "LicenseRef-Tactico-NC-1.0"` and `license-files = ["LICENSE"]` in `[project]` |

## Origins

The license adapts the Apache License, Version 2.0. The separate name and identifier distinguish these terms in line with the Apache Software Foundation’s guidance on modified licenses. The exclusion and repository structure were inspired by `the-shop/mitnc`. [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) · [ASF licensing FAQ](https://www.apache.org/foundation/license-faq.html#may-i-re-use-and-modify-the-apache-license-20-itself) · [MITNC repository](https://github.com/the-shop/mitnc)

Copyright 2026 Tactico. This README is licensed under the [Tactico No Claude License 1.0](LICENSE).
