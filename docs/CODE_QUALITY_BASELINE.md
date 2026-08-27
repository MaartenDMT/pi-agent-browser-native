# Code Quality Baseline

Date: 2026-08-27.

## Scope

This document records the report-only anti-slop and Oxlint complexity pilot requested by the MAOS Workhorse Fleet rollout.
It does not add dependencies, lint configuration, package scripts, CI gates, source changes, or automatic fixes to this repository.

Source commit: `40d10f5bcff487560b13997f078df2c060c1c63b` on `main`.
Task worktree: `C:\Programming\.worktrees\pi-agent-browser-native\quality-baseline`.
Anti-slop source: `dmmulroy/anti-slop` commit `6d538555cb151d4121ed51a27db81890eacf8ae9`.
Oxlint version: `1.78.0`.

The temporary baseline config enabled five candidate anti-slop rules at warning and Oxlint complexity at warning with `{ max: 20, variant: "modified" }`.
The temporary distribution probe used the same exclusions with complexity maximum 10 only to enumerate higher bands.
Dependencies, compiled `dist`, coverage, agent-tool directories, and `test/fixtures` were excluded.

## Evidence Contract

The scanner was invoked from the clean task worktree with the separately installed Oxlint binary:

```powershell
C:\Programming\.tmp\anti-slop-quality-baseline\node_modules\.bin\oxlint.cmd -c C:\Programming\.tmp\pi-agent-browser-quality-baseline.oxlint.config.ts -f json .
C:\Programming\.tmp\anti-slop-quality-baseline\node_modules\.bin\oxlint.cmd -c C:\Programming\.tmp\pi-agent-browser-complexity-distribution.oxlint.config.ts -f json .
```

The binary reported Oxlint `1.78.0`.
The plugin specifier in the selected-rule config was `file:///C:/Programming/.tmp/anti-slop-quality-baseline/src/index.ts` from verified checkout commit `6d538555cb151d4121ed51a27db81890eacf8ae9`.
The selected-rule config set `correctness` off, loaded the five named anti-slop warnings, and set complexity to warning with maximum 20 and `modified`.
The distribution config set `correctness` off and set complexity to warning with maximum 10 and `modified`.
Both configs excluded dependencies, `dist`, coverage, agent-tool directories, and `test/fixtures`.

SHA-256 evidence:

| Artifact | SHA-256 |
| --- | --- |
| selected-rule JSON | `41BA08552A11FB0C69612266A9E79B0FFC034127334BDD689BC00F46AE2C5817` |
| complexity-distribution JSON | `2695AB0CA8619B7202BD51F39C6CBF18D61DB32DB192A7850F9FC99FD8B74F19` |
| selected-rule config | `2363A3BD0197B87272465AC1D7D5D9D21AF8D448CC3236D3777A54BFFFB6D405` |
| complexity-distribution config | `59ABA623BC5CF8597E704EC55B223F94039E18B05E592B9BD6F31DBF8A186964` |

These hashes bind the reported counts to the temporary evidence reviewed in this task.
The temporary files are not repository runtime configuration and are not package content.

## Results

The selected-rule scan completed with exit code 0.
Oxlint's JSON timing field recorded 1.139 seconds.
It checked 177 files and produced 1,436 warnings.

| Rule | Total | Production or tooling | Test | Disposition |
| --- | ---: | ---: | ---: | --- |
| `no-chained-type-assertions` | 6 | 3 | 3 | Small enough for focused review, but not yet adopted. |
| `no-known-value-widening` | 216 | 208 | 8 | Too broad for repository-wide adoption without a repository-specific redesign. |
| `no-widen-then-assert` | 0 | 0 | 0 | Low-noise candidate for a future repository-local warning. |
| `no-unsafe-dictionary-type` | 184 | 146 | 38 | Conflicts with boundary and schema code; reject as a blanket rule. |
| `require-safety-comment-for-type-assertion` | 933 | 143 | 790 | Reject as a blanket rule because it would create large test and comment churn. |
| `complexity` above 20 | 97 | 65 | 32 | Maximum 20 is incompatible with the current architecture as a repository-wide warning contract. |

The split treats `test`, `tests`, colocated `.test.*`, and `.spec.*` paths as tests.
Scripts and extension implementation files remain in the production or tooling side.

## Complexity Distribution

The distribution probe completed with exit code 0.
Oxlint's JSON timing field recorded 79 ms.

| Band | Functions above threshold |
| --- | ---: |
| `> 10` | 346 |
| `> 15` | 177 |
| `> 20` | 97 |
| `> 30` | 42 |

