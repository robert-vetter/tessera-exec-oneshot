# tessera-exec-oneshot

This repository is the **sandbox target** for [Tessera](https://github.com/robert-vetter/tessera)'s
Milestone-15 **real-execution one-shot**: the single, maintainer-approved GitHub issue
that Tessera — a trust layer for enterprise AI agents — actually files.

Every value in that issue traces to a verifier-passing claim grounded in real CI
evidence; the send is approval-gated, best-effort idempotent (ADR 0026), and recorded
as a scrubbed, committed `ExecutionReceipt` in the main repository
(`data/execution/`). This repo exists so the one real side effect lands somewhere
harmless, public, and verifiable.
