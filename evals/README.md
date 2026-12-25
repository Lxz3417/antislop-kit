# Evals Log

Real before-and-after tests recorded on OpenCode v2.2.6 with `opencode/deepseek-v4.1-flash-free`.

## Runs

| Date | Model | Skill | Task | Without Skill | With Skill | Verdict |
|---|---|---|---|---|---|---|
| 2026-12-22 | deepseek-v4.1-flash-free | antislop-code | Minimal Python registration validator (in-chat only) | 4.3s, 78.3 tok/s. Already minimal (10 non-blank lines + docstring), no verification run | 9.0s, 96.7 tok/s. 9 lines, ran stdin `python3` check with 2 assertions (`ok`) without creating files. Minor slip: example output comment swapped quote style | keep (verification clearly improved; add harder multi-file refactor case later) |
| 2026-12-22 | deepseek-v4.1-flash-free | antislop-docs | Rewrite cliché Indonesian academic paragraph (`academic`) | 8.5s, 100.4 tok/s. Cut most hype and avoided fabricated metrics, but kept partial contrast phrasing and inconsistent placeholders | 8.4s, 120.1 tok/s. Cut artificial contrast explicitly, used uniform `[TODO: ...]` markers and change table. Minor slip: concluded method is effective before `[TODO]` values exist | keep + tweak (block positive conclusions while metrics remain `[TODO]`) |
| 2026-12-22 | deepseek-v4.1-flash-free | antislop-docs | Re-test after adding conditional-conclusion rule (`academic`) | Same baseline as above | ~7s wall clock (export omits tok/s). Verified updated rule inside loaded skill content after service restart; removed residual contrast phrasing, avoided unasked test assumptions, kept conclusion conditional until `[TODO]` values and citations are filled | verified |
| 2026-12-25 | deepseek-v4.1-flash-free | antislop-ui | Blank-brief Indonesian coffee shop landing page (`Kopi Sore`, no files created) | 244.5s, ~54.4 tok/s. Already avoided purple/blue gradients & bento grids; minor contrast slip (4.15:1 caption), 2 infinite CSS animations, fabricated business details, no verification note | 622.9s combined (timed out at 540.2s during browser checks, resumed 82.8s), ~56.2 tok/s. Stronger token/spacing discipline, 0 CSS gradients/keyframes, all sampled contrast >= 5.23:1, clear `contoh` placeholder labels, honest Firefox headless note (<500px disclosed). **Slip:** violated no-files constraint by creating `verify/` artifacts to run Selenium | keep + tweak (forbid temporary verification files on in-chat-only prompts) |
| 2026-12-25 | deepseek-v4.1-flash-free | antislop-ui | Re-test after no-temp-files rule (`Kopi Sore`, no files created) | Same baseline as above | 312.7s (`exit_code=0`, 1 pass). Strictly obeyed no-files constraint (`work/` empty, no `verify/` dir); same restrained tokens, 0 keyframes, strong a11y/focus/tap targets, honest inspection-only note | verified |

## Notes
- Neither test triggered fabricated numbers or fake citations; adding a baseline run makes actual skill deltas visible instead of assuming improvements.
- Gotcha on OpenCode v2.2.6: edits to symlinked skill files under `~/.agents/skills/` may stay cached in the running background service until `opencode service restart`.