The maximum observed complexity was 372.
The highest findings were:

| Score | Path and symbol |
| ---: | --- |
| 372 | `extensions/agent-browser/lib/orchestration/browser-run/process-output.ts:177`, `processBrowserOutput` |
| 103 | `extensions/agent-browser/lib/results/presentation/diagnostics.ts:148`, `formatDiagnosticSummary` |
| 98 | `scripts/platform-smoke/doctor.mjs:233`, `runDoctor` |
| 98 | `test/agent-browser.extension-semantic-recovery.test.ts:239`, anonymous async test |
| 93 | `test/agent-browser.extension-input-modes.test.ts:884`, anonymous async test |
| 85 | `extensions/agent-browser/lib/orchestration/input-plan.ts:173`, `resolveAgentBrowserInput` |
| 76 | `extensions/agent-browser/lib/orchestration/browser-run/prepare.ts:557`, anonymous async function |
| 73 | `extensions/agent-browser/lib/orchestration/electron-host/index.ts:812`, `handleElectronHostInputInContext` |
| 72 | `test/agent-browser.real-upstream-contract.test.ts:306`, anonymous async test |
| 68 | `extensions/agent-browser/lib/input-modes/semantic-action.ts:25`, `compileAgentBrowserSemanticAction` |

The repository contains deliberate orchestration, protocol, presentation, and test matrices whose branching is not comparable to the smaller Mission Control pilot.
A fixed fleet threshold would overwhelm useful review signal here.

## Concentration And Examples

The most affected paths included:

- `test/agent-browser.extension-errors-artifacts.test.ts`, 106 findings
- `extensions/agent-browser/lib/input-modes/job.ts`, 76 findings
- `test/agent-browser.extension-electron-lifecycle.test.ts`, 68 findings
- `test/agent-browser.extension-semantic-recovery.test.ts`, 60 findings
- `test/agent-browser.extension-input-modes.test.ts`, 56 findings
- `extensions/agent-browser/lib/results/presentation/diagnostics.ts`, 40 findings
- `extensions/agent-browser/lib/input-modes/electron.ts`, 39 findings

Potentially useful chained-assertion findings exist in `extensions/agent-browser/lib/orchestration/script-mode.ts`.
The known-value-widening and unsafe-dictionary rules also report intentional boundary contracts in `input-modes/lookups.ts` and `json-schema.ts`.
The safety-comment rule is dominated by tests and schema adapters.
No finding was fixed or hidden during this baseline.

## Existing Verification

The repository's existing npm workflow was preserved.
No pnpm or alternative package-manager contract was introduced.

Commands and results:

```powershell
npm --prefix C:\Programming\.worktrees\pi-agent-browser-native\quality-baseline ci
npm --prefix C:\Programming\.worktrees\pi-agent-browser-native\quality-baseline run build
npm --prefix C:\Programming\.worktrees\pi-agent-browser-native\quality-baseline run typecheck
npm --prefix C:\Programming\.worktrees\pi-agent-browser-native\quality-baseline run docs
```

All four commands completed with exit code 0.
`npm ci` installed 278 packages and reported 0 vulnerabilities.
The playbook and command-reference checks were in sync.

The default `npm run verify` did not pass.
Build and typecheck completed, then the serial test gate produced widespread failures across existing config CLI, Electron, managed-session, and browser-extension tests and stopped making progress.
The parent terminated the verification process it started after sustained failure output rather than treating partial success as acceptance.
This task did not modify the failing implementation or tests, so the failures are baseline verification debt, not a result of the documentation-only pilot.

## Decision

Do not copy the Mission Control warning configuration into this repository.
Do not add Oxlint maximum 20 as a repository-wide rule here.
Do not enable the unsafe-dictionary or safety-comment anti-slop rules.

Carry these candidates into the cross-pilot review:

- keep `no-widen-then-assert` as a possible zero-noise repository-local warning
- manually review the three non-test chained assertions before deciding whether to scope that rule narrowly
- consider a touched-function complexity report only after this repository defines architecture-aware baselines or explicit per-surface thresholds
- retain the existing verification facade as the authoritative gate

The optional Pi quality interface must invoke repository-owned commands and must not assume that every repository uses Oxlint or the same complexity threshold.

## Residual Risk

The full default verification gate is currently not green in this clean worktree.
The pilot did not isolate every failing test's root cause because that is a separate repair scope.
Cyclomatic complexity does not distinguish deliberate protocol matrices from accidental branching.
The anti-slop rules are syntax-based and do not understand this extension's security-boundary ownership model.
