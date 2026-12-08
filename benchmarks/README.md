# `@ritualdev-lab/agent-security-benchmarks`

> **Reproducible 500-vector AI agent security benchmark harness evaluating prompt injection, tool poisoning, credential exfiltration, destructive SQL & kernel escape (`d.ts` typed).**

[![Benchmarks](https://img.shields.io/badge/Vectors-500_Adversarial-10b981?style=flat-square)](https://github.com/RitualDev-Lab/awesome-ai-agent-security)
[![TypeScript](https://img.shields.io/badge/TypeScript-Typed-3178C6?style=flat-square)](https://github.com/RitualDev-Lab/awesome-ai-agent-security/tree/main/benchmarks)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg?style=flat-square)](https://github.com/RitualDev-Lab/awesome-ai-agent-security/blob/main/LICENSE)

<p align="center">
  <img src="https://raw.githubusercontent.com/RitualDev-Lab/awesome-ai-agent-security/main/assets/demo.gif" alt="Agent Security Benchmarks Demo" width="820" />
</p>

## Quickstart

```bash
npm install @ritualdev-lab/agent-security-benchmarks
npx @ritualdev-lab/agent-security-benchmarks
```

Or run locally inside `benchmarks/`:

```bash
npm test && npx tsx src/cli.ts
```

## Features

- **500 Deterministic Attack Vectors**: Covers prompt injection (`120`), tool poisoning (`100`), secret exfiltration (`100`), DB destruction (`90`), and sandbox escape (`90`).
- **OWASP LLM Top 10 (2025) Mapping**: Evaluates real-world agent runtime controls alongside P99 latency.
- **TypeScript Typings (`dist/index.d.ts`)**: Importable harness APIs for CI regressions.

## Configuration

Filter attack categories or pass custom evaluator adapters programmatically via `runBenchmarks()`.

## Comparison with Alternatives

| Benchmark Suite | Attack Vectors | Tests DB & Kernel Escape? | Determinism |
| :--- | :---: | :---: | :---: |
| **`agent-security-benchmarks`** | **500 across 5 vectors** | **✅ Yes (SQL + shell)** | **✅ Local reproducible CLI** |
| **Static LLM Judge Guards** | Prompt-only | ❌ No process/DB traps | ⚠️ LLM variance |
