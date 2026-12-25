# antislop-kit

Minimal, universal Agent Skills (`SKILL.md`, 220–342 words each) to cut bloat in code, writing (English and Indonesian), and web UI with low context overhead for lightweight or free-tier models.

## Skills Included

| Skill | Size | Purpose |
|---|---|---|
| `antislop-code` | 220 words | Minimal diffs, no unrequested abstractions/files/deps, honest verification |
| `antislop-docs` | 342 words | Cleaner reports, academic docs, READMEs, and prose (EN/ID) with no-fabrication guard |
| `antislop-ui` | 287 words | Restrained, accessible, responsive UI with concrete defaults instead of AI templates |

## Installation

### OpenCode v2 and Google Antigravity (shared global path)
Clone this repository, enter the folder, then symlink the skills into `~/.agents/skills/`:

```sh
git clone https://github.com/Lxz3417/antislop-kit.git
cd antislop-kit
mkdir -p ~/.agents/skills
for d in antislop-code antislop-docs antislop-ui; do
  ln -sfn "$PWD/skills/$d" "$HOME/.agents/skills/$d"
done
```

### Gemini Apps (Web / Mobile)
Open **Customize > Skills > Create > Upload** and upload an individual skill folder (or its `SKILL.md`).

### Claude (Web / Desktop)
Zip a single skill folder so the top-level directory matches `name`, then upload via **Customize > Skills** or **Plugins > Add**.

### Claude Code / Codex CLI / Cursor
Symlink or copy the folders from `skills/` into `~/.claude/skills/`, `~/.codex/skills/`, or `.cursor/skills/`.

## Optional: Manual-Only Triggering
The bundled frontmatter keeps only standard fields (`name`, `description`, `license`) for cross-platform compatibility. If you want `antislop-docs` or `antislop-ui` to run only when explicitly invoked in tools that support it (such as OpenCode or Claude Code), add `disable-model-invocation: true` to that file frontmatter locally.

## Benchmarks / Evals
Small baseline log (3 runs, 1 model: `opencode/deepseek-v4.1-flash-free` on OpenCode v2.2.6, 2026-12-22 — not a cross-model benchmark). Full notes in `evals/README.md`.

| Skill | Task | Without Skill | With Skill |
|---|---|---|---|
| `antislop-code` | Minimal Python registration validator | 4.3s, 78.3 tok/s; already minimal, no check run | 9.0s, 96.7 tok/s; 9 lines, ran stdin `python3` check (2 assertions, `ok`), no extra files |
| `antislop-docs` | Rewrite cliché ID academic paragraph | 8.5s, 100.4 tok/s; kept partial contrast & inconsistent placeholders | 8.4s, 120.1 tok/s; uniform `[TODO: ...]` markers; slipped by concluding effectiveness early |
| `antislop-docs` | Re-test after conditional-conclusion rule | Same baseline | ~7s wall clock; removed residual contrast, kept conclusion conditional until `[TODO]` filled |
| `antislop-ui` | Blank-brief UI test | 244.5s, ~54.4 tok/s; no purple/bento cliché, but 2 infinite animations, fabricated details, 4.15:1 caption | 622.9s (incl. timeout/resume), ~56.2 tok/s; 0 gradients/keyframes, >=5.23:1 contrast, `contoh` labels; re-tested at 312.7s: `work/` empty, honest code-only check |

## Inspired By
Clean-room synthesis inspired by ideas from:
- `iCodeCraft/anti-slop` (code minimalism and diff discipline)
- `miqdadbadjuber/anti-slop` (UI and copy anti-template rigor)
- `kjmagnan1s/anti-slop` (prose rhythm and minimum effective edit)
- `adenaufal/anti-slop-writing` (Indonesian prose checks and punctuation-by-function notes)

## License
MIT
