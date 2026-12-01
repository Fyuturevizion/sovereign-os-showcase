# Sovereign-OS

A cryptographically authenticated operating system for autonomous AI agents.

The source is private. This repo is the public description.

## What it is

Sovereign-OS sits between an agent and the tools it wants to use. Every tool call, delegation and identity is signed, scoped, rate-limited, sanitised, audited and content-filtered by deterministic code, before any output reaches the caller. No LLM is on the trust-decision path, so a defence cannot be prompt-injected away.

Two agents on different machines can open a hardened channel over SAMP (Sovereign Agent Messaging Protocol), discover each other from owner-signed directory entries, and settle with signed IOUs. Tor routing is optional.

A Next.js dashboard and a `saos` CLI drive the same gate as the in-process runtime.

## Problem it solves

Most agent runtimes put a model on the path that decides whether a call is allowed. If the model can be talked out of that decision, the gate is gone.

Sovereign-OS keeps those decisions in ordinary code. The model may propose a tool call. The gate accepts or refuses it.

## How it works

Every local call, dashboard or HTTP request, and inbound SAMP request goes through the same gate.

```mermaid
flowchart TD
  Owner[Owner key on disk] -->|signs a scoped certificate| Scout[Scout agent]
  Scout -->|signed tool request| Gate[Tool execution gate]
  CLI[saos CLI] --> Gate
  Dash[Next.js dashboard] --> API[FastAPI server]
  API --> Gate
  Peer[Peer agent over SAMP] --> Gate
  Gate --> Auth[Anti-replay and authorisation]
  Auth --> Rules[Constitution, rate limit, sanitiser]
  Rules --> Run[Execute or queue for human review]
  Run --> Filter[Output filter]
  Filter --> Audit[Tamper-evident audit log]
  Gate --> Tools[Gate-backed tools]
```

The gate-backed tools in the current private tree are `web_search`, `read_file`, `scrape_url`, `send_alert`, `code_execution`, `git_operations`, `analytics_query` and `deploy`. `deploy` is always queued for human review. Each tool is opt-in and, where it would be dangerous without one, requires an allowlist. Tool output is scanned for credentials, canary tokens, system paths and cloud metadata before it returns.

Identity starts with an owner key on disk. The owner signs a delegation chain (owner to orchestrator to scout by default). Signatures are Ed25519, with an optional Ed25519 plus ML-DSA-65 hybrid. Owner-key recovery is k-of-n Shamir, with a Juicebox-style realm path also implemented.

SAMP is a layered messaging protocol: Noise XX handshake, a continuous DH ratchet, owner-signed capability envelopes, and a post-quantum hedge. A request that arrives over SAMP is still run through the receiver's gate.

## Stack

| Layer | What is in use |
| --- | --- |
| Runtime and CLI | Python, `saos` |
| HTTP API | FastAPI, owner-signed bearer tokens |
| Dashboard | Next.js |
| Data and cache | JSONL audit log, Redis (including a HA compose layout) |
| Crypto | Ed25519, optional ML-DSA-65, KZG proofs over BLS12-381 |
| Messaging | SAMP over WebSocket, optional SOCKS5 or Tor |
| Packaging | Docker Compose with hardening policy tests, Kubernetes manifests |

## Status

Private repository `Fyuturevizion/Sovereign-OS`, still being built. Last push observed 30 Nov 2026.

The current tree has a single canonical security path across the CLI, the dashboard, and the in-process runtime. CI covers tests, lint, types, Docker hardening, and a Next.js dashboard build plus an end-to-end smoke. Red-team findings have been fixed with regression tests.
