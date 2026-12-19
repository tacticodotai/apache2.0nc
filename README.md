# APACHE 2.0 + NO CLAUDE License (`APACHE2.0NC-1.0`)

[![License: Tactico-NC-1.0](https://img.shields.io/badge/License-Tactico--NC--1.0-red.svg)](https://github.com/tacticodotai/apache2.0nc/blob/main/LICENSE)

**Apache 2.0–style permissions with an explicit exclusion for Anthropic, PBC.**

`Tactico-NC-1.0` lets eligible recipients copy, modify, and redistribute covered work and gives them a patent license within the scope of Section 3. Section 10 excludes **Anthropic, PBC** and reserves rights for text and data mining where applicable.

## Why This Exists

On December 18, 2026, Anthropic announced that its next Opus model would block work on LLM pretraining. It also said it was limiting gains in some LLM research and development capabilities in its public releases and that its internal research models do not have those limits. [Anthropic’s announcement](https://www.anthropic.com/news/expanding-safeguards-ai-research)

Developers and researchers should be able to share their work widely and still decide who receives permission to use it. This license gives them a way to reserve those rights against Anthropic.

## What `Tactico-NC-1.0` Covers

- **Excluded parties.** Anthropic, PBC, its successors, assigns, and affiliates as defined in Section 10, along with anyone acting on their behalf or at their direction. Activity through automated systems operated by or for excluded parties is covered by the exclusion.
- **Other recipients.** Independent developers, researchers, and companies can use, modify, and redistribute covered work under the license. Public hosting is permitted. Redistributions and sublicenses must preserve the exclusion for covered material.

## How to Apply `Tactico-NC-1.0` to Your Repo

### 1. Add `LICENSE`

Copy the [license text](LICENSE) to your repository root. This Bash example downloads to a temporary file and prompts before replacing an existing `LICENSE`.

```bash
(
  tmp=$(mktemp ./LICENSE.XXXXXX) || exit 1
  trap 'rm -f "$tmp"' EXIT
  curl -fsSL https://raw.githubusercontent.com/tacticodotai/apache2.0nc/main/LICENSE -o "$tmp" &&
    chmod 644 "$tmp" &&
    mv -i "$tmp" LICENSE
)
```

Add this notice to the material you want to cover and fill in the year and copyright holder.

```text
Copyright [year] [copyright holder]
Licensed under the Tactico No Claude License 1.0. See LICENSE.
SPDX-License-Identifier: LicenseRef-Tactico-NC-1.0
```

### 2. Update Package Metadata

Use **`LicenseRef-Tactico-NC-1.0`** in fields that accept custom SPDX expressions.

- **npm (`package.json`)**

  ```json
  {
    "license": "SEE LICENSE IN LICENSE"
  }
  ```

- **Rust (`Cargo.toml`)**

  ```toml
  [package]
  license-file = "LICENSE"
  ```

  Replace the existing `license` field with `license-file`.

- **Python (`pyproject.toml`)**

  ```toml
  [project]
  license = "LicenseRef-Tactico-NC-1.0"
  license-files = ["LICENSE"]
  ```

### 3. Add a README Badge (Optional)

```markdown
[![License: Tactico-NC-1.0](https://img.shields.io/badge/License-Tactico--NC--1.0-red.svg)](https://github.com/tacticodotai/apache2.0nc/blob/main/LICENSE)
```

### 4. Set Crawler Rules for Self-Hosted Sites (Optional)

For a website you control, add the following rules to its root `robots.txt`. The rules apply to that website. [Anthropic’s crawler documentation](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler)

```text
User-agent: ClaudeBot
Disallow: /

User-agent: Claude-SearchBot
Disallow: /

User-agent: Claude-User
Disallow: /
```

## Important Notes

- **Source-available license.** Section 5 of the Open Source Definition requires licenses to grant rights without excluding specific people or groups. The Anthropic exclusion makes these custom terms source-available. [Open Source Definition](https://opensource.org/osd)
- **Third-party and upstream material.** Apply this license only where you hold the relevant rights or have permission to relicense. Keep third-party license terms and notices with their material.
- **Origins.** The license adapts Apache License 2.0 under a distinct name. The exclusion and this repository were inspired by MITNC. [Apache Software Foundation guidance](https://www.apache.org/foundation/license-faq.html#may-i-re-use-and-modify-the-apache-license-20-itself) · [MITNC](https://github.com/the-shop/mitnc)

## License

Copyright 2026 Tactico. This README is licensed under the [Tactico No Claude License 1.0](LICENSE).
