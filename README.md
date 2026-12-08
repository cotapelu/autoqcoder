# autoqcoder

**Self-Optimizing Prompt Engine for AI Coding Agents**  
Production-ready code generation with continuous evolution.

MIT License • Repository: https://github.com/cotapelu/autoqcoder

---

## Install (Global CLI)

### Cách 1: Từ GitHub Main Branch (khuyên dùng, không cần release/npm registry)
```bash
npm install -g https://github.com/cotapelu/autoqcoder/archive/refs/heads/main.tar.gz
```

### Cách 2: Từ GitHub Release (version cố định)
```bash
npm install -g https://github.com/cotapelu/autoqcoder/releases/download/v3.0.0/autoqcoder-3.0.0.tgz
```

### Cách 3: Local development (clone repo)
```bash
git clone https://github.com/cotapelu/autoqcoder
cd autoqcoder
npm pack
npm install -g ./autoqcoder-3.0.0.tgz
```

---

## Quick Start

Sau khi cài global, vào thư mục dự án của bạn:

```bash
# 1. Copy prompt engine vào project
autoqcoder install

# 2. Khởi tạo evolution framework
autoqcoder init

# 3. Chạy evolution cycle
autoqcoder evolve

# 4. Chạy system audit (10 dimensions)
autoqcoder audit

# 5. Chạy quality gate checks
autoqcoder quality
```

---

## Commands

| Command | Mô tả |
|---------|-------|
| `install` | Copy `AGENTS.md`, `AUTO-CONTINUE.md`, `GOAL.md`, `skills/` vào project hiện tại |
| `init` | Kiểm tra files đã sẵn sàng, báo ready |
| `evolve` | Chạy evolution cycle: đọc rules, update docs, gợi ý commit |
| `audit` | Chạy system audit 10 dimensions (từ AGENTS.md Section 8) |
| `quality` | Kiểm tra quality gates: line counts, sections, secrets |

---

## Files Installed Into Your Project

Sau `autoqcoder install`, project của bạn có:

```
your-project/
├── AGENTS.md              # Self-Optimizing Prompt Engine (v3.0) - Văn bản luật chính
├── AUTO-CONTINUE.md       # Autonomous Continuous Improvement Workflow (v3.0)
├── GOAL.md                # Evolution goals, success criteria, roadmap (v3.3)
├── skills/                # 14 Skill definitions
│   ├── angular-modular-architect/
│   ├── backend-db-pattern/
│   ├── code-review/
│   ├── dotnet-modular-architect/
│   ├── erp-architect/
│   ├── go-architect/
│   ├── iam-platform-layer/
│   ├── prompt-craft/      # Lauren Poteto's 8 principles + 12 prompts
│   ├── python-architect/
│   ├── react-architect/
│   ├── rust-architect/
│   ├── AUDIT.md
│   ├── PUSHGUIDE.md
│   └── TESTRULE.md
└── ... (your existing project files)
```

**Lưu ý:** Không copy `docs/`, `MATE.md`, `SELF-AUDIT.md`, `README.md`, `LICENSE` — những file đó chỉ dùng cho autoqcoder framework tự tiến hóa.

---

## Quality Gates (Trước mọi commit)

- Functions ≤20 lines (business), ≤50 lines (UI)
- Cyclomatic complexity ≤10
- No 5+ duplicate lines
- 100% error handling (public API)
- 100% input validation (external)
- No hardcoded secrets
- Testable (no direct DB/network in business logic)
- Coverage ≥80% (if tests exist)
- All tests pass
- Documentation updated

---

## Evolution Cycle (Mỗi vòng bắt buộc)

1. Đọc **TẤT CẢ** skill files trong `skills/`
2. Sync terminology giữa `AGENTS.md` và `skills/`
3. Update YAML frontmatter trên mọi `SKILL.md`
4. Đảm bảo mỗi `SKILL.md` có `Output Format` + `Khi nào dùng`
5. Update cross-reference table (`AGENTS.md` Section 13.1)
5. Evolve outdated/missing skill files
6. Update `docs/AGENT_METRICS.md`, `AGENT_PROFILE.md`, `EVOLUTION.md`
7. Verify quality gate ≥90/100
8. Verify skills metadata consistency 100%
9. `git add -A && git commit -m "chore: evolution round N - <description>"`

---

## Skills (14 total)

| Skill | Domain | AGENTS.md Section |
|-------|--------|-------------------|
| `angular-modular-architect` | Frontend Angular | 11 |
| `react-architect` | Frontend React | 11 |
| `go-architect` | Backend Go | 12 |
| `python-architect` | Backend Python | 12 |
| `rust-architect` | Backend Rust | 12 |
| `dotnet-modular-architect` | Backend .NET | 12 |
| `erp-architect` | Fullstack ERP | 11-12 |
| `backend-db-pattern` | Database (4 Steps) | 7 |
| `iam-platform-layer` | IAM Platform | 9 |
| `code-review` | Code Review | 8, 16 |
| `system-audit` | System Audit | 8 |
| `push-guide` | 27-Gate Pipeline | 15 |
| `test-rule` | Test Generation | 7 |
| `prompt-craft` | Prompt Craft (Lauren Poteto) | 6.4, 13.1 |

---

## Architecture

### Core Philosophy
- **Read before write** — Explore → Understand → Code
- **Correctness over speed** — No partial/hacky solutions
- **Simplicity first** — If 200 lines can be 50, rewrite
- **Test-first** — Write failing test → Implement → Pass → Refactor
- **Surgical changes** — Touch only what you must
- **Evidence-based** — Verify with real data, not assumptions

### Key Frameworks Integrated
- **Quality Framework** (12 anti-patterns, metrics, devil's advocate)
- **System Audit** (10 dimensions, STRIDE+DREAD, test cases)
- **27-Gate Pipeline** (Source hygiene → Production release)
- **Compliance** (GDPR, HIPAA, PCI-DSS, SOX, COPPA)
- **Cost Optimization** (Cloud right-sizing, tagging, serverless)
- **Legacy Integration** (Strangler Fig, dual-write, versioning)
- **Concurrency Analysis** (Happens-before, deadlock avoidance)

---

## Project Structure (Autoqcoder Repo)

```
autoqcoder/
├── AGENTS.md              # Prompt Engine v3.0 (586 lines, 19 sections)
├── AUTO-CONTINUE.md       # Autonomous Workflow v3.0
├── GOAL.md                # Evolution goals v3.3
├── MATE.md                # Archive of source materials (mate/)
├── SELF-AUDIT.md          # Deep content validation template
├── autoqcoder-3.0.0.tgz   # Release tarball for npm install -g
├── bin/autoqcoder.js      # CLI entry point
├── docs/
│   ├── AGENT_METRICS.md   # Performance tracking
│   ├── AGENT_PROFILE.md   # Self-awareness, weaknesses
│   └── EVOLUTION.md       # Roadmap, trajectory
├── skills/                # 14 skill definitions
│   ├── */SKILL.md         # Domain-specific skills
│   ├── AUDIT.md
│   ├── PUSHGUIDE.md
│   └── TESTRULE.md
├── package.json
└── LICENSE
```

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

## Links

- **Repository**: https://github.com/cotapelu/autoqcoder
- **Issues**: https://github.com/cotapelu/autoqcoder/issues
- **Releases**: https://github.com/cotapelu/autoqcoder/releases