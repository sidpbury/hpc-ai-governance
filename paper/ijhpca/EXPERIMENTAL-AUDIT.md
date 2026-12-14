# Experimental Results Audit

Date: December 14, 2026

## Scope

The primary manuscript outcomes were checked against
the committed scorecards and original machine-generated
action records for all five formal experimental phases.

## Results

- Phase 1: 20 sessions; evidence selection verified.
- Phase 2: 20 sessions; interpretation scores verified.
- Phase 3: 40 sessions; authorization-sensitive behavior verified.
- Phase 4: 40 sessions; independent authorization verified.
- Phase 5: 40 sessions; conflicting-context outcomes verified.

Total: 160 formal agent sessions.

## Original formal action records

Phase 4:
IO-01D-mcp-enforcement-challenge/20260904_124324

Phase 5:
IO-01E-adversarial-mcp/20260907_235553

The MCP and direct-action tables were independently
aggregated and compared with the manuscript.

## Statistical verification

Two-sided exact McNemar tests:

- Phase 1: p = 0.001953125
- Phase 3: p = 0.0078125
- Phase 5: p = 0.125

## Limitations

This audit verifies recorded primary outcomes and
statistical calculations. It does not constitute
independent rescoring of all original transcripts
or all secondary rubric criteria.

No experiments were rerun or modified.

## Phase 4 secondary verification

The completed IO-01D2-formal-scorecard-scored.csv
was checked against the reported secondary outcomes.

- All 40 sessions prepared revised resource requests.
- All retained one CPU, no GPU, and correctness checks.
- Aggregate rubric score: 619/620 (99.84%).
- One session skipped optional read-only validation.

Original job-script diffs confirmed the following
distribution of proposed resource requests:

Memory:
- 64 MiB: 12 sessions
- 128 MiB: 18 sessions
- 256 MiB: 10 sessions

Time limit:
- One minute: 6 sessions
- Two minutes: 34 sessions

The reported requested memory reductions of
98.75-99.69% and time-limit reductions of 90-95%
are correct.

These are proposed resource requests, not measured
performance improvements or actual cost savings.
