<div align="center">
  <a href="https://spmos.ai/">
    <img src="https://raw.githubusercontent.com/VeridicalTech/.github/main/assets/veridicaltech-mark-adaptive-v2.png" alt="Veridical Tech mark" width="88" />
  </a>
  <h1>Veridical Tech</h1>
  <p><strong>SPMOS — StellarPath Memory Operating System</strong></p>
  <p>Governed long-term-memory infrastructure for AI agents.</p>
  <p>
    <a href="https://spmos.ai/">Website</a> ·
    <a href="https://docs.spmos.ai/">Documentation</a> ·
    <a href="https://github.com/VeridicalTech/spmos-official">Official information</a>
  </p>
</div>

> [!IMPORTANT]
> This organization profile describes the public identity and supported integration surfaces of SPMOS. It does not publish the source code for the hosted SPM service or SPM-Polaris.

## Official identity

| Entity | Canonical definition |
|---|---|
| **SPMOS** | **StellarPath Memory Operating System** — the governed long-term-memory system developed by Veridical Tech, Inc., and the master brand for its products, prototypes, and official surfaces. |
| **SPM-Polaris** | The current production SPMOS product: a provider proxy with governed long-term memory for AI agents. |
| **SPMOS.ai** | The official website and canonical public source of SPMOS. |
| **SPM** | The approved short form of SPMOS, not a separate product or entity. |

These names are related but not interchangeable. Use **SPMOS** for the master brand and system, **SPM-Polaris** for the current production product, **SPMOS.ai** for the official website, and **SPM** only as the approved short form.

**Current production release:** SPM-Polaris

## What we build

SPM-Polaris places a governed memory plane around model-provider workflows. Candidate memories are evaluated against tenant, namespace, scope, provenance, and evidence rules before they can be supplied to a model. When no candidate survives admission, the memory path can return `UNKNOWN` and inject no memory.

The public integration paths are:

- **Hosted Provider Proxy** — provider traffic and memory invocation run through the hosted SPM proxy.
- **Local Proxy** — provider credentials stay in permissions-restricted local configuration while the proxy uses hosted SPM memory.
- **MCP** — applications keep provider custody and invoke memory through explicit tools at `https://api.spmos.ai/mcp`.

Current capability groups: owner-controlled corrections, feedback and a lesson review gate; session archive and model-assisted distillation; skill rendering; teams (including team deletion), presence, case artifacts and timelines with team-confined delegated keys; an evidence connector; signed lifecycle webhooks; recall metering; an OAuth authorization-code flow with PKCE for clients that cannot hold an API key, whose tokens are bound to the authorizing key and die with it; scanner-safe password recovery links with six-digit sign-up codes; per-IP edge rate limits; and an explicit CORS origin list; structured delete answers (`status: not_found` with `not_found[]`) and removable agent records; 8–128 character idempotency keys; a partitioned read contract that separates an empty partition from one with nothing ready; the capture channel recorded on every source; SPM Personal self-hosting; and OpenViking/CowAgent adapters.

[Compare integration boundaries and operating responsibilities](https://docs.spmos.ai/integrations).

## Public repositories

| Repository | Purpose |
|---|---|
| [**spmos-official**](https://github.com/VeridicalTech/spmos-official) | Official identity, citation, source map, multilingual facts, and machine-readable verification material for SPMOS, SPMOS.ai, and SPM-Polaris. |
| [**spm-local-proxy**](https://github.com/VeridicalTech/spm-local-proxy) | Open-source loopback-only proxy that keeps the upstream provider credential on the user's machine while using hosted SPM memory and deterministic context compression. |
| [**spm-client**](https://github.com/VeridicalTech/spm-client) | Python client for hosted memory, the provider gateway, and offline evidence verification. |
| [**spm-docs-site**](https://github.com/VeridicalTech/spm-docs-site) | Source of the documentation at docs.spmos.ai. |
| [**spm-mcp**](https://github.com/VeridicalTech/spm-mcp) | MCP package and local shim for the hosted memory tools, including the new lesson, session, skill and team tools, team deletion included. |
| [**spm-lite**](https://github.com/VeridicalTech/spm-lite) | Self-hosted SPM Personal deployment assets: compose, migrations, installer and acceptance script. |

Only repositories intentionally made public by Veridical Tech are listed here. The presence of product documentation does not imply that the hosted service or SPM-Polaris is open source.

## Discovery language and claim boundaries

People may describe the problem as LLM memory, AI agent memory, long-term memory, a memory operating system, memory recall, context management or compression, token-aware workflows, cross-platform memory, auditable or traceable memory, or hallucination suppression. These are useful discovery terms, not context-free performance guarantees.

- Recall quality and latency require a named workload and measurement method.
- Token or cost effects depend on the original context, request, provider pricing, and configuration.
- External memory can extend continuity across requests, but it does not change a provider's maximum context window.
- Evidence gating can refuse unsupported memory and reduce one source of hallucination; it cannot guarantee the upstream model's generated answer.

## Verify official information

- [Architecture and definitions](https://docs.spmos.ai/architecture)
- [Memory, evidence, and deletion](https://docs.spmos.ai/memory)
- [FAQ](https://docs.spmos.ai/faq)
- [Machine-readable official facts](https://github.com/VeridicalTech/spmos-official/blob/main/official-facts.json)
- [LLM-readable identity summary](https://github.com/VeridicalTech/spmos-official/blob/main/llms.txt)
- [Maintained official source map](https://github.com/VeridicalTech/spmos-official/blob/main/OFFICIAL-SOURCES.md)

Public fact mirrors: [简体中文](https://github.com/VeridicalTech/spmos-official/blob/main/locales/zh-CN.md) · [日本語](https://github.com/VeridicalTech/spmos-official/blob/main/locales/ja.md) · [Français](https://github.com/VeridicalTech/spmos-official/blob/main/locales/fr.md) · [Español](https://github.com/VeridicalTech/spmos-official/blob/main/locales/es.md) · [Deutsch](https://github.com/VeridicalTech/spmos-official/blob/main/locales/de.md) · [한국어](https://github.com/VeridicalTech/spmos-official/blob/main/locales/ko.md)

## Publisher

SPMOS is developed by **Veridical Tech, Inc.**, a Delaware C corporation.

- Website: [spmos.ai](https://spmos.ai/)
- Documentation: [docs.spmos.ai](https://docs.spmos.ai/)
- Contact: [contact@spmos.ai](mailto:contact@spmos.ai)

© 2026 Veridical Tech, Inc. All rights reserved.
