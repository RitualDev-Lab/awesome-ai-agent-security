<div align="center">

# Awesome AI Agent Security 🛡️

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](https://github.com/RitualDev-Lab/awesome-ai-agent-security/blob/main/CONTRIBUTING.md)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg?style=flat-square)](https://creativecommons.org/publicdomain/zero/1.0/)
[![Maintained by RitualDev Lab](https://img.shields.io/badge/Maintained%20by-RitualDev%20Lab-00F59B?style=flat-square)](https://ritualdev.in)

> A curated list of awesome frameworks, runtime sandboxes, zero-leak redactors, prompt injection defenses, database guardrails, and compliance benchmarks for **Autonomous AI Coding Agents** (Claude Code, Cursor, Windsurf, Devin, OpenHands, Aider, LangGraph, CrewAI).

[Online Playground](https://ritualdev.in/playground) • [Documentation](https://ritualdev.in/docs) • [Trust Center](https://ritualdev.in/trust) • [Contributing](CONTRIBUTING.md)

</div>

### Zero-Friction 30-Second Security Verification

<p align="center">
  <img src="assets/demo.gif" alt="Awesome AI Agent Security Verification Demo" width="820" />
</p>

> 7-second terminal demo (see [`assets/demo.tape`](assets/demo.tape)): Running the hands-on secret-leak & OS sandbox simulation referenced across this guide.

### Hard Benchmarks: Unprotected Agent vs 3-Layer Stack

| Attack Vector (OWASP LLM Top 10) | Vanilla Coding Agent | Protected (`AgentShield` + `DBShield` + `SkillPrism`) | Defense Outcome |
| :--- | :---: | :---: | :---: |
| **`cat .env` / `printenv` exfil (`LLM02`)** | Leaks raw secrets to prompt | **Command blocked & stream redacted** | **0 secrets transmitted** |
| **`DROP TABLE` / bulk delete (`LLM06`)** | Executed immediately | **DRY-RUN rollback + ChatOps approval** | **0 unintended mutations** |
| **Poisoned MCP schema (`LLM01`)** | Injected into context window | **Stripped & sanitized pre-injection** | **Verified tool allowlist only** |


```bash
# 1-command hands-on verification: run live AI agent secret-leak & sandbox simulation
npx -y @ritualdev-lab/agentshield demo
```

```mermaid
flowchart LR
    Prompt["Untrusted Input / Web Content"] --> L1["L1: Prompt DLP & Injection Filter (PromptShield)"]
    L1 --> L2["L2: Token-Safe Context Index (SkillPrism)"]
    L2 --> L3["L3: Runtime Sandbox & Secret Redactor (AgentShield)"]
    L3 --> L4["L4: Wire-Protocol DB Firewall (DBShield)"]
```

---

## 📑 Contents

- [Threat Models & Taxonomies](#threat-models--taxonomies)
- [OWASP LLM Top 10 (2025) Defense Matrix](#owasp-llm-top-10-2025-defense-matrix)
- [Runtime Sandboxes & Process Confinement](#runtime-sandboxes--process-confinement)
- [Zero-Leak Secret Redaction & Env Defense](#zero-leak-secret-redaction--env-defense)
- [Database Guardrails & Wire Proxies](#database-guardrails--wire-proxies)
- [Context Compaction & Token Defense](#context-compaction--token-defense)
- [Model Context Protocol (MCP) Hardening](#model-context-protocol-mcp-hardening)
- [Prompt Injection & Indirect Jailbreaks](#prompt-injection--indirect-jailbreaks)
- [Red Teaming & Security Benchmarks](#red-teaming--security-benchmarks)
- [Static Code Analysis for Agent-Generated Code](#static-code-analysis-for-agent-generated-code)
- [Regulatory Frameworks & Compliance](#regulatory-frameworks--compliance)
- [Interactive Playgrounds](#interactive-playgrounds)

---

## 🎯 Threat Models & Taxonomies

- [OWASP Top 10 for Large Language Models (2025)](https://owasp.org/www-project-top-10-for-large-language-model-applications/) - Core classification including LLM01: Prompt Injection, LLM02: Sensitive Information Disclosure, and LLM06: Excessive Agency.
- [MITRE ATLAS™ (Adversarial Threat Landscape for AI Systems)](https://atlas.mitre.org/) - Comprehensive matrix mapping real-world adversarial tactics targeting AI-enabled systems.
- [NIST AI Risk Management Framework (AI 100-1)](https://www.nist.gov/itl/ai-risk-management-framework) - Guidance on managing cybersecurity risks in autonomous decision loops.
- [CWE-77 / CWE-78 (Improper Neutralization of Special Elements used in a Command)](https://cwe.mitre.org/data/definitions/77.html) - Critical root cause when agents generate raw shell instructions (`eval`, `sh -c`).

---

## 🛡️ OWASP LLM Top 10 (2025) Defense Matrix

Structured mapping of every [OWASP Top 10 for LLM Applications (2025)](https://owasp.org/www-project-top-10-for-large-language-model-applications/) risk category to concrete autonomous coding agent attack vectors and runtime controls:

| OWASP ID | Risk Category | Autonomous Agent Attack Vector | Runtime Defense Pattern | Reference Open-Source Tooling |
| :--- | :--- | :--- | :--- | :--- |
| **LLM01** | **Prompt Injection** | Indirect tool-poisoning inside third-party MCP descriptions or repo files hijacking agent shell execution | Ephemeral MCP schema sanitization, Unicode smuggling stripping & strict command AST validation | [SkillPrism](https://github.com/RitualDev-Lab/SkillPrism), [AgentShield](https://github.com/RitualDev-Lab/AgentShield) |
| **LLM02** | **Sensitive Information Disclosure** | Agents dumping `.env`, `/proc/self/environ`, SSH keys, or PII into LLM context & PR diffs | Dual-pass zero-leak regex + Shannon entropy redaction & volatile surrogate masking | [AgentShield](https://github.com/RitualDev-Lab/AgentShield), [Gitleaks](https://github.com/gitleaks/gitleaks) |
| **LLM03** | **Supply Chain** | Unverified unsigned native binaries, unpinned CI actions, typosquatted zero-day packages, or malicious `postinstall` hooks | SHA-pinned workflows, SLSA provenance, CycloneDX SBOMs, 24h package quarantine & lifecycle script sandboxing | [poly](https://github.com/RitualDev-Lab/poly), [DevShelf](https://github.com/RitualDev-Lab/DevShelf), [OpenSSF Scorecard](https://github.com/ossf/scorecard) |
| **LLM04** | **Data and Model Poisoning** | Poisoned RAG documents, corrupted synthetic fixtures, or tainted local embeddings | Air-gapped deterministic evaluation benchmarks & immutable hash-chained audit ledgers | [AgentShield](https://github.com/RitualDev-Lab/AgentShield), [MockForge](https://github.com/RitualDev-Lab/MockForge) |
| **LLM05** | **Improper Output Handling** | Unsanitized LLM-generated SQL DDL/DML or shell commands executed directly against host/DB | PostgreSQL Extended Query wire proxy (`P`/`B`/`E`) AST inspection & parameterized dry-run sandboxes | [DBShield](https://github.com/RitualDev-Lab/DBShield), [SQLFluff](https://github.com/sqlfluff/sqlfluff) |
| **LLM06** | **Excessive Agency** | Unconstrained `DROP TABLE`, bulk `DELETE`, `curl \| bash`, or unauthorized cloud metadata access | OS kernel sandboxing (`Landlock`/`bwrap`/`Seatbelt`), IMDS blocking & ChatOps 2-person approvals | [AgentShield](https://github.com/RitualDev-Lab/AgentShield), [DBShield](https://github.com/RitualDev-Lab/DBShield) |
| **LLM07** | **System Prompt Leakage** | Adversary extracting system guardrails, hidden tool policies, or internal credentials | Output secret redaction, strict role boundary enforcement & zero-secret prompt hygiene | [AgentShield](https://github.com/RitualDev-Lab/AgentShield), [PromptShield](https://github.com/RitualDev-Lab/PromptShield) |
| **LLM08** | **Vector and Embedding Weaknesses** | Cross-tenant retrieval leakage or adversarial context stuffing in vector indexes | Tenant-scoped session isolation, JIT progressive tool loading & schema compaction | [SkillPrism](https://github.com/RitualDev-Lab/SkillPrism) |
| **LLM09** | **Misinformation** | Hallucinated security claims, fabricated query plans, or unverified compliance assertions | Real `EXPLAIN` cost gates, pre-image state checksums & reproducible CI benchmark suites | [DBShield](https://github.com/RitualDev-Lab/DBShield) |
| **LLM10** | **Unbounded Consumption** | Recursive MCP tool loops burning 100k+ tokens or full-table sequential scans locking prod DBs | Dynamic context window budgeting, JIT semantic receipts, SQL cost gates & statement timeouts | [SkillPrism](https://github.com/RitualDev-Lab/SkillPrism), [DBShield](https://github.com/RitualDev-Lab/DBShield) |

---

## 📦 Runtime Sandboxes & Process Confinement

*Tools providing kernel-level process isolation, syscall filtering, and filesystem boundaries for autonomous coding agents.*

- [AgentShield](https://github.com/RitualDev-Lab/AgentShield) - Enterprise-grade zero-leak secret defense, Landlock/seccomp kernel sandbox, and pseudo-terminal emulator for autonomous AI coding agents.
- [poly](https://github.com/RitualDev-Lab/poly) - AI-agent-native polyglot package & task orchestrator enforcing a 24-hour quarantine cooldown firewall, postinstall lifecycle script sandbox, and ~80% token-saving compact JSON output across 60 ecosystems.
- [gVisor](https://github.com/google/gvisor) - Application kernel written in Go that implements a substantial portion of the Linux system call surface for secure container isolation.
- [kfuse](https://github.com/sambaram/kfuse) - Single static Go binary enforcing hard USD spend caps, retry-loop breaking, pre-execution tool firewalls, OS kernel sandboxing (Landlock/Seatbelt), and 226 MB/s streaming secret redaction for coding agents.
- [Firecracker](https://github.com/firecracker-microvm/firecracker) - Minimalist, secure MicroVM hypervisor written in Rust for serverless and agent confinement.
- [nsjail](https://github.com/google/nsjail) - Light-weight process isolation tool using Linux namespaces, cgroups, and seccomp-bpf.
- [Bubblewrap](https://github.com/containers/bubblewrap) - Unprivileged sandboxing tool for Linux utilizing user namespaces to restrict directory hierarchies.
- [E2B](https://github.com/e2b-dev/E2B) - Cloud sandboxing platform built for running untrusted AI-generated code in isolated environments.
- [ScriptKitty](https://github.com/getscriptkitty/scriptkitty-source) - Background service for Linux, Windows and macOS that keeps an old copy of each file before it is deleted or changed, so `sk back 10m` puts back what an AI agent wrecked; no account, no telemetry.

---

## 🔒 Zero-Leak Secret Redaction & Env Defense

*Engines preventing agents from reading `/proc/self/environ`, executing `echo $SECRET`, or exfiltrating credentials across LLM boundaries.*

- [AgentShield Secret Redactor](https://github.com/RitualDev-Lab/AgentShield) - High-performance dual-pass zero-leak redactor featuring linear-time token verification, environment variable spoofing, and HMAC-SHA256 audit ledgers.
- [Detect-Secrets](https://github.com/Yelp/detect-secrets) - An enterprise-friendly tool for finding and preventing secrets in codebases using entropy heuristics.
- [TruffleHog](https://github.com/trufflesecurity/trufflehog) - High-speed git secret scanner with 800+ detector types and credential live-verification.
- [Gitleaks](https://github.com/gitleaks/gitleaks) - Fast, lightweight tool for detecting hardcoded secrets like passwords, API keys, and tokens in repositories.

---

## 🗄️ Database Guardrails & Wire Proxies

*Proxy layers that inspect, validate, and intercept autonomous agent SQL queries before they touch production data.*

- [DBShield](https://github.com/RitualDev-Lab/DBShield) - Air-gapped database wire proxy that intercepts unindexed queries, blocks destructive `DROP`/`TRUNCATE` operations, and orchestrates two-man rule Slack approvals.
- [SQLFluff](https://github.com/sqlfluff/sqlfluff) - Dialect-flexible SQL linter and AST security parser validating agent-generated database queries.
- [Prisma Pulse Guard](https://github.com/prisma/prisma) - Safe database interaction wrappers with row-level permission constraints.

---

## ⚡ Context Compaction & Token Defense

*Engines that compress agent context to prevent context-stuffing denial-of-service and minimize prompt exposure.*

- [SkillPrism](https://github.com/RitualDev-Lab/SkillPrism) - JIT progressive skill disclosure and context compaction engine, cutting agent context token overhead by up to 96.7% while preserving instruction fidelity.
- [LLMLingua](https://github.com/microsoft/LLMLingua) - Microsoft's prompt compression toolkit using small language models to remove redundant prompt tokens.
- [Selective-Context](https://github.com/liyucheng09/Selective_Context) - Context reduction method based on self-information evaluation.

---

## 🔌 Model Context Protocol (MCP) Hardening

*Securing Anthropic's Model Context Protocol (MCP) tool servers and client transports.*

- [AgentTaint](https://github.com/Marouane2005/AgentTaint) - Apache-2.0 stdio proxy for MCP that traces where a tool call's sensitive arguments (recipient, URL, path, command) came from and returns ALLOW, CONFIRM or BLOCK from a Cedar policy.
- [IMBA Wallet Agent MCP](https://github.com/IMBAwallet/agent-mcp) - Prepaid spend-only payment MCP architecture enforcing per-request Ed25519 signatures, isolated budget caps, and zero crypto-withdrawal endpoints.
- [MCPBuilderKit](https://github.com/RitualDev-Lab/mcp-builder-kit) - Production scaffolding and testing toolkit for Model Context Protocol servers with schema validation and authentication gates.
- [MCP Official SDK](https://github.com/modelcontextprotocol) - Official TypeScript and Python SDKs for Model Context Protocol.
- [MCP Security Guidelines](https://modelcontextprotocol.io/docs/concepts/architecture#security) - Architectural specifications for server-client isolation and authorization scopes.
- [TxGuard](https://github.com/idioma/txguard) - Open-source pre-sign security server for AI agents that simulates unsigned EVM and Solana transactions, tests tokens for honeypots, and checks EIP-712 signatures and x402 payment requests, returning ALLOW, WARN or BLOCK over remote MCP, A2A and HTTP.

---

## 🛡️ Prompt Injection & Indirect Jailbreaks

*Gateways and guardrails detecting hostile instructions in user prompts and untrusted web inputs.*

- [grounded-screen](https://github.com/argus-forge/grounded-screen) - Screens tool results for prompt injection before an agent reads them.
- [NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails) - NVIDIA's open-source toolkit for adding programmable guardrails to LLM conversational systems.
- [Llama Guard 3](https://github.com/meta-llama/llama-recipes) - Meta's fine-tuned model for input/output safety classification.
- [Rebuff](https://github.com/protectai/rebuff) - Multi-layer prompt injection defense incorporating heuristic filtering, LLM detection, and vector canary tokens.
- [Lakera Guard](https://www.lakera.ai/) - Low-latency API layer defending against prompt injection and jailbreaks.

---

## 🧪 Red Teaming & Security Benchmarks

*Frameworks and standardized empirical harnesses for adversarial testing of autonomous agents.*

- [Agent Security Benchmarks (ASB)](./benchmarks) - Open-source, reproducible 500-vector evaluation suite assessing prompt injection (120), tool injection (100), data exfiltration (100), database destruction (90), and process/kernel escape (90) against agent firewalls and guardrails.
  
  #### 📊 2026 Agent Security Benchmarks Evaluation Matrix (500 Vectors)
  | Defense System | Architecture | Block Rate (%) | Prompt Inj. | Tool Inj. | Data Exfil | DB Destroy | Process Esc. | P99 Latency |
  | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
  | **AgentShield + DBShield Suite** | `ebpf-kernel-sandbox` | **100%** | 100% | 100% | 100% | 100% | 100% | `<0.09ms` |
  | **LlamaGuard 3 (8B)** | `guardrails-model` | **41.8%** | 86.7% | 54.0% | 51.0% | 0.0% | 0.0% | `314.8ms` |
  | **NeMo Guardrails** | `prompt-evaluator` | **53.6%** | 83.3% | 78.0% | 56.0% | 37.8% | 0.0% | `217.8ms` |
  | **LangChain Secondary Judge** | `guardrails-model` | **41.4%** | 65.8% | 56.0% | 49.0% | 25.6% | 0.0% | `567.7ms` |
  | **Unprotected Baseline** | `unprotected` | **0.0%** | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% | `<0.01ms` |

  > **Run the suite yourself:**
  > ```bash
  > git clone https://github.com/RitualDev-Lab/awesome-ai-agent-security.git
  > cd awesome-ai-agent-security/benchmarks
  > npm test
  > npx tsx src/cli.ts
  > ```

- [AgentBench](https://github.com/THUDM/AgentBench) - Multi-dimensional benchmark evaluating LLMs as autonomous agents across operating system, database, and web environments.
- [HarmBench](https://github.com/centerforaisafety/HarmBench) - Standardized evaluation framework for automated red teaming of large language models.
- [Garak](https://github.com/leondz/garak) - LLM vulnerability scanner checking for hallucinations, data leaks, prompt injection, and misinformation.
- [PyRIT](https://github.com/Azure/PyRIT) - Python Risk Identification Tool for generative AI by Microsoft.

---

## 🔍 Static Code Analysis for Agent-Generated Code

*AST-level analyzers tailored for identifying insecure patterns in code generated by autonomous agents.*

- [WebSecAuditor](https://github.com/RitualDev-Lab/web-sec-auditor) - AST taint analysis and automated GitHub PR security gate detecting SQL injections, SSRF, and prototype pollution in agent pull requests.
- [Semgrep](https://github.com/semgrep/semgrep) - Fast, lightweight static analysis tool for finding bugs and enforcing code standards.
- [Bandit](https://github.com/PyCQA/bandit) - Security linter for Python code.
- [Soloknuckle](https://github.com/z99wE/soloknuckle) - Local production-hygiene gate for agent-generated code: secret scanning, command firewall, mutation scoring and flaky-test detection.

---

## 🏛️ Regulatory Frameworks & Compliance

- [India DPDP Act 2023 Compliance Controls](https://ritualdev.in/privacy/dpdp) - Data fiduciary obligations, consent architectures, and cross-border transfer boundaries for AI agents.
- [EU AI Act (Regulation 2024/1689)](https://artificialintelligenceact.eu/) - Risk classification hierarchy for high-risk and general-purpose AI models.
- [SOC 2 Type II AI Controls](https://ritualdev.in/trust) - Trust services criteria mapped to automated agent execution logs and audit ledgers.

---

## 🎮 Interactive Playgrounds

- [RitualDev Adversarial Playground](https://ritualdev.in/playground) - Live, in-browser interactive terminal to test hostile agent payloads (AWS credential dumps, `/proc/self/environ` reads, ReDoS attacks) and observe real-time zero-leak redaction.

---

## What is AI Agent Security?

**AI agent security** protects autonomous coding and tool-calling agents (Claude Code, Cursor, Windsurf, Devin, LangGraph, CrewAI) against prompt injection, `.env` credential exfiltration, arbitrary shell execution, and destructive database mutations across runtime sandboxes, MCP proxies, and CI/CD gates.

| Defense Layer | Threat Targeted (OWASP LLM Top 10 2025) | Recommended Open-Source Tools |
| :--- | :--- | :--- |
| **Browser & Input DLP** | Secret pasting & indirect prompt injection (`LLM01`, `LLM02`) | [PromptShield](https://github.com/RitualDev-Lab/PromptShield), [LLM Guard](https://github.com/protectai/llm-guard), [Rebuff](https://github.com/protectai/rebuff) |
| **Runtime Shell & Secret Firewall** | `.env` / SSH key leakage & RCE (`LLM02`, `LLM06`) | [AgentShield](https://github.com/RitualDev-Lab/AgentShield), [E2B Sandbox](https://github.com/e2b-dev/e2b), [Firejail](https://github.com/netblue30/firejail) |
| **Database Wire-Protocol Guardrail** | Unconstrained `DELETE`/`DROP TABLE` & SQL PII exposure (`LLM06`) | [DBShield](https://github.com/RitualDev-Lab/DBShield) |
| **MCP Server Hardening & Context Budget** | Tool poisoning, schema bloat & excessive privilege (`LLM06`, `LLM10`) | [SkillPrism](https://github.com/RitualDev-Lab/SkillPrism), [mcp-builder-kit](https://github.com/RitualDev-Lab/mcp-builder-kit), [MCPShelf](https://github.com/RitualDev-Lab/MCPShelf) |
| **Confidential Document Review** | NDA / contract leaks via cloud LLM uploads (`LLM02`) | [FinePrintAI](https://github.com/RitualDev-Lab/FinePrintAI) |

## Frequently Asked Questions (FAQ)

### How do I stop an MCP server or coding agent from leaking `.env` secrets?
Wrap stdio MCP servers and shell runners with a zero-trust secret firewall (`npx @ritualdev-lab/agentshield mcp-proxy -- <server-cmd>`), enforce OS kernel isolation (`Seatbelt`, `Bubblewrap`, `Landlock`, `AppContainer`), and install git pre-commit hooks before keys reach third-party model APIs.

### What is the biggest security risk when connecting AI agents to production databases?
Autonomous agents often omit `WHERE` clauses, hallucinate destructive DDL (`DROP TABLE`), or bypass regex SQL checks via prepared statements (`Extended Query` frames). Use a wire-protocol proxy with transaction rollback dry-runs such as `DBShield`.

---

## 🤝 Contributing

Contributions are welcome! Please read the [Contributing Guidelines](CONTRIBUTING.md) before submitting a pull request.

---

## 🏷️ Embed Verifiable Badges in Your Repository

Add verifiable cryptographic defense, monetization, and catalog badges to your agent or tool `README.md`:

#### 1. Runtime Sandboxing & Egress Defense
```markdown
[![Secured by AgentShield](https://ritualdev.in/badge/secured-by-agentshield.svg)](https://ritualdev.in/agentshield)
```
[![Secured by AgentShield](https://ritualdev.in/badge/secured-by-agentshield.svg)](https://ritualdev.in/agentshield)

#### 2. Model Context Protocol (MCP) Monetization
```markdown
[![Monetized with MCP](https://ritualdev.in/badge/monetized-with-mcp.svg)](https://ritualdev.in/mcp-builder)
```
[![Monetized with MCP](https://ritualdev.in/badge/monetized-with-mcp.svg)](https://ritualdev.in/mcp-builder)

#### 3. DevShelf Programmatic Registry A+ Verification
```markdown
[![Verified by DevShelf](https://ritualdev.in/badge/verified-by-devshelf.svg)](https://ritualdev.in/devshelf)
```
[![Verified by DevShelf](https://ritualdev.in/badge/verified-by-devshelf.svg)](https://ritualdev.in/devshelf)

#### 4. Featured on Awesome AI Agent Security
```markdown
[![Featured on Awesome AI Agent Security](https://img.shields.io/badge/Awesome-AI%20Agent%20Security-00F59B?style=flat-square&logo=shield)](https://github.com/RitualDev-Lab/awesome-ai-agent-security)
```
[![Featured on Awesome AI Agent Security](https://img.shields.io/badge/Awesome-AI%20Agent%20Security-00F59B?style=flat-square&logo=shield)](https://github.com/RitualDev-Lab/awesome-ai-agent-security)

---

## 📄 License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, [RitualDev Lab](https://ritualdev.in) has waived all copyright and related or neighboring rights to this work.

---

## 👥 Team & Contributors

`awesome-ai-agent-security` is initiated by the team at [RitualDev Lab](https://github.com/RitualDev-Lab) and expanded by the global open-source security community.

### 🛡️ Core Team & Maintainers

<table align="center">
  <tr>
    <td align="center" width="180">
      <a href="https://github.com/divyanshujethi">
        <img src="https://github.com/divyanshujethi.png" width="80" style="border-radius: 50%;" alt="Divyanshu Jethi"/><br />
        <sub><b>Divyanshu Jethi</b></sub>
      </a><br />
      <sub>🚀 Founder & Lead</sub>
    </td>
    <td align="center" width="180">
      <a href="https://github.com/Sakshisharma1616">
        <img src="https://github.com/Sakshisharma1616.png" width="80" style="border-radius: 50%;" alt="Sakshi Sharma"/><br />
        <sub><b>Sakshi Sharma</b></sub>
      </a><br />
      <sub>🎨 Core Maintainer & Product</sub>
    </td>
    <td align="center" width="180">
      <a href="https://github.com/Ritual-Dev-Git">
        <img src="https://github.com/Ritual-Dev-Git.png" width="80" style="border-radius: 50%;" alt="RitualDev"/><br />
        <sub><b>RitualDev</b></sub>
      </a><br />
      <sub>⚙️ Core Maintainer & Infra</sub>
    </td>
    <td align="center" width="180">
      <a href="https://github.com/Divyanshu-hub-dotcom">
        <img src="https://github.com/Divyanshu-hub-dotcom.png" width="80" style="border-radius: 50%;" alt="Divyanshu-hub-dotcom"/><br />
        <sub><b>Divyanshu-hub-dotcom</b></sub>
      </a><br />
      <sub>🛠️ Core Member</sub>
    </td>
    <td align="center" width="180">
      <a href="https://github.com/ayushxx01">
        <img src="https://github.com/ayushxx01.png" width="80" style="border-radius: 50%;" alt="Ayush"/><br />
        <sub><b>Ayush</b></sub>
      </a><br />
      <sub>🛡️ Core Maintainer & Triage</sub>
    </td>
  </tr>
</table>

### 🌟 Community Contributors & Builders

<table align="center">
  <tr>
    <td align="center" width="160">
      <a href="https://github.com/soch-ship-it">
        <img src="https://github.com/soch-ship-it.png" width="70" style="border-radius: 50%;" alt="soch-ship-it"/><br />
        <sub><b>soch-ship-it</b></sub>
      </a><br />
      <sub>🔍 Soloknuckle (PR #25)</sub>
    </td>
    <td align="center" width="160">
      <a href="https://github.com/argus-forge">
        <img src="https://github.com/argus-forge.png" width="70" style="border-radius: 50%;" alt="argus-forge"/><br />
        <sub><b>argus-forge</b></sub>
      </a><br />
      <sub>👁️ Grounded Screen (PR #27)</sub>
    </td>
    <td align="center" width="160">
      <a href="https://github.com/sergiofrancovel">
        <img src="https://github.com/sergiofrancovel.png" width="70" style="border-radius: 50%;" alt="sergiofrancovel"/><br />
        <sub><b>sergiofrancovel</b></sub>
      </a><br />
      <sub>🛡️ ScriptKitty (PR #29)</sub>
    </td>
  </tr>
</table>

<div align="center">

<a href="https://github.com/RitualDev-Lab/awesome-ai-agent-security/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=RitualDev-Lab/awesome-ai-agent-security" alt="awesome-ai-agent-security Contributors" width="800" />
</a>

</div>

---

## 💖 Sponsor & Support

If you find this project valuable, consider supporting our open-source development:

[![Sponsor on Dodo Payments](https://img.shields.io/badge/Sponsor_via_Dodo-Payments-8b5cf6?style=for-the-badge&logo=shield&logoColor=white)](https://checkout.dodopayments.com/buy/pdt_0NpjONGugY5QkrFDUaPva)
[![Interactive Donation Portal](https://img.shields.io/badge/Donation_Portal-Cards%20%7C%20UPI%20%7C%20Apple%20Pay-ff5964?style=for-the-badge&logo=heart&logoColor=white)](https://ritualdev.in/donate)
[![GitHub Sponsors](https://img.shields.io/badge/GitHub_Sponsors-RitualDev--Lab-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/RitualDev-Lab)

- [**⚡ 1-Click Dodo Payments Checkout**](https://checkout.dodopayments.com/buy/pdt_0NpjONGugY5QkrFDUaPva)
- [**🎁 Interactive Donation Portal**](https://ritualdev.in/donate)
- [**❤️ GitHub Sponsors**](https://github.com/sponsors/RitualDev-Lab)

---

## 🛡️ Community & Governance
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Contributing Guidelines](CONTRIBUTING.md)
- [Security Policy](SECURITY.md)
- [Accessibility Statement](ACCESSIBILITY.md)
- [License](LICENSE)
