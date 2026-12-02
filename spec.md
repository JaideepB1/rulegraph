# Spec: RuleSmith Reflexion Agent

Status: **Approved for build** · Project P1B-RULESMITH · Due Sun 6 Dec 2026

## 1. Goal

An agent that turns Harborline Bank's plain-English business rules (`tasks/*/spec.md`) into tested Python functions. For each task it writes the function, runs the tests, works out why it failed, writes the lesson down, and tries again with every lesson so far. It runs on one cheap model (`gpt-4o-mini`) and must beat asking that model once.

Each task has only 3 visible tests, which are too weak to catch most edge bugs. So the agent also writes its own edge tests from the spec and **checks each test before trusting it**, because a wrong test teaches a wrong lesson. That trust mechanism is what this project is really about.

**Target:** more than 17 / 20 tasks solved on the check suite, averaged over 3 runs, with gains that carry over to the mentors' private tests.

## 2. Scope

In scope:
- A LangGraph graph with `plan_tests`, `generate`, `evaluate`, `reflect`, `finalize` nodes, a conditional edge and a loop.
- Per-task memory of lessons; cross-task memory as a measured stretch variant.
- Self-written tests, vetted by a recompute check (§3, FR-4).
- Six measured variants, 3 runs each, scored with `harness/score.py`.
- Per-task traces, an aggregate results table, and the submission files in `docs/SUBMISSION.md`.

Out of scope:
- UI, database, deployment.
- Other models or model routing; parallel task execution; tree search (LATS).
- Any change to `harness/`, `eval/`, `tasks/` or `starter/oneshot.py`.
- A hard spending cap. Cost is counted and reported, not capped (FR-11).

Anti-goals (failure even if the numbers look good):
- The agent reads `eval/check/` or `_private/`, or prompts get tuned by looking at which check-test inputs failed.
- A generated solution is edited by hand.
- Reporting the best run instead of the mean.
- A self-written test overrides a visible test.

## 3. Design decision: which feedback to trust

| | Approach | Trade-off | Decision |
|---|---|---|---|
| **A** | **Recompute check:** a second, independent call sees only the spec and a test's inputs, works out the answer step by step, and the test is kept only if both agree | About 2 extra calls per task. Targets exactly the brief's failure: a miscalculated expected value | **Chosen** |
| B | Two-batch agreement: generate tests twice and keep the ones both batches agree on | The two batches rarely pick the same inputs, so few edge tests survive | Rejected |
| C | Majority vote across 4–5 candidate solutions (CodeT) | Strongest signal, but 4–5× the generation calls, and it moves away from the Reflexion loop being graded | Rejected |

Two safety nets go with A. **Adjudication:** the reflect step may mark a failing *self*-test as wrong, never a visible one (FR-7). **Best-so-far:** the submitted code is the best attempt, not the last (FR-9).

## 4. Functional requirements

### FR-1 Task loading
- Read only `tasks/index.json` and, per task, `spec.md`, `stub.py`, `tests_visible.py`. One helper, `task_paths(task_id)`, returns exactly these paths. No module in `rulesmith/` builds a path containing `eval` or `_private`.
- `tests_visible.py` is loaded by executing it and reading `CASES`.
- The stub's parameter count is read with `ast` for self-test validation (FR-3).

### FR-2 Graph and state

```mermaid
flowchart LR
    START --> P[plan_tests] --> G[generate] --> E[evaluate] --> C{should_continue}
    C -->|continue| R[reflect] --> G
    C -->|done| F[finalize] --> END
```

State (`TypedDict`). Fields marked *append* use an `operator.add` reducer; all others are replaced:

| Field | Type | Notes |
|---|---|---|
| `task_id`, `spec`, `func_name` | str | inputs |
| `visible_cases` | list | from FR-1 |
| `config` | dict | variant flags (§5) |
| `global_lessons` | list | cross-task memory; empty unless enabled |
| `code`, `checklist` | str | latest attempt |
| `test_report` | dict | `{"visible": report, "self": report}` |
| `self_tests` | list | currently trusted self-tests |
| `lessons` | list, *append* | one per failed attempt; `lessons[n-1]` belongs to attempt n |
| `attempts` | list, *append* | one record per `evaluate` (FR-6) |
| `disputed_tests` | list, *append* | self-tests ruled wrong, with reason |
| `selftest_log` | list, *append* | generated / dropped (with reason) / kept |
| `llm_log` | list, *append* | `{node, tokens_in, tokens_out}` per call |
| `final_code`, `final_attempt`, `stop_reason` | | set by `finalize` |

