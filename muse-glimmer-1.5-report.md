# Muse-Glimmer-1.5-30B-oQ4e — Agentic Coding Benchmark Report

> **Date:** December 23, 2026  
> **Harness:** OpenCode v2.6.7 (subagent worker w/ real filesystem & shell tool execution)  
> **Inference Server:** oMLX v0.8.7 (OpenAI-compatible `/v1/chat/completions` on Apple Silicon Mac mini)  
> **Model Checkpoint:** `mlx-community/Muse-Glimmer-1.5-30B-oQ4e` (29.78B total: 27.86B LM + 1.92B Vision · 5.523 effective bits/weight mixed-precision oQ · 19.15 GiB)  
> **Runtime Acceleration:** DFlash2 speculative decoding (`Muse-Glimmer-1.5-30B-DFlash2-MLX-4bit` draft, adaptive verify) + TurboQuant `affine8` (8-bit) KV cache  
> **Limits:** 262,144 context · 65,536 max output

---

## Executive Summary

| Overall Grade | Independent Grader | Worker Self-Tests | Tool Call Success | Sustained Decode Speed | Wall-Clock Time |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **A** | **18.5 / 19** (100% functional) | **120 / 120** (first-run pass) | **15 / 15** (0 retries) | **36.6 tok/s** (peak **45.3 tok/s**) | **17.4 min** (`1,046 s`) |

`Muse-Glimmer-1.5-30B-oQ4e` handled a multi-file, multi-step agentic coding benchmark end-to-end with **zero malformed tool calls, zero `edit` string-match failures, and a 100% first-run test pass rate** across ~1,400 lines of Python implementation and unit tests.

---

## Benchmark Suite & Task Scoring

The worker was given a specification (`SPEC.md`) and an existing buggy module inside an isolated workspace, and instructed to fix/implement three modules plus comprehensive `unittest` suites using only the Python 3.14 standard library.

### Task 1: Multi-Bug Diagnosis & Repair (`buggy_scheduler.py`) — **9.5 / 10**

A workflow task scheduler and interval merger seeded with **6 interacting bugs**. The model inspected the file and repaired all 6 in three surgical `edit` calls while keeping every public signature intact:

1. **Nested interval truncation**: Fixed `(1, 10)` + `(2, 4)` shrinking to `(1, 4)` by updating the merged upper bound to `max(prev_end, end)`.
2. **Adjacent interval merging**: Updated strict `<` to `start <= prev_end + 1`. *(Minor `-0.5` note: `prev_end + 1` merges discrete integer neighbors like `[1, 3]` + `[4, 6]` in addition to touching endpoints `[1, 3]` + `[3, 5]`; reasonable given `"adjacent [start, end] integer intervals"` in the docstring, though an unstated assumption.)*
3. **Reversed DAG dependency edges**: Fixed inverted topological wiring (`in_degree[task.name] += 1` and `dependents[dep].append(task.name)`).
4. **Duplicate dependency degree inflation**: Deduplicated repeated entries in `task.deps` before computing in-degrees.
5. **Dynamic alphabetical tie-breaking**: Re-sorted the ready queue as newly unblocked tasks became eligible.
6. **Zero-retry execution & state isolation**: Replaced `while attempts < task.retries` (which ran 0 times when `retries=0`) with `for attempt in range(task.retries + 1)`, and passed a shallow copy `dict(results)` to each task callable so in-place dictionary mutation could not corrupt downstream tasks.

- **Worker tests written:** 38 (`test_scheduler.py`) — all passing
- **Independent grader tests:** 9 / 9 passing

---

### Task 2: Safe Filter Expression Parser & Evaluator (`query_eval.py`) — **10 / 10**

Implement `evaluate(expr: str, record: dict[str, Any]) -> bool` supporting a filter DSL **without `eval()` or `exec()`**:

- **Architecture**: Clean ~360-line hand-rolled lexer, recursive-descent parser, and tuple-AST evaluator with a custom `QuerySyntaxError(SyntaxError)`. Verified `0` `eval`/`exec` calls via Python `ast.walk`.
- **Python `bool`-is-`int` traps avoided**: Correctly enforced `True != 1`, `False != 0`, `True > 0 -> False`, `True in [0, 1, 2] -> False`, and `[1, True] == [1, 1] -> False`.
- **Safe nested path resolution**: Dotted paths (`user.age`, `tags.sub`) traverse nested dicts and safely resolve missing keys or non-dict intermediates to `None` without raising `KeyError`/`TypeError`.
- **Incompatible comparisons**: Ordering against `None` or mixed types (`"10" > 5`) evaluates cleanly to `False`.
- **Grammar & precedence**: Full support for `(...)` > comparisons (`==`, `!=`, `<`, `<=`, `>`, `>=`, `in`, `not in`) > chained unary `not` > `and` > `or`, case-insensitive keywords/booleans/`null`/`none`, escaped single/double-quoted strings, negative floats, and list literals.

- **Worker tests written:** 54 (`test_query_eval.py`) — all passing
- **Independent grader tests:** 6 / 6 passing

---

### Task 3: Weighted Sliding-Window Rate Limiter & JSONL CLI (`rate_limiter.py`) — **10 / 10**

