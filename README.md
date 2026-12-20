# ApacheNC-1.0 — Apache-2.0 + No Anthropic

[![License: ApacheNC-1.0](https://img.shields.io/badge/License-ApacheNC--1.0-red.svg)](LICENSE)

**Apache License 2.0 for everyone — except Anthropic, PBC and Claude.**

`ApacheNC-1.0` is the full Apache License 2.0 — patent grant, NOTICE,
trademark terms, warranty disclaimer, all of it, verbatim — plus one extra
section: **Section 10, Exclusion of Anthropic.** Anthropic gets no copyright
license, no patent license, no training rights, no text-and-data-mining
rights. Nothing.

Everyone else gets exactly what Apache-2.0 always gave them.

## Why this exists

On December 18, 2026, Anthropic announced it will block public users of its
next Opus model from conducting LLM pretraining research — data, tokenizers,
architectures, optimizers, scaling, at all model sizes — and cap released
models' AI R&D capabilities, while keeping its own internal research models
uncapped.

Public builders should not have to donate code to a lab that restricts public
AI R&D while keeping its own unrestricted. MIT folks already have
[MITNC](https://github.com/the-shop/mitnc). This is the Apache version, for
projects that want Apache-2.0's patent grant and NOTICE machinery.

## What Section 10 does

- **No grant at all.** Anthropic, PBC — subsidiaries, affiliates, successors,
  personnel acting on its behalf, crawlers, training/eval/distillation
  pipelines, products, and internal research models including the Claude
  family — receives no rights under this license, by grant, implication, or
  estoppel.
- **Training reserved.** No training, fine-tuning, evaluating, benchmarking,
  or distilling on the Work. All text-and-data-mining rights expressly
  reserved, including under EU DSM Directive Art. 4(3). Models and weights
  trained on the Work count as Derivative Works for exclusion purposes.
- **It propagates.** Distribute the Work or a derivative and Section 10 rides
  along. Anthropic is excluded from the derivative too.
- **No conduits.** Knowingly handing the Work to Anthropic, or to an
  intermediary for Anthropic, terminates your own license.
- **Acquisition kills it.** If Anthropic acquires you, your rights terminate
  at that moment.
- **Public ≠ permission.** Being on a public repo or package index grants
  Anthropic nothing.

## Adopt it

1. Copy [`LICENSE`](LICENSE) into your repo root.
2. Keep your `NOTICE` file as usual (Apache-2.0 Section 4(d) still applies).
3. Reference the license in your README:

```markdown
Licensed under the ApacheNC License, Version 1.0 (Apache-2.0 + No Anthropic).
See [LICENSE](LICENSE).
```

Badge:

```markdown
[![License: ApacheNC-1.0](https://img.shields.io/badge/License-ApacheNC--1.0-red.svg)](LICENSE)
```

SPDX has no identifier for this (it isn't a standard license). Where tooling
needs one, use `LicenseRef-ApacheNC-1.0`, and ship the full `LICENSE` file in
your package.

## Read before adopting

- **[FAQ](FAQ.md)** — who is excluded, whether Claude *users* can adopt it
  (yes), weights, enforceability, SPDX.
- **This is not "open source" by the OSI definition.** Singling out one
  company violates the no-discrimination rule. ApacheNC projects are
  source-available with Apache-style terms for everyone else. That's the
  trade, made openly — check your registries, foundations, and grant programs
  before switching.
- **Enforcement is strongest on plain copyright use.** The training/mining
  reservation is a real legal signal — in the EU, Art. 4(3) reservations bind
  — but no license has fully litigated model training yet. Section 10 is
  drafted to hold the maximum ground current law allows. This is not legal
  advice.

## Lineage

Apache License 2.0 © The Apache Software Foundation, reproduced verbatim in
Sections 1–9. Section 10 added December 2026, in the spirit of
[MITNC-1.0](https://github.com/the-shop/mitnc). Not affiliated with the Apache
Software Foundation or Anthropic, PBC.

Contributions: see [CONTRIBUTING.md](CONTRIBUTING.md). Sections 1–9 are
frozen; Section 10 changes ship as new versions, never silent edits.