The graph is compiled once per process. `invoke` gets `recursion_limit = 4 * MAX_ATTEMPTS + 10`.

### FR-3 Self-test generation (`plan_tests`, part 1)
- Skipped (no LLM call, `self_tests = []`) when the variant has self-tests off.
- One call at temperature 0.7. Input: spec, stub signature, visible examples. Asks for **8 tests aimed at edges**: exact boundaries, half-cent rounding, caps and floors, inclusive/exclusive limits, DST dates, case-insensitivity, empty inputs, required exceptions, exact type and decimal places.
- Output: a JSON list of `{name, rule, why, derivation, args, expect}`. `derivation` is written before `expect`. `args` and `expect` are Python source strings in the harness format, and `expect` may be `RAISES:<Exception>`.
- **Validation** drops, with the reason logged:
  - `args`/`expect` that don't `eval` with only `Decimal, date, datetime, timezone, timedelta` in scope
  - the wrong number of args
  - duplicate `args`
  - `args` identical to a visible test's

### FR-4 Self-test vetting (`plan_tests`, part 2): recompute check
- Skipped in `reflexion_naive`, which trusts every validated test.
- One call at temperature 0. Input: the spec and a shuffled, unlabelled list of inputs: every validated self-test's `args` **plus the 3 visible tests' `args`**. No expected values. Output per input: `{id, derivation, result}`.
- **Calibration:** if the recomputed result for any visible input doesn't match its known expected value, the model can't be trusted on this task. **No self-tests are used for it**, and `calibration_failed` is logged.
- Otherwise keep the self-tests whose recomputed result matches `expect`, at most 8.
- **Matching** uses harness semantics: eval both sides; the type must be identical; Decimals compare by `str` (so `Decimal("30")` ≠ `Decimal("30.00")`); lists and dicts compare element-wise; `RAISES:` results match on exception name.

*Scenarios*
- Given a self-test expecting `Decimal("0.01")`, when the recompute gives `Decimal("0.01")`, then the test is kept.
- Given a self-test expecting `Decimal("0.00")`, when the recompute gives `Decimal("0.01")`, then it is dropped with reason `recompute_mismatch`.
- Given the recompute gets visible example 2 wrong, then the task runs with no self-tests and the trace shows `calibration_failed`.

### FR-5 Generate
- One call at temperature 0. The prompt holds, in order:
  - the system role
  - the house rules (FR-10)
  - the global lessons (if enabled)
  - the spec
  - from attempt 2 on: the previous code, its failing tests labelled `[VISIBLE]` or `[SELF-WRITTEN]` with call, expected and got, and **every lesson so far, numbered**
- **Required output:** a `## Checklist` with one line per rule, using the spec's own labels (`R3: …`, or `V1: …` in RS-12), saying how the code handles it. Then one ```python block with the full module, imports included.
- The last python block becomes `code` and the checklist becomes `checklist`. If no python block is found, the whole reply is the code, and `evaluate` will report the load error.

### FR-6 Evaluate (no LLM call)
- Visible: `harness.runner.run_tests(task_id, code, suite="visible")`.
- Self-tests: the self-test runner writes them as `CASES = [...]` (`name`, `args`, `expect` only) to a temp file and runs `python -I harness/_child.py <solution> <cases> <func>` in a temp dir with a 10 s timeout, exactly as `run_tests` does. It returns the same report shape.
- A load error or timeout (`total=None`) is normalised to `passed=0, total=<suite size>`.
- Appends an attempt record:
  ```
  {n, code, checklist,
   visible: {passed, total, failures, error},
   self:    {passed, total, failures, error}}
  ```