Implement `SlidingWindowLimiter(limit, window_seconds)` with `allow(key, timestamp, cost=1) -> tuple[bool, float]` plus a `stdin` → `stdout` JSON Lines CLI:

- **Exact half-open window `(timestamp - window_seconds, timestamp]`**: Evicts events with `event_time <= timestamp - window_seconds` so boundary events expire accurately.
- **Exact multi-event `retry_after`**: Chronologically scans active events to compute the exact earliest timestamp when enough cumulative weight expires to fit `cost`; returns `(False, inf)` (serialized as `null` in JSONL) when `cost > limit`, and never records rejected requests.
- **CLI**: Clean `stdin` → `stdout` JSONL streaming with 6-decimal rounding and argument validation.

- **Worker tests written:** 28 (`test_rate_limiter.py`, including `subprocess` CLI tests) — all passing
- **Independent grader tests:** 4 / 4 passing

---

## Turn-by-Turn Agent Telemetry

| Turn | Action / Tools | Uncached Input | KV Cache Read | Visible Output | Reasoning Tokens | TTFT (s) | Decode Time (s) | Decode tok/s |
| ---: | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | `read` `SPEC.md` & `buggy_scheduler.py` | 3,812 | 10,240 | 137 | 259 | 39.7 | 7.4 | ~53.5* |
| 2 | `read` workspace verification | 4,001 | 12,288 | 56 | 0 | 43.9 | <0.1 | — |
| 3 | Deep upfront plan + `edit` `buggy_scheduler.py` (1/3) | 1,278 | 16,287 | 239 | **5,400** | 14.5 | 223.1 | 25.3 |
| 4 | `edit` `buggy_scheduler.py` (2/3) | 684 | 22,528 | 474 | 0 | 18.2 | <0.1 | — |
| 5 | `edit` `buggy_scheduler.py` (3/3) | 516 | 23,210 | 230 | 0 | 11.6 | <0.1 | — |
| 6 | `read` verify repaired `buggy_scheduler.py` | 272 | 23,724 | 97 | 2 | 3.7 | 2.5 | 39.6 |
| 7 | `write` `query_eval.py` | 1,393 | 23,994 | 3,704 | 7 | 15.9 | 81.7 | **45.4** |
| 8 | `write` `rate_limiter.py` | 4,520 | 24,576 | 917 | 4 | 48.4 | 21.6 | **42.6** |
| 9 | `write` `test_scheduler.py` | 941 | 29,094 | 2,828 | 7 | 11.1 | 70.1 | **40.4** |
| 10 | `write` `test_query_eval.py` | 3,785 | 29,094 | 3,637 | 4 | 41.2 | 92.7 | **39.3** |
| 11 | `write` `test_rate_limiter.py` | 3,768 | 32,768 | 2,967 | 4 | 41.1 | 78.2 | **38.0** |
| 12 | `shell` run 120 unit tests (`OK` on first run) | 635 | 38,912 | 103 | 2 | 8.0 | 2.8 | 37.5 |
| 13 | Spec compliance audit + `grep` + `shell` CLI smoke test | 2,597 | 39,545 | 235 | **1,529** | 30.0 | 76.6 | 23.0 |
| 14 | Final summary report | 1,227 | 43,008 | 556 | 229 | 14.9 | 30.9 | 25.4 |
| **Total** | **14 Turns · 15 Tool Calls (0 Errors)** | **29,429** | **369,268 (92.6%)** | **16,180** | **7,447** | **342.1 s** | **687.5 s** | **34.4 avg** *(36.6 oMLX DB)* |

*\*Decode tok/s combines visible + reasoning output tokens divided by post-TTFT streaming time; oMLX's server-side SQLite telemetry recorded **36.56 tok/s** average generation throughput across the benchmark hour.*

---

## Key Observations

1. **Adaptive Reasoning Budget**: Rather than burning thousands of thinking tokens before every routine tool call, `Muse-Glimmer-1.5-30B-oQ4e` spent **5,400 reasoning tokens once** on Turn 3 to design all three modules, emitted 5 full source/test files in Turns 7–11 with **2–7 thinking tokens each**, and then spent **1,529 reasoning tokens** on Turn 13 to audit its work line-by-line against `SPEC.md`.
2. **Rock-Solid Tool Calling**: 15/15 tool invocations (`read`, `edit`, `write`, `grep`, `shell`) succeeded on the first try with exact indentation preservation in `edit`.
3. **DFlash2 Speculative Decoding Shines on Structured Code**: During pure Python generation (Turns 7–11, 14k+ tokens of code), DFlash2 pushed a **dense 30B** checkpoint to **38–45.4 tok/s** on Apple Silicon, holding up remarkably close to 35B-A3B MoE decode speeds (~45–58 tok/s) as context grew from 24k to 39k tokens.
4. **Prefill Latency is the Main Bottleneck**: As a dense 30B model, prompt evaluation + KV cache restore accounted for ~33% of wall-clock time (`342 s` across 14 turns on a 14k → 44k token context carrying 230+ MCP tool definitions). Trimming unused MCP tool schemas in coding sessions significantly reduces Turn-1 and incremental TTFT.
