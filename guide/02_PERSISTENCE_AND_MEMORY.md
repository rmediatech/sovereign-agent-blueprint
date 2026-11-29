# 🧠 Long-Term Memory, Persistence & Causal Scars
## Architectural Guide: `02_PERSISTENCE_AND_MEMORY.md`

> *"A brilliant AI with amnesia is just a smart stranger every morning. True leverage comes from cumulative, permanent memory."*

---

## 🧭 1. The Context Reset Dilemma

Every LLM has a finite context window. Long-running development projects inevitably face context truncation, compacting, or new session boots.

Developers without a persistence strategy suffer from:
1. **Regression Ping-Pong**: The AI fixes a bug in session 1, forgets it in session 3, and reintroduces the exact same bug in session 5.
2. **Setup Exhaustion**: The developer spends the first 15 minutes of every session re-explaining the architecture, tech stack, and conventions.
3. **Bloated Prompts**: Pasting a 10,000-line monolithic prompt into every session clutters the token budget and degrades model reasoning.

---

## 🏛️ 2. The Hard-Doc Persistence Architecture

The Sovereign solution is **declarative, filesystem-backed hard docs**:

```
┌────────────────────────────────────────────────────────────────────────┐
│                        HARD-DOC REPOSITORY TOPOLOGY                    │
├────────────────────────────────────────────────────────────────────────┤
│ • rules/CORE_RULES.md       -> Permanent invariant directives & pillars│
│ • docs/ARCHITECTURE.md      -> Authoritative system state & components │
│ • docs/CAUSAL_SCARS.md      -> Battle-tested failures & forbidden paths│
│ • CHANGELOG.md              -> Engineer-to-engineer root causes & diffs│
│ • skills/                   -> Reusable capability packs & scripts     │
└────────────────────────────────────────────────────────────────────────┘
```

### The Three Sacred Hard-Doc Principles

#### Principle 1: Causal Scars (`SOVEREIGN-SCARS-01`)
Whenever a real-world bug, race condition, or edge failure bites your system in production:
1. Do not merely patch the line and move on.
2. Write a dedicated unit test that reproduces the failure.
3. Record the failure mechanism into your hard-doc memory ledger as a **Causal Scar**:
   ```markdown
   ### SCAR-2026-11-A: WebSocket Infinite Reconnect Death Spiral
   - **Root Cause**: Missing O(1) single-flight guard allowed rapid reconnect timers to spawn duplicate WebSocket instances upon browser reload.
   - **Forbidden Pattern**: `ws.close()` without detaching previous event listeners.
   - **Mandatory Invariant**: Always guard with `if (ws && isConnectingOrOpen(ws)) return;`.
   ```
4. Once recorded in hard docs, the AI reads this invariant before writing future networking code, guaranteeing **zero regressions across sessions**.

#### Principle 2: The Pristine Single-Schema Principle
Never allow your AI to maintain ad-hoc or fragmented mental models of your database or wire protocols. Maintain a single authoritative schema file (e.g. `schema.sql` or `protocol.proto`) that can be wiped and rebuilt atomically in sub-second execution.

#### Principle 3: Engineer-to-Engineer Changelogs (`SOVEREIGN-CHANGELOG-E2E-01`)
Reject lazy corporate changelogs (*"Bug fixes and performance improvements"*).
Every changelog entry written by the AI must specify:
1. **Interface/Module Tag**: e.g. `[Networking/WebSocket]`, `[Database/WAL]`.
2. **Root Cause Dissection**: The physical or state-machine failure mechanism.
3. **Architectural Resolution**: Exact algorithms, timeouts, and state transitions applied.
4. **Empirical Verification**: The specific test suite that proved the fix.

---

## ⚡ 3. Surviving the Worst-Case: Disaster Recovery & Offsite Git Sync

Independent builders must never be vulnerable to hardware death, drive failure, or sudden catastrophic loss.

### The Disaster-Recovery Invariant:
1. **Private Source of Truth**: Keep your primary rules, memory ledgers, and codebase under a dedicated private Git repository.
2. **Automated Sync Script**: Maintain a lightweight POSIX shell script (`sync_to_repo.sh`) that synchronizes local editor rules, custom skills, and documentation into the Git repo and scrubs live secrets (`SOVEREIGN-SANITIZE-01`).
3. **Offsite Redundancy**: Push clean commits at the end of every productive session to an offsite remote (e.g., GitHub, self-hosted Gitea, or a backup VPS).

If your workstation is physically destroyed, you can sit at any terminal in the world, clone your repo, run your bootstrap script, and have your complete sovereign AI partner standing beside you in under 5 minutes.