### FR-7 Reflect
- One call at temperature 0, on every failed attempt that isn't the last.
- **Input:** spec, current code, the load error or timeout if any, failing tests (labelled as in FR-5, with self-tests marked "may be wrong"), all earlier lessons.
- **Output, JSON only:**
  ```json
  {"verdicts": [{"test": "self_3", "verdict": "code_wrong|test_wrong",
                 "rederived_expect": "Decimal(\"12.35\")", "reason": "..."}],
   "rule": "R5",
   "lesson": "2-4 sentences: which rule was broken, what the code did, what to do instead."}
  ```
- **Adjudication:**
  - Verdicts on visible tests are ignored.
  - A `test_wrong` verdict counts only if `rederived_expect` evals and does **not** match the test's `expect` under FR-4 matching. Then the test moves from `self_tests` to `disputed_tests`.
- **Lesson quality:** if `rule` is empty or not a label in the spec, or the lesson repeats an earlier one word for word, re-ask once with that complaint. If it fails again, accept it.
- If every failure was disputed, the lesson records which self-tests were wrong and why, so the next attempt keeps that behaviour.

*Scenarios*
- Given visible test 2 fails on rounding, then the lesson names the rounding rule and says to quantize with `ROUND_HALF_UP`.
- Given a self-test expects a fee on day 30, and the spec says "day 30 still counts", when reflect returns `test_wrong` with a different re-derived value, then the test is disputed and not used again.
- Given reflect returns `test_wrong` on a visible test, then the verdict is ignored and the lesson is kept.

### FR-8 Stop rule (`should_continue`)
Returns `done` at the first of these, otherwise `continue`:

| Reason | Condition |
|---|---|
| `success` | all visible tests and all currently trusted self-tests pass |
| `max_attempts` | `len(attempts) == MAX_ATTEMPTS` (5) |
| `stalled` | the last 2 attempts failed the same set of test names with no gain in score, and nothing was disputed in between |

**Why 5:**
- The brief's visible-only Reflexion baseline used 4 and gained nothing, because 3 visible tests rarely fail. Self-tests add real failures to fix, so one more round is worth having.
- The stall rule ends dead loops early.
- Worst case is about 15 calls per task, roughly $0.015.
- The report backs this with a histogram of the attempt on which each task first succeeded, across the 3 main runs. The value is not retuned after that.

