# FAQ

## Is ApacheNC-1.0 "open source"?

No, not by the OSI definition. The Open Source Definition forbids
discriminating against any person or group, and ApacheNC deliberately excludes
one company. Projects using ApacheNC are **source-available with Apache-2.0
terms for everyone else**. Adopt it with that understood — some registries,
foundations, and grant programs require OSI-approved licenses.

## I'm a Claude user. Can I use ApacheNC code?

Yes. The exclusion targets **Anthropic, PBC the company** — its crawlers,
training pipelines, products, and internal models. It does not target
Anthropic's customers. You can use, modify, and ship ApacheNC code like any
Apache-2.0 code, with whatever tools you like.

One boundary: you may not knowingly hand ApacheNC code to Anthropic (or a
conduit for Anthropic) for training or other excluded uses. Doing so
terminates your own license (Section 10(d)).

## I write code *with* Claude. Can I license my project ApacheNC?

Yes. Using a tool doesn't make you Anthropic, and licensing your own work
under ApacheNC grants Anthropic nothing. Note the practical irony: code you
generate with Claude Code and publish under ApacheNC is code Anthropic itself
may not train on or reuse.

## What counts as the "Excluded Party"?

Anthropic, PBC; its subsidiaries, affiliates, successors, and assigns;
people acting on its behalf or at its direction; systems it operates
(crawlers, training/eval/distillation pipelines, products, internal research
models, the Claude family); and anyone acting as its agent or conduit for the
Work. If Anthropic acquires you, your ApacheNC rights terminate at that
moment (Section 10(e)).

## Does the ban cover model weights?

Yes. Section 10(c) treats a model, weights, or artifact trained or distilled
using the Work as a Derivative Work for exclusion purposes, and Section 10(d)
propagates the exclusion to all derivatives. Build on ApacheNC code and
Anthropic is excluded from your tree too.

## Can Anthropic still read my public repo?

Reading is not the same as having a license. Section 10(f): public
availability grants the Excluded Party no rights. Copying, training on, or
shipping the Work without a license is infringement, public or not. For the
EU text-and-data-mining reservation to be machine-readable, also publish a
[TDM reservation](https://www.w3.org/2022/tdmrep/) (`tdmrep.json` or a
`TDM-Reservation: 1` header) on your site/repo.

## How enforceable is this, really?

Strongest on plain copyright use: copying, distributing, or shipping
derivatives without a license is straightforward infringement, and the patent
termination in Section 3 still applies to everyone else. The training/mining
reservation is a real legal signal — in the EU, Article 4(3) reservations
bind text-and-data-mining exceptions — but model-training law is still being
litigated worldwide. Section 10 is drafted to hold the maximum ground current
law allows, with severability so one weak clause can't sink the rest.

This license is not legal advice. If real money rides on your adoption, talk
to a lawyer.

## SPDX / package metadata

ApacheNC-1.0 is not an SPDX-listed license. Use `LicenseRef-ApacheNC-1.0`
where a machine-readable identifier is required, and ship the full `LICENSE`
file in your package.

## Why Apache-2.0 as the base instead of MIT?

Apache-2.0 brings an express patent grant with retaliation termination, a
NOTICE mechanism, and explicit trademark terms. Projects that chose Apache
for those protections shouldn't have to give them up to exclude Anthropic.
MIT folks: see [MITNC](https://github.com/the-shop/mitnc).
