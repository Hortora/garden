# Hortora Distribution — Installer, Contributor Pipeline, and Garden Infrastructure

**Date:** 2026-08-04
**Status:** Design approved

---

## Overview

A single installer script sets up the complete Hortora stack for a developer. One command after cloning the garden repo — everything else is automated. Includes automated contributor submissions back to the garden with CI validation and curator review.

```bash
git clone https://github.com/Hortora/garden.git ~/.hortora/garden
~/.hortora/garden/scripts/hortora-setup.sh
```

### Prerequisites

- git
- Java 25+

No Docker, Podman, or Python required.

---

## What Gets Installed

Everything lives under `~/.hortora/`:

| Path | Repo | What it is |
|------|------|------------|
| `~/.hortora/garden` | `Hortora/garden` | Knowledge corpus (git clone, source of truth) |
| `~/.hortora/engine` | `Hortora/engine` | RAG retrieval service (Quarkus app, port 8080) |
| `~/.hortora/grove` | `Hortora/grove` | Analytics + curation dashboard (Quarkus app, port 8090) |
| `~/.hortora/soredium` | `Hortora/soredium` | Skills (synced to `~/.claude/skills/`) |
| `~/.hortora/qdrant/` | — | Qdrant native binary + storage (port 6333) |
| `~/.hortora/models/` | — | ONNX model files (BGE-M3 + reranker, ~90MB) |
| `~/.hortora/stats/` | — | SQLite databases (created by engine at runtime) |
| `~/.hortora/cursors/` | — | Ingestion cursor state (created by engine at runtime) |
| `~/.hortora/logs/` | — | Service log files |

---

## Installer Steps (`hortora-setup.sh`)

```
1.  Detect OS and architecture
    ├── macOS: aarch64-apple-darwin
    └── Linux: x86_64-unknown-linux-musl / aarch64-unknown-linux-musl

2.  Check prerequisites
    └── git, java (25+)

3.  Install Qdrant (native binary — no Docker/Podman)
    ├── Download pre-built binary from qdrant/qdrant GitHub releases
    │   ├── macOS: qdrant-aarch64-apple-darwin.tar.gz
    │   └── Linux: qdrant-x86_64-unknown-linux-musl.tar.gz (or aarch64)
    ├── Extract to ~/.hortora/qdrant/
    ├── Write config (storage path: ~/.hortora/qdrant/storage/, port 6333)
    └── Install service: io.hortora.qdrant (launchd / systemd)

4.  Clone repos (garden already cloned by the user)
    ├── git clone Hortora/engine    → ~/.hortora/engine
    ├── git clone Hortora/grove     → ~/.hortora/grove
    └── git clone Hortora/soredium  → ~/.hortora/soredium

5.  Download ONNX models
    ├── Download BGE-M3 + reranker from Hortora/engine GitHub Release assets
    ├── Extract to ~/.hortora/models/bge-m3/ and ~/.hortora/models/reranker/
    └── Verify checksums (scripts/download-models.sh)

6.  Build apps
    ├── ~/.hortora/engine: ./mvnw package -DskipTests -q
    └── ~/.hortora/grove:  ./mvnw package -DskipTests -q

7.  Install services
    ├── io.hortora.qdrant  — port 6333, KeepAlive/Restart=always
    ├── io.hortora.engine  — port 8080, KeepAlive/Restart=always
    ├── io.hortora.grove   — port 8090, KeepAlive/Restart=always
    └── io.hortora.update  — daily timer (see Auto-update below)

8.  Install skills
    └── python3 ~/.hortora/soredium/scripts/claude-skill sync-local --all -y

9.  Configure Claude Code
    └── Add hortora MCP server to ~/.claude/settings.json mcpServers

10. Set up contributor submission
    ├── Create submissions/<username> branch
    └── Install post-commit hook for auto-push (see Contributor Pipeline)

11. Verify
    ├── Qdrant responding on :6333
    ├── Engine responding on :8080
    ├── Grove responding on :8090
    ├── gardenSearch MCP available
    └── First reconcile triggering (entries being indexed — ~60 min for full corpus)
```

---

## Services

| Service | Port | Lifecycle | Restart |
|---------|------|-----------|---------|
| `io.hortora.qdrant` | 6333 | Persistent | KeepAlive / Restart=always |
| `io.hortora.engine` | 8080 | Persistent | KeepAlive / Restart=always |
| `io.hortora.grove` | 8090 | Persistent | KeepAlive / Restart=always |
| `io.hortora.update` | — | Daily timer (3am) | Calendar interval |