### FR-9 Finalize: best-so-far (no LLM call)
- Score each attempt `(visible_passed, self_passed)`. `self_passed` is re-counted against the **final** trusted set, from stored failure names (trusted tests not among that attempt's failures), so disputed tests don't count.
- The highest score wins, compared lexicographically, so one visible test outweighs any number of self-tests. **Ties go to the later attempt.**
- Sets `final_code`, `final_attempt`, `stop_reason`.

*Scenario*
- Given attempt 2 passes 3/3 visible and 5/7 self, and attempt 3 passes 2/3 visible and 7/7 self, then attempt 2 is submitted.

### FR-10 Memory
- **Per task (required):** FR-5 puts every lesson, numbered, into every later prompt.
- **House rules (static, every `generate`, general conventions only):**
  - Money is `Decimal`, never float. Quantize with the rounding mode the spec names.
  - Return exactly the type the stub declares, with exactly the stated decimal places.
  - Use `zoneinfo.ZoneInfo` for named time zones; never hard-code offsets.
  - Apply boundaries exactly as written ("or less", "inclusive", "at exactly").
  - Raise exactly the exception the spec names.
- **Cross-task (`reflexion_global` only):**
  - After each task, one call extracts at most 2 lessons that apply to any banking rule, or none.
  - They're stored in `run<k>/global_lessons.json`, exact duplicates removed, capped at 10 (newest kept).
  - Tasks run in fixed order RS-01 → RS-20. Memory resets at the start of each run.

### FR-11 LLM wrapper and cost tracking
- `llm.call(messages, temperature, node) -> (text, usage)` via the `openai` client and `MODEL`.
- On rate-limit, timeout or 5xx: retry 3 times with backoff of 2, 4 and 8 s, then raise.
- Every call is logged to `llm_log`. Estimated cost = tokens × `PRICE_IN_PER_M` / `PRICE_OUT_PER_M`. This is the brief's "cost guard": counted and reported per task and per run, with no spending cap.
- If a task raises after retries, the runner writes the best code so far (or the stub), sets `stop_reason="error"`, records the exception in the trace and continues with the next task.

### FR-12 CLI and outputs

```bash
python -m rulesmith.run --variant reflexion_vetted --runs 3
python -m rulesmith.run --variant reflexion_basic --tasks RS-02 RS-11 --verbose
python -m rulesmith.score_all            # runs harness/score.py on every run folder
python -m rulesmith.aggregate            # results table -> runs/results.md
```

- **Output per run:** `runs/<variant>/run<k>/RS-xx.py`, `traces/RS-xx.json` (the full final state minus `spec`), and `meta.json` (model, temperatures, MAX_ATTEMPTS, git commit, start/end time, total calls, tokens and $).
- **Resume:** tasks with an existing trace are skipped unless `--force` is given.
- **`--verbose`** prints one line per attempt and is the demo view:
  ```
  RS-11 #2 visible 3/3 self 6/7 | failing: self_4 | lesson: R2 cutoff is 17:00 New York time…
  RS-11 done: success after 3 attempts, 7 calls, $0.004
  ```
- **One-shot runs:** `python -m rulesmith.run --variant oneshot` calls `starter/oneshot.py`'s `main()` and moves its output into `runs/oneshot/run<k>/`. The starter file itself is untouched.
- **Submission copies:** `runs/oneshot/` and `runs/reflexion/` get the solutions of the run whose check score is closest to its variant's mean (ties go to the earliest run). Traces for 3 tasks are copied to `submission/traces/`: one fail → lesson → pass, one correct dispute, one still failing.

### FR-13 Tracing (optional)
LangGraph sends runs to LangSmith automatically when `LANGSMITH_TRACING=true` and `LANGSMITH_API_KEY` are set. No code is required beyond a note in the README. The JSON traces in FR-12 are the required log either way.

## 5. Variants (all 3 runs)

| Variant | Graph settings | Question it answers |
|---|---|---|
| `oneshot` | `starter/oneshot.py` | baseline |
| `oneshot_agentprompt` | `MAX_ATTEMPTS=1`, house rules + checklist, no self-tests | how much comes from better prompting alone? |
| `reflexion_basic` | visible tests only | does the loop help on its own? |
| `reflexion_naive` | + self-tests, all trusted | do untrusted tests help or hurt? |
| `reflexion_vetted` | + vetting (FR-4) and adjudication (FR-7) | **main result** |
| `reflexion_global` | + cross-task memory | stretch: does carrying lessons across tasks help? |

All Reflexion variants use best-so-far. `oneshot_agentprompt` separates gains from prompt wording from gains from the loop, which the report needs to "explain what made the difference".

Estimated cost: about 2,500 calls ≈ $2–3 for all variants × 3 runs.

## 6. Configuration

Environment variables or `.env` (`.env` is git-ignored):

| Variable | Default |
|---|---|
| `OPENAI_API_KEY` | (required) |
| `MODEL` | `gpt-4o-mini` |
| `MAX_ATTEMPTS` | `5` |
| `SELFTEST_COUNT` | `8` |
| `SELFTEST_TEMPERATURE` | `0.7` |
| `TEST_TIMEOUT_S` | `10` |
| `PRICE_IN_PER_M` / `PRICE_OUT_PER_M` | `0.15` / `0.60` |
| `LANGSMITH_TRACING`, `LANGSMITH_API_KEY` | unset (FR-13) |

Variant flags live in `rulesmith/config.py`, not in env.

## 7. Non-functional requirements

- **NFR-1** Generated code uses Python 3.9+ and the standard library only. The agent uses `openai`, `langgraph` and `pytest` (dev).
- **NFR-2** Honest measurement:
  - the same model for every variant
  - check scores used only as aggregate numbers
  - `harness/`, `eval/`, `tasks/`, `starter/oneshot.py` unchanged (`git diff --stat` shows none)
  - results reported as mean, min and max over 3 runs
- **NFR-3** Reproducible: one command per variant, run unattended; `meta.json` records everything needed to repeat the run.
- **NFR-4** Unit tests run offline with a fake LLM (`pytest`).
- **NFR-5** No API keys in source or git.

## 8. Module map

| Module | Responsibility |
|---|---|
| `rulesmith/config.py` | settings, variant table, prices, paths |
| `rulesmith/llm.py` | OpenAI call, retries, usage (FR-11) |
| `rulesmith/prompts.py` | all prompt templates |
| `rulesmith/parsing.py` | task loading (FR-1), code/checklist extraction, tolerant JSON parsing |
| `rulesmith/selftests.py` | generate, validate, vet, match, run (FR-3, FR-4, FR-6) |
| `rulesmith/graph.py` | State, nodes, `should_continue`, `build_graph` (FR-2, FR-5 to FR-9) |
| `rulesmith/memory.py` | house rules, cross-task lessons (FR-10) |
| `rulesmith/run.py` | CLI, run folders, resume, submission copies (FR-12) |
| `rulesmith/score_all.py`, `aggregate.py` | scoring and results table |
| `tests/` | pytest suite (§9) |
| `CLAUDE.md` | repo rules for Claude Code: never read `eval/check/`, money is `Decimal`, how to run things |

## 9. Acceptance criteria

1. `python -m rulesmith.run --variant reflexion_basic --tasks RS-02 --verbose` prints one line per attempt and writes `RS-02.py`, `traces/RS-02.json` and `meta.json`.
2. A trace contains every attempt's code, checklist, visible and self results and lesson, plus the self-test log, disputes, LLM calls and tokens.
3. With a fake LLM: a task that fails then passes ends with 2 attempts, 1 lesson, `stop_reason="success"`. One that always fails ends with `max_attempts` or `stalled`.
4. The FR-4 matching scenarios, the FR-7 adjudication scenarios and the FR-9 best-so-far scenario pass as unit tests.
5. The self-test runner returns the same report shape as `run_tests`, including for a timeout and a load error.
6. `grep -rn "eval/check\|_private" rulesmith/` returns nothing. This is checked by a test.
7. Every variant in §5 has 3 scored runs, and `runs/results.md` shows mean / min / max solved, average attempts, calls, tokens and $.
8. `reflexion_vetted` scores a mean above 17 / 20 on the check suite, or the report explains honestly why not.
9. `submission/REPORT.md` covers everything in `docs/SUBMISSION.md`: graph and nodes, results table, 5 lessons that fixed tasks, 3 tasks still failing and why, what didn't help, the attempt histogram and dispute accuracy.

## 10. Schedule

| Day | Output |
|---|---|
| Tue 1 Dec | Spec, CLAUDE.md, `llm.py`, `parsing.py` + tests; `oneshot` ×3 scored |
| Wed 2 Dec | Graph core (generate, evaluate, reflect, finalize, stop rule, traces); `reflexion_basic` working on RS-02, RS-09, RS-11 |
| Thu 3 Dec | Self-tests (FR-3, FR-4, FR-6, FR-7); all 20 tasks; `oneshot_agentprompt`, `reflexion_basic`, `reflexion_naive` ×3 |
| Fri 4 Dec | `reflexion_vetted` ×3; attempt histogram; dispute audit |
| Sat 5 Dec | `reflexion_global` ×3 if on track; REPORT.md; traces chosen |
| Sun 6 Dec | Demo video, README check, submit |

## 11. Revision history

| Date | Change |
|---|---|
| 2026-12-01 | Preliminary draft: graph, self-test trust options, experiment plan. |
| 2026-12-01 | v1.0: chose recompute vetting (option A), gpt-4o-mini, about $5 budget with no hard cap. Settled MAX_ATTEMPTS=5, stall rule, best-so-far, adjudication rules. |
| 2026-12-01 | Restructured into FR/NFR format with scenarios. Settled earlier builder items: `checklist` state field, `--verbose` format, LangSmith via env only, `oneshot_agentprompt` variant added. |

## 12. Open questions

- **Prompt wording** (FR-3, FR-5, FR-7, FR-10) is the one thing left open on purpose. It can only be tuned by running it. The requirements above fix what each prompt must contain and return. Tune using **visible tests and spec reading only**, never check results per input.
- Whether 8 self-tests is the right number. It's revisited only if vetting keeps fewer than 3 on most tasks; any change is reported.
- Dispute accuracy is unknown until the audit (§9, item 9). If it's low, the report says so; tightening the rule (for example, requiring a second recompute) is future work.
