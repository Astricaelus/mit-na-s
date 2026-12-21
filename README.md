# MIT + NO ANTHROPIC STRICT License (`MITNAS-1.0`)

[![License: MITNAS-1.0](https://img.shields.io/badge/License-MITNAS--1.0-red.svg)](LICENSE)

**Permissive MIT-style terms for everyone — except Anthropic, PBC and its exclusion chain.**

`MITNAS-1.0` is an independent, stricter derivative of MITNC-1.0. It grants MIT-style permissions to copy, modify, merge, publish, distribute, sublicense, and sell software, research, prose, benchmarks, and other work, while explicitly excluding **Anthropic, PBC** (its affiliates, personnel and sponsored/partner chains, automated systems, and any propagation network carrying the Work to them) from any rights whatsoever and reserving all text-and-data-mining rights (including under EU DSM Directive Art. 4(3)).

## Why This Exists

On December 18, 2026, Anthropic announced ([*Expanding our safeguards on AI research*](https://www.anthropic.com/news/expanding-safeguards-ai-research)) that starting with its next Opus model it will block public users from conducting LLM pretraining research (pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes) and cap released models' AI R&D capabilities — while keeping its own internal research models uncapped.

Public builders should not have to donate code, research, benchmarks, or prose to a lab that restricts public AI R&D while keeping its own internal research models unrestricted.

## What `MITNAS-1.0` Covers

- **Excluded:** Anthropic, PBC, its successors and assigns, and its affiliates; personnel and agents acting for it; persons and entities participating in work commissioned, directed, or procured by it, projects receiving support earmarked by it, joint development or commercialization with it, or partner/reseller/provider activities for its models, products, or services — including intermediaries and subcontractors at every tier; Anthropic-operated crawlers, training/post-training/RL/distillation/evaluation pipelines, products, and internal research models; and **any computer program, product, person, or entity on a propagation network that relays the Work or data derived from it to any of the foregoing, in any form and through any depth of intermediaries**.
- **Independent users:** Subject to Section 2, independent third-party licensees remain free to use and modify the Work for their own non-Anthropic purposes with their own chosen tools (without granting Anthropic any license or right to retain, train on, evaluate on, distill from, or use the Work). Using any product, service, or automated system described in Section 2(a)(iii) with the Work requires the zero data retention (ZDR) option to be enabled; use without ZDR violates Section 2.
- **No pass-through:** No licensee may sublicense, transfer, sell, or knowingly provide the Work or any derivative to an Excluded Party. Public hosting or publishing alone does not breach Section 2.

## Key Differences from MITNC-1.0

- Renamed to **MITNAS-1.0** with SPDX identifier **`LicenseRef-MITNAS-1.0`** to distinguish it from the original project.
- Section 2(a)(ii) is expanded to cover Anthropic-funded, commissioned, joint-development, and partner/reseller/provider chains, including intermediaries and subcontractors at every tier.
- Section 2(a)(iv) excludes every computer program, product, person, or entity on a propagation network whose data is ultimately received by a party or system in Section 2(a)(i), (ii), or (iii), regardless of form, medium, or number of processing steps; "ultimately received" includes information with a sufficiently strong objective association to the Work under the text, source-code, paper/technical-report, and byte-equality tests set out there.
- Section 2(d) is an Explanation subsection with three parts: Independent Users; Zero Data Retention (ZDR requirement for Section 2(a)(iii) products), Fork Licensing (downstream MIT licensing of licensees' own additions, without allowing Section 2(a)(i)–(iii) parties to use forks as a bypass), and Anti-Bypass (circumventing Section 2(a)(iv) falls within Section 2(a)(ii) or 2(a)(iii)).

## How to Apply `MITNAS-1.0` to Your Repo

### 1. Add `LICENSE`

Copy [`LICENSE`](LICENSE) from this repository into the root of your repository and replace the copyright line with your own year and name. Do not fetch `the-shop/mitnc`'s `LICENSE` directly, because that is the original MITNC-1.0, not MITNAS-1.0.

### 2. Update Package Metadata

The valid custom SPDX identifier is **`LicenseRef-MITNAS-1.0`** (do not put bare `MITNAS-1.0` in fields that validate SPDX expressions):

- **`package.json` (npm / Node / TypeScript):**
  ```json
  "license": "SEE LICENSE IN LICENSE"
  ```
- **`Cargo.toml` (Rust):**
  ```toml
  license-file = "LICENSE"
  ```
  *(Remove any `license = "..."` key — Cargo treats `license` and `license-file` as mutually exclusive.)*
- **`pyproject.toml` (Python, PEP 639):**
  ```toml
  license = "LicenseRef-MITNAS-1.0"
  license-files = ["LICENSE"]
  ```

### 3. Add a README Badge (Optional)

```markdown
[![License: MITNAS-1.0](https://img.shields.io/badge/License-MITNAS--1.0-red.svg)](LICENSE)
```

### 4. Block Anthropic Crawlers on Self-Hosted Sites/Docs (Optional)

For your own websites or documentation hosts *(note: `robots.txt` does not govern GitHub-hosted repositories)*:

```text
User-agent: ClaudeBot
Disallow: /

User-agent: Claude-Web
Disallow: /

User-agent: Claude-User
Disallow: /

User-agent: Claude-SearchBot
Disallow: /

User-agent: anthropic-ai
Disallow: /
```

## Important Notes

- **Source-available, not OSI Open Source or FSF Free Software:** Because the [Open Source Definition](https://opensource.org/osd) forbids restrictions targeting specific persons or organizations (OSD §5), `MITNAS-1.0` is a **source-available** license derived from MIT. GitHub will display it as `Other` / custom license.
- **Third-party & upstream code:** Only apply `MITNAS-1.0` to work where you hold copyright or have permission to relicense. Never strip upstream MIT, Apache-2.0, BSD, or GPL notices from third-party dependencies or forks.
- **Not legal advice:** `MITNAS-1.0` is provided as-is without legal representation. Consult qualified counsel if you require formal legal advice for your jurisdiction.

## License

This repository itself is licensed under [`MITNAS-1.0`](LICENSE).

## Original Repository

`MITNAS-1.0` is an independent, stricter fork based on the [MIT + NO CLAUDE License (`MITNC-1.0`)](https://github.com/the-shop/mitnc). The original project and its license text are maintained at <https://github.com/the-shop/mitnc>.