All survive reboots. No manual intervention after install.

---

## Auto-update (`io.hortora.update`)

Daily job that keeps all repos current and rebuilds when source changes:

```
1. git pull --ff-only in all 4 repos (garden, engine, grove, soredium)
2. If engine source changed → ./mvnw package -DskipTests -q → restart engine service
3. If grove source changed  → ./mvnw package -DskipTests -q → restart grove service
4. If soredium changed      → python3 scripts/claude-skill sync-local --all -y
5. Engine's ReconcileScheduler (every 6h) detects new garden entries
   and indexes them automatically via cursor-based change detection
```

New garden entries merged to main by the curator are pulled overnight, indexed at next reconcile, and available in search — no manual action.

---

## Garden Distribution Model

The garden is distributed as a **git clone**. No pre-indexed binary — each machine indexes locally on first startup.

**Why local indexing:**
- Qdrant indexes aren't portable across architectures (ARM vs x86)
- ONNX model output varies by platform (floating-point ordering in SIMD)
- One-time cost (~60 min for 5K entries); after that, daily `git pull` brings a handful of new entries that index in seconds via cursor-based change detection

**ONNX models** (~90MB total for BGE-M3 + reranker) are hosted as GitHub Release assets on `Hortora/engine`. The installer downloads and verifies checksums. No Python, torch, or HuggingFace export step needed by the developer.

---

## Contributor Pipeline

### Branch model

```
main                    ← curator-approved content (what installs pull from)
  └── staging           ← CI-validated submissions waiting for curator review
        ├── PR from submissions/alice
        ├── PR from submissions/bob
        └── PR from submissions/carol
```

### Submission flow

1. Contributor captures an entry (forage CAPTURE in their local garden clone)
2. Post-commit hook pushes to `submissions/<username>` on the garden remote
3. First push opens a PR: `submissions/<username>` → `staging`
4. Subsequent pushes add commits to the same open PR — it accumulates
5. CI runs on each push (GitHub Actions, free tier):
   - `validate_pr.py` on every new/changed `GE-*.md` file
   - Dedup check against `main` branch (title similarity + tag overlap via garden.db, not Qdrant)
   - Auto-label: `validated` if all pass, `needs-fix` if any fail
   - Comment on failures with fix instructions
6. Auto-merge to staging when CI passes and PR has `validated` label
7. Curator promotes staging → main periodically (weekly, or at 20+ new entries)

### Auto-flush threshold

When a PR accumulates 25+ validated entries, CI adds `ready-for-review` label and posts a summary:
```
📦 25 entries ready (12 gotchas, 8 techniques, 5 undocumented)
Domains: jvm (14), tools (6), web (3), python (2)
All validated.
```

### CI workflow (`.github/workflows/validate-submissions.yml`)

Runs on PRs targeting `staging` when `*/GE-*.md` files change:
- `validate_pr.py` for score, format, required fields
- `dedup_check.py` comparing against `main` branch garden.db (Jaccard similarity on titles + tags, threshold 0.8)
- Auto-label and auto-merge on pass

### Contributor hook (installed by `hortora-setup.sh`)

Post-commit hook in `~/.hortora/garden/.git/hooks/post-commit`:
```bash
#!/bin/bash
BRANCH="submissions/$(git config user.name | tr ' ' '-' | tr '[:upper:]' '[:lower:]')"
git push origin HEAD:$BRANCH 2>/dev/null
gh pr list --head "$BRANCH" --base staging --json number --jq length | \
  grep -q 0 && \
  gh pr create --head "$BRANCH" --base staging \
    --title "[$(git config user.name)] garden submissions" \
    --body "Auto-created by hortora-setup"
```

---

## What Lives Where

| Component | Repo |
|-----------|------|
| `hortora-setup.sh` | `Hortora/garden` |
| `validate-submissions.yml` | `Hortora/garden` |
| `dedup_check.py` | `Hortora/garden` |
| `staging` branch | `Hortora/garden` |
| ONNX model release assets | `Hortora/engine` |

---

## Scaling Notes

Git handles thousands of small markdown files well. At 5K files, operations are sub-second. At 50K, use `--filter=blob:none` for shallow clones. At 100K+, consider a different storage model — but that's years away at current growth rates.
