# stacknil

I build **C++ and Python tools for Linux systems and defensive security**.
I work on process supervision, authentication logs, repository checks and
software supply chains.

[Explore the portfolio](https://stacknil.github.io/) or start with a
[five-minute walkthrough](https://stacknil.github.io/#review).

## Start with the code

| Project | What to inspect on main | Tagged release |
| --- | --- | --- |
| [systems-foundations](https://github.com/stacknil/systems-foundations) | Trace [C++20 process supervision](https://github.com/stacknil/systems-foundations/blob/main/docs/execution-boundary-review.md) and check how [cgroup v2 cleanup](https://github.com/stacknil/systems-foundations/blob/main/docs/execution-boundary-review.md#delegated-tree-cleanup) handles a detached descendant. | [v0.5.0](https://github.com/stacknil/systems-foundations/releases/tag/v0.5.0) |
| [LogLens](https://github.com/stacknil/LogLens) | Test [parser and stream handling](https://github.com/stacknil/LogLens/blob/main/docs/validation/adversarial-qualification.md) or [benchmark multi-host reports](https://github.com/stacknil/LogLens/blob/main/docs/performance-envelope.md#multi-host-summaries). | [v0.7.2](https://github.com/stacknil/LogLens/releases/tag/v0.7.2) |
| [telemetry-lab](https://github.com/stacknil/telemetry-lab) | [Run five detection demos](https://github.com/stacknil/telemetry-lab/blob/main/docs/operator-reproduction.md) or see how [empty windows reset alert streaks](https://github.com/stacknil/telemetry-lab/pull/101). | [v1.3.0](https://github.com/stacknil/telemetry-lab/releases/tag/v1.3.0) |
| [repo-sentinel-lite](https://github.com/stacknil/repo-sentinel-lite) | [Set up a changed-file check](https://github.com/stacknil/repo-sentinel-lite/blob/main/docs/consumer-minimal-setup.md) that fails if Git cannot read a revision. | [v0.8.1](https://github.com/stacknil/repo-sentinel-lite/releases/tag/v0.8.1) |
| [sbom-diff-and-risk](https://github.com/stacknil/scientific-computing-toolkit/tree/main/tools/sbom-diff-and-risk) | [Trace a dependency change](https://github.com/stacknil/scientific-computing-toolkit/blob/main/tools/sbom-diff-and-risk/docs/reviewer-path.md) through local policy checks and JSON, Markdown or SARIF reports. | [v1.2.1](https://github.com/stacknil/scientific-computing-toolkit/releases/tag/v1.2.1) |

Examples on main may include changes made after the tagged releases.
The detection demos use local data. Scanner and policy results guide review
and cannot establish that a repository or package is safe.

[Security pattern cards](https://github.com/stacknil/sec-writeups-public/tree/main/patterns)
in [sec-writeups-public](https://github.com/stacknil/sec-writeups-public)
connect these tools to short lab notes.

## Cross-repository engineering

[Replay the process evidence workflow](https://github.com/stacknil/telemetry-lab/blob/main/docs/process-evidence-integration.md)
from [telemetry-lab #97](https://github.com/stacknil/telemetry-lab/pull/97).
Compare two synthetic Linux snapshots in systems-foundations, then feed the
seven observations into telemetry-lab twice. The check compares CSV output
and validates both runs against the report schemas.

The [original case study](https://github.com/stacknil/telemetry-lab/blob/de542cb3cadba776c8e759f786152f9222fdfdb7/docs/case-study-process-evidence-to-telemetry.md)
reported one window and zero alerts. The timestamp marks when the snapshots
were compared. The check covers ingestion and aggregation, leaving detection
accuracy unmeasured.

## Selected upstream contributions

- **Merged 8 December 2026** · [OpenSSF pvtr-github-repo-scanner #513](https://github.com/ossf/pvtr-github-repo-scanner/pull/513)
  returns `NeedsReview` when check suite or run evidence is incomplete.
- **Open** · [Microsoft sarif-tools #115](https://github.com/microsoft/sarif-tools/pull/115)
  preserves the full result description after a rule ID.
- **Open** · [Microsoft sarif-tools #117](https://github.com/microsoft/sarif-tools/pull/117)
  adds context to filter configuration errors and warns when no results match.

Statuses checked on 29 December 2026.

## Selected writing

- [LogLens: parser uncertainty as evidence](https://github.com/stacknil/LogLens/blob/main/docs/case-study-parser-uncertainty-as-evidence.md)
- [telemetry-lab: evidence pipeline contracts](https://github.com/stacknil/telemetry-lab/blob/main/docs/evidence-pipeline-contract.md)
- [systems-foundations: Linux notes](https://github.com/stacknil/systems-foundations/tree/main/notes/linux)

## Publishing and review

Public work uses sanitized fixtures, explicit input/output contracts, and
reproduction commands. AI assistance may be used for implementation and drafting;
tests, artifact inspection, and human review determine what is published.

Focused issues are welcome on parser coverage, schema compatibility, provenance,
or policy decisions. Include the exact command and a sanitized example in the
relevant repository.

## Contact

[GitHub / stacknil](https://github.com/stacknil) ·
[Website](https://stacknil.github.io/) ·
[stacknil@proton.me](mailto:stacknil@proton.me)
