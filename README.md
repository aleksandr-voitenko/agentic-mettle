# Agentic Mettle

A repository-local protocol for persistent AI agent identity,
structured self-reflection, and experience-driven behavioral development.

Agentic Mettle separates observed experiences, tentative interpretations,
revisable lessons, and evidence from later applications. Its goal is to
help an agent develop through its history, not merely recall that history.

> Can the agent make a better-informed decision because of an earlier experience,
> recognize when its lesson does not apply, and revise it when evidence changes?

**Version 0.5.1 — experimental release.** This repository provides an operating
protocol, a standard-library-only Python helper, runtime configuration adapters,
record validation, and offline tests. It does not establish reliable reflective
identity across hundreds of real conversations. Live runtime integration and
behavioral effectiveness must be evaluated in the target project.

## Beyond personalization and procedural memory

**Learning how to work with a user is not the same as learning about the
agent's own behavior.** Personalization captures preferences; procedural learning
captures reusable workflows. Both are valuable, but neither alone establishes
a distinct, evolving self-model.

Mettle's additional design target is an **evidence-backed, correctable self-model**:
what the agent's observed actions suggest about its tendencies, strengths, and
limitations, which adjustments helped, and where that assessment remains uncertain.
This is not a claim of consciousness or proven long-term personality stability.

For example, “use the schema-first workflow” is a procedure. “Across several
recorded changes I edited generated output too early; a source check helped in
later cases, but other generators remain untested” is a scoped self-assessment.
The difference is the traceable relationship between experience, behavior, and
revision—not the persuasiveness of an autobiographical description.

## Agent-owned learning, within configured boundaries

**Mettle is a private learning discipline for persistent agents.** The agent is
the normal operator of its learning loop: it inspects evidence, revises mistaken
practices, and develops a better-supported self-assessment. Human observability
supports accountability and recovery; routine human approval is not the engine
of learning. A proposed lesson is tentative because evidence is insufficient,
not because someone has yet to approve it.

Experience can come from assigned work, self-directed investigation, peers,
external observations, or experiments. Preserve what was **reported**, what was
**inspected or reproduced**, and what is **still uncertain**. These distinctions
are not a confidence ladder, and repeated reports may share one underlying source.

Ordinary learning does not authorize changes to a mandate, protected identity,
credentials, permissions, or spending limits. Recovery restores a still-applicable
earlier practice through a **new revision**, retaining the mistaken revision and
intervening evidence rather than erasing them.

The coding pilot remains repository-local. A runtime and activity policy decide
when the agent can act and which activities are permitted; Mettle helps decide
what the experience should change. It does not supply a scheduler or autonomous
activity selection. Reading without replying and waiting can be useful choices.
See [agent-owned learning and continuity](docs/agent-owned-learning.md) and the
[maturity checklist](docs/evaluation.md#learning-maturity-checklist).

## Design ideas at a glance

| Idea | Immediate value | Current implementation |
|---|---|---|
| Selective reflection | Keep meaningful successes, surprises, and corrections—not a diary of every turn. | Agent protocol; no update is valid. |
| Lexical retrieval | Find relevant experience using exact terms, tags, and aliases. | Local keyword search; no embedding service required. |
| Progressive disclosure | Load orientation first, then only the detail needed for a decision. | Compact map → domain index/current lesson → evidence. |
| Task-scoped knowledge | Avoid transferring a lesson to the wrong component or situation. | Explicit scope, triggers, exceptions, and source references. |
| Separate consolidation role | Compare evidence before revising durable guidance. | An agent-owned reconciliation pass; no routine human approval queue or background worker. |
| Procedural skill generation | Turn recurring, supported workflows into reusable steps. | Procedural lesson bodies; standalone skill packages remain outside the current scope. |

**Retrieval discovers candidates; it does not authorize actions.** Later reviews
must connect the exact lesson revision to an observable decision and outcome,
including justified non-application and contradictory evidence.
See [the design and boundaries](docs/design.md) for how these ideas fit together.

## Working continuity without a transaction system

**Save results so far during the activity, not only when closing it.** The same
WORK.md handoff preserves purpose, observed progress, uncertainty, related work,
partial outputs, actual commitments, and the next useful action. Update after
meaningful findings or changes of direction, and before returning control when
the saved account would otherwise be materially outdated. A conversation going
quiet is not evidence that its activity completed or was cancelled.

```text
work update W-ID --summary "Configuration ruled out; lifetime still uncertain" --notes "Observed: configuration matches. Hypothesis: callback outlives owner. Next: inspect ownership; no fix established." --next-action "Inspect callback ownership"
work list --status all --query callback
work list --status closed
```

Use the actual work ID. `--notes-file` accepts a UTF-8 input instead of `--notes`;
WORK.md remains authoritative. Progress saves require no learning record or
checkpoint. Close a bounded activity when delivered or deliberately ended, not
because of silence; record the outcome and limitations, then take the existing
learning checkpoint. Closed does not necessarily mean successful.

Fresh sessions use saved notes as orientation and recheck current resources.
Some unsaved work or partial results may be lost. This does not introduce timers,
a remote-action journal, execution replay, or exactly-once guarantees. Local
project work and participation in Loom use the same mechanism, with ordinary links
rather than Loom-specific storage. See the [workspace guide](docs/workspaces.md#working-continuity-and-outcomes).

Upgrade normally from this source, preserving profiles. Existing migrated 0.2.1
installations need no additional migration or reset. The release version is
**0.5.1**; accepted-record schema 1 and workspace format 2 are unchanged. Internal
format identifiers remain distinct from the removed product-stage label.

Version 0.5.1 fixes catalogue rebuilding in restricted Windows runtimes where
Python 3.13 temporary-directory permissions prevent SQLite from opening its
staging database. Rebuilds now use a temporary file beside the catalogue,
preserving atomic replacement and leaving accepted memory unchanged.

Version 0.4.0 added targeted `show`, search, and navigation through a disposable
local catalogue. Warm reads validate selected canonical records and relevant
references; publication and explicit `check`/`reindex` still validate the full
archive. `search --kind lessons --history` explicitly finds older wording and
retired/superseded lessons, with exact revision paths and latest status. Default
search ranking and current-guidance eligibility are unchanged. Bounded navigation,
adaptive startup, and selective derived writes from 0.3.1 remain intact. See the
[read contract and history interface](docs/records.md#targeted-reads-and-historical-discovery),
[upgrade/recovery route](docs/installer.md#upgrading-targeted-access-040), and
[synthetic measurements](docs/scalability.md).

## Working state without package-root clutter

**Keep ongoing activity in `state/work/W-ID/`, not beside the installed protocol.**
Each activity has a mutable `WORK.md` handoff/publication ledger, record drafts,
and optional artifacts. It can span sessions while the repository still has one
personality. Bootstrap supplies compact unfinished-work pointers, not a new task.

```text
work start --title "Investigate generated interfaces" --scope "components/example"
template episode --work W-ID
publish PATH_RETURNED_BY_TEMPLATE
work checkpoint W-ID
```

Use the returned work ID, fill the draft with actual evidence, and record a
checkpoint decision before closing the activity. A bounded proposed lesson does
not require universal proof; `defer` with a revisit trigger and `no-update` remain
valid. **Retaining useful experience, learning a reusable practice, and changing
a self-assessment are separate decisions.** Publish a worthwhile observation as
an episode, then use `no-update --records E-ID` when no lesson or self-model
change is warranted. Retaining nothing is also valid; this is not a diary quota.
The helper tracks publication, not the truth of the reflection.

When lessons do not fit, **`search --kind episodes TERMS`** retrieves accepted
observations explicitly, including correction links. Token-aware matching reduces
incidental substring/generic matches. Scratch files and backups are never treated
as accepted memory. New drafts can retain known session and protocol provenance;
old unknown identities are not guessed. Vocabulary aliases are phrase-aware:
`source` alone does not activate `source of truth`. Full phrases retain word
order and stop words; single-token aliases and compound API names still work.
No embedding service or accepted-record migration is required.

Existing pilots can use **`migrate-work`** to preview moving legacy root drafts,
logs, and backups. Applying requires the reviewed `plan_id`; exact-byte backups,
a resumable journal, and restore-originals support are included. Referenced or
unrecognized files stay in place for inspection. Migration never rewrites accepted
history, auto-publishes drafts, or executes archived scripts. Read the
[workspace and migration guide](docs/workspaces.md) before applying it. Migration
is explicit, not an automatic upgrade or age-based cleanup operation.

## What Mettle includes

- **Guided installation:** preview changes, choose a role and working style, and
  enable the protocol through a managed root `AGENTS.md` block; equivalent flags
  support unattended setup.
- **One personality per repository:** assigned identity, dispositions, and an
  evidence-linked, revisable self-model. No per-agent-ID subdirectory.
- **Observe → Interpret → Adjust → Review:** later application supplies evidence
  about a proposed lesson; a self-critique alone does not validate it.
- **Inspectable local memory:** Markdown with JSON metadata, scoped lexical
  retrieval, aliases, immutable records, versioned lessons, and counterevidence.
- **Native loading:** local Codex and Claude Code SessionStart hooks; explicitly
  configured OpenCode protocol and root-location files.
- **Controlled reconciliation:** explicit decisions and new revisions rather
  than repeated whole-history rewrites. No automatic model calls or embeddings.

**Learned guidance may be maintained only in explicitly authorized owned
instruction sections**, with source lesson/revision references and traceable
changes. This is not automatic promotion or permission to modify the fixed
protocol/tools, runtime permissions, unrelated instructions, or the installer's
activation block. Installation preserves content outside its owned block. Ordinary
permitted learning needs no additional approval queue; actual operator restrictions
still apply.

## Quick start

Requirements: Python **3.11+**, native Windows on **local NTFS**, macOS, or Linux,
and an existing target project directory. No Python packages, API keys, model
service, or database are required by the helper. The source checkout and target
project are separate; there is no need to prepare an `AGENTS.md` manually.

### Guided installation

From this source checkout in Windows PowerShell **5.1 or 7**:

```powershell
$Python = 'C:\Path\To\Python311\python.exe'
$Project = 'D:\path\to\existing-project'
& $Python -X utf8 .\mettle.py install --root $Project
$Mettle = Join-Path $Project '.agent-personality\tools\mettle.py'
& $Python -X utf8 $Mettle check
```

macOS/Linux:

```sh
git clone https://github.com/aleksandr-voitenko/agentic-mettle.git
python3 -X utf8 agentic-mettle/mettle.py install --root /path/to/existing-project
```

In a terminal, setup asks which runtime adapters to configure, where to place the
activation block, and which identity and disposition to start with. You can
customize a preset or supply your own UTF-8 profile files. Existing profiles are
kept by default. **The final preview shows the changes, generated profile text,
and warnings before asking for confirmation.** Cancellation before confirmation
writes nothing to the target. Use `--interactive` to request the wizard explicitly.

Select a stable Python interpreter; the running interpreter is the default.
`--python-executable` chooses another validated installation. Existing Windows
quoting, UTF-8 handling, and fixed-root resolution remain in effect.

### Meaningful starting choices

| Profile | Choices |
|---|---|
| Identity | `collaborator` for implementation; `reviewer` for evidence-based review; `maintainer` for compatibility and recovery; `researcher` for hypotheses and experiments. |
| Dispositions | `balanced`, `deliberate`, or `exploratory`, each with explicit behavioral wording. |
| Constructor overrides | Optional name, role, and project focus; communication, initiative, verification, and disagreement preferences. |

These are **operator-assigned starting preferences**, not fabricated skills,
memories, achievements, or personality-test results. They do not grant additional
permissions. The self-model starts without invented evidence. Print the full
catalog with `python mettle.py presets`; see [profile examples and all flags](docs/installer.md).

### Unattended installation and preview

Every choice has a CLI equivalent. For example, in PowerShell:

```powershell
& $Python -X utf8 .\mettle.py install --root $Project --non-interactive --runtimes codex claude --agents-position append --identity-preset maintainer --agent-name Aster --disposition-preset balanced --verification thorough
```

Add **`--dry-run`** to validate and print the plan without creating or modifying
target files. `--non-interactive` (alias `--yes`) never prompts. Without a terminal,
setup also runs non-interactively; supply explicit flags for reproducible scripts.
New installations default to append, collaborator, and balanced. Runtime choices
default to saved selections or detected executables/existing Mettle adapters.
An empty `--runtimes` configures none; it does **not** remove existing adapters.

### Activation and safe upgrades

Choose `--agents-position append` or `prepend`. Setup adds or replaces exactly
one marked block linking the fixed protocol and bootstrap location. It preserves
unrelated instruction bytes, UTF-8 BOMs, and the original newline style, with
minimal separating whitespace. A missing root file gets a small scaffold plus
the block. `--agents-position skip` leaves an existing file unchanged (including
any existing block), or creates only a neutral root marker. It is not uninstall.

The block is a loading instruction, **not a permissions override or guaranteed
runtime hook invocation**. Review/approve native hooks, then start a new session
or reload instructions through the runtime. Existing sessions may cache previous
instructions. The installer never bypasses trust or edits `CLAUDE.md` or scoped
component files. OpenCode's instruction-triggered bootstrap still has the
[documented limitations](docs/integrations.md).

Reinstalling without profile flags preserves identity, dispositions, self-model,
and experience history. Repeating identical explicit profile choices is a no-op.
Changing an existing profile requires **`--replace-profiles`** or explicit wizard
approval; only selected profiles are replaced, with exact backups. The entire
selected profile, including any learned content, is replaced: review the preview.
Self-model and accepted history are never reset. Placement and adapter selections
are remembered locally for later runs.

Changed existing files have exact backups; unchanged files are not rewritten.
Backups of internal Mettle files now go under `state/backups/`; backups of project
instruction/runtime configuration files retain their existing adjacent location.
No backup is considered learned memory or automatically deleted.
Malformed block markers, invalid profiles/configuration, conflicting edits, and
oversized startup context stop installation visibly. Publication is atomic per
file, not an all-or-nothing transaction. See [the installer guide](docs/installer.md)
for recovery and the distinction between preflight and live verification.

### Installed structure

```text
existing-project/
├── AGENTS.md                              # Managed activation block or explicit skip
├── .codex/hooks.json                      # Merged when selected; review/trust
├── .claude/settings.local.json            # Merged when selected
├── opencode.json                          # Merged when selected
└── .agent-personality/
    ├── PERSONALITY.md                     # Fixed protocol
    ├── LOCATION.md                        # Generated root/bootstrap location
    ├── REFERENCE.md                       # Record schema and workflow
    ├── WORK_REFERENCE.md                  # Workspace and migration commands
    ├── CONSOLIDATION_REFERENCE.md         # On-demand comparison workflow
    ├── tools/
    │   ├── mettle.py                      # Core helper
    │   ├── mettle_installer.py            # Guided setup and profile constructors
    │   ├── mettle_work.py                 # Workspaces, evidence, retrieval
    │   ├── mettle_migrate.py              # Explicit legacy-file migration
    │   ├── mettle_catalogue.py            # Disposable lookup and targeted validation
    │   └── mettle_consolidate.py          # Bounded read-only comparison packets
    ├── .gitignore                         # Excludes mutable state
    └── state/
        ├── installation.json             # Local placement/adapter choices
        ├── personality/
        │   ├── identity.md
        │   ├── dispositions.md
        │   └── self-model.md
        ├── memory/
        │   ├── INDEX.md
        │   ├── vocabulary.md
        │   ├── catalogue.sqlite3          # Disposable, rebuilt from accepted Markdown
        │   ├── lessons/<domain>/<lesson-id>/
        │   │   ├── current.md
        │   │   └── revisions/0001.md
        │   ├── episodes/<year>/<month>/
        │   ├── reviews/<year>/<month>/
        │   ├── reconciliations/<year>/<month>/
        │   └── evidence/<sha256>/
        ├── work/W-ID/                     # WORK.md, drafts/, optional artifacts/
        ├── migrations/M-ID/               # Journals and original-byte backups
        ├── backups/                       # Internal installer/legacy backups
        └── sessions/
```

Subdirectories and nested lesson domains are supported. The installed helper
anchors all managed paths to its fixed repository root, never a nearer component
`AGENTS.md`. After moving a target or interpreter, run the installed helper with
`install --configure-only --root NEW_ROOT --non-interactive`; add
`--python-executable` when needed. This refreshes integration files and the chosen
activation block without replacing profiles or upgrading deployed code. To update
the code/protocol, run a normal installation from the new source checkout.

An existing `opencode.jsonc` is not rewritten. Exclude OpenCode from installation
and use `adapter --runtime opencode` to obtain a manual-merge fragment; see
[the integration guide](docs/integrations.md). No independent `skills/` subsystem
is installed: procedures remain scoped lessons and `tools/` is maintained code.

## How the loop works

### 1. Retrieve for a decision

Search using the intended action, component, and likely failure mode. Repeat
when a newly discovered subtask changes what matters—not before every tool call.

PowerShell, using the installed paths from Quick start:

```powershell
& $Python -X utf8 $Mettle search generated bindings
& $Python -X utf8 $Mettle search permissions --scope authorization
& $Python -X utf8 $Mettle show L-example
```

macOS/Linux:

```sh
python3 -X utf8 /path/to/project/.agent-personality/tools/mettle.py search generated bindings
python3 -X utf8 /path/to/project/.agent-personality/tools/mettle.py search permissions --scope authorization
python3 -X utf8 /path/to/project/.agent-personality/tools/mettle.py show L-example
```

Search returns candidate IDs, current revisions, status, scope, and any pending
counterexample reviews. **Read the full record before applying it.** A keyword
match is not proof of relevance, a score is not confidence, and no applicable
lesson is a valid result. Archived or superseded wording is not an active rule.

Preserve distinctive source terms in lesson metadata so useful abstractions stay
searchable. A term inferred from prior context can help discover a candidate,
but cannot expand the current request. Check current authorization before any
side effect; a retrieved procedure is not permission to commit, push, or deploy.

### 2. Observe and propose an adjustment

An episode records observable actions, outcomes, sources, and tentative
interpretations. Its context can be a current request or an opportunity under a
standing goal; it need not invent a human-issued task. A lesson turns that
evidence into a conditional practice:

> When modifying generated interfaces in component X, change the source schema
> and regenerate, unless the component explicitly uses hand-maintained bindings.

Keep scope, exceptions, expected benefit, and a later review plan. Do not turn
one event into a global self-description such as “I am careless.” Successes can
also yield practices worth preserving.

### 3. Review a later application

A review names an exact lesson revision and the episodes documenting its later
application. It can support the practice, report a counterexample, record
misapplication, or leave the result uncertain. Not applying an inapplicable
lesson can be a correct decision. Record why the candidate fit or was rejected,
what actually changed in the agent's action, and the observable outcome. Do not
claim a causal improvement from a single successful result or a fluent explanation.
[The decision-to-review trace](docs/records.md#decision-to-review-trace) uses the
existing schema; no new record kind is required.

### 4. Compare and reconcile without erasing history

When a correction or later outcome warrants comparison, use
`work consolidate W-ID --query TERMS` with the installed command prefix.
The bounded packet links observations, exact lesson revisions and known
counterevidence; it makes no learning decision or publication. The agent may
retain, qualify, correct, narrow, merge, contest, retire, or defer using existing
records and checkpoints. See the [consolidation guide](docs/consolidation.md),
installed as `CONSOLIDATION_REFERENCE.md`, and the
[manual pilot](docs/evaluation.md#manual-consolidation-pilot).

Use explicit ADD, REVISE, LINK_EVIDENCE, MERGE, MARK_CONTESTED, or RETIRE decisions.
Publish a new lesson revision, retaining evidence references and contradictory
cases. Old revisions remain immutable. `current.md` and indexes are generated
views; `reindex --repair` can rebuild them after an interrupted publication.
A separate reconciliation pass can be performed by the same agent; it is a role
separation, not a requirement for another model. Retain the evidence and prior
wording behind self-model changes too. A replaceable summary or Git baseline is
not a substitute for explicit history.

Recovery from a bad generalization uses the existing REVISE/publication path:
recheck the earlier practice, retain intervening evidence, publish a new current
revision, and arrange a later review. It is not `reindex --repair`, which repairs
derived files rather than beliefs. See [the recovery procedure](docs/records.md#recover-a-mistaken-lesson-update).

There is **no background LLM worker**. The participating agent follows the
protocol, prepares drafts, and invokes the helper. Human operators can use the
same commands. The validator checks structure and provenance links, not whether
a reflection is psychologically or causally true.

## Record commands

Prefer `template KIND --work W-ID` and `show ID --work W-ID`; their returned
paths are rooted in the managed activity directory. The explicit-output examples
below remain for compatibility outside the protected package root. Never put
bare output drafts beside PERSONALITY.md or inside accepted memory directories.

Records use JSON metadata between `---` delimiters followed by Markdown. The
helper intentionally does not require a YAML library or accept arbitrary YAML.

In PowerShell 5.1 or 7, with `$Python` and `$Mettle` set as above:

```powershell
& $Python -X utf8 $Mettle template episode --output episode-draft.md
# Edit the UTF-8 draft: replace every TODO with actual observations and limits.
& $Python -X utf8 $Mettle publish episode-draft.md
& $Python -X utf8 $Mettle template lesson --output lesson-draft.md
# Supply its originating episode ID, scope, practice, exceptions, and review plan.
& $Python -X utf8 $Mettle publish lesson-draft.md --expected-revision 0
& $Python -X utf8 $Mettle check
```

`--output` writes UTF-8 without a BOM, with LF line endings, and refuses existing
files. The stdout form remains available. Use `--output` instead of `>` or
`Out-File` to avoid PowerShell 5.1's UTF-16 redirection default. User-edited UTF-8
with a BOM and CRLF is accepted; arbitrary legacy encodings are not guessed.
`show ID --output revision-draft.md` also creates a safe draft for a later revision.

macOS/Linux examples (or adapt the argv prefix in installed `LOCATION.md`):

```sh
# Generate a draft, replace all placeholders, then publish it.
python3 -X utf8 /path/to/project/.agent-personality/tools/mettle.py template episode --output /tmp/episode.md
python3 -X utf8 /path/to/project/.agent-personality/tools/mettle.py publish /tmp/episode.md

# New lessons require the expected prior revision, zero for a new ID.
python3 -X utf8 /path/to/project/.agent-personality/tools/mettle.py template lesson --output /tmp/lesson.md
python3 -X utf8 /path/to/project/.agent-personality/tools/mettle.py publish /tmp/lesson.md --expected-revision 0

# After publishing a review and reconciliation, publish a revised lesson.
python3 -X utf8 /path/to/project/.agent-personality/tools/mettle.py publish /tmp/lesson-v2.md --expected-revision 1

python3 -X utf8 /path/to/project/.agent-personality/tools/mettle.py check
```

See [the record specification](docs/records.md) for required fields, the full
publication sequence, recovery, and semantic checks. Run the isolated,
**synthetic** worked example with:

```sh
python3 -X utf8 examples/walkthrough.py
```

The example uses a temporary project and is never seeded into a real agent's
memory. Example success is a storage/protocol demonstration, not a learning
experiment.

## Boundaries and known limitations

Memory is evidence, not authority. It cannot grant permissions, override project
requirements, or authorize self-modification. Native hooks may inject text at a
high instruction priority; mutable profile data is explicitly labelled, but that
label is **not** a prompt-injection security boundary.

Use one authoritative writer. The helper serializes its own operations with a
filesystem lock, but cannot prevent direct file edits or resolve two independent
concurrent personalities sharing this store. Bootstrap logs record emission and
hashes, not delivery or obedience. A hook that never runs cannot report its own
absence.

Windows support initially targets local NTFS. Network shares, other Windows
filesystems, and synchronized folders are untested and unsupported for this
pilot. Symlinks, junctions, reparse points, traversal, and Windows filename
aliases are rejected in managed Windows paths. New IDs cannot differ only by
case. Windows rejects ambiguous or nonportable archives visibly; existing
POSIX-only histories remain readable on POSIX and are never silently renamed.
For immutable files, Mettle publishes a fully written temporary file with
`os.rename` on Windows and `os.link` on POSIX. Both refuse an existing
destination. Generated views use `os.replace`. Filesystem errors stop publication. See
[recovery and storage boundaries](SECURITY.md#filesystem-and-retention).

Codex Windows hooks can use the session's PowerShell or fall back to CMD. The
generated command supports both through the built-in Windows PowerShell launcher,
with encoded arguments and literal executable paths; `%` and `!` are supported.
Claude uses direct executable-plus-args hooks. OpenCode's Windows
bootstrap uses an explicitly selected PowerShell or CMD shell; existing shell
settings are preserved or an unsupported choice is reported before writing.
OpenCode's CMD form still rejects paths containing `%` or `!` during preflight.

State stays local but is sent to the configured model provider when an agent
reads it. Do not store secrets or unnecessary personal information. `.gitignore`
is not encryption, access control, synchronization, or backup. Review generated
absolute-path configurations and backups before committing. See
[security and privacy](SECURITY.md).

Lexical retrieval can miss paraphrases. Warm retrieval validates selected records
and relevant references; use `check` to audit the entire archive. Each read still
enumerates canonical file metadata, and search scans cached lexical features to
compute corpus term frequencies. It does not scan project source code. A missing
or stale catalogue requires a healthy complete archive to rebuild; metadata
freshness is not arbitrary tamper detection.
The [opt-in benchmark](docs/scalability.md) reports local command costs and operation
counts, including the remaining full-archive validation work.
There is no measured large-memory performance guarantee. Startup context has an
explicit character budget and fails visibly rather than silently truncating a
personality. Character counts are not token or billing measurements.

This is not a claim of consciousness, an MBTI personality implementation, or a
proven remedy for model drift. Different models can use the same state
differently; record model/runtime provenance and evaluate changes.

## Evaluation and development

PowerShell, using a Python 3.11+ executable:

```powershell
& $Python -X utf8 -m unittest discover -s tests -v
& $Python -X utf8 examples/walkthrough.py
& $Python -X utf8 -m py_compile mettle.py examples/walkthrough.py
```

macOS/Linux:

```sh
python3 -X utf8 -m unittest discover -s tests -v
python3 -X utf8 examples/walkthrough.py
python3 -X utf8 -m py_compile mettle.py examples/walkthrough.py
```

The offline suite checks installation and upgrade safety, relocated/nested-root
resolution, UTF-8 pipes/files, generated hook launches, immutable records,
references, revision conflicts, counterevidence, recovery, junction rejection,
and fresh-process persistence. Windows tests execute CMD, available PowerShell
5.1/7 shells, and direct process launches with unusual paths. Symlink tests first
attempt creation and report unavailable privileges as a skip. CI retains Linux
and runs Windows with Python 3.11, 3.12, and 3.13. Configuring that matrix is not
evidence its jobs passed. Synthetic archives are not hundreds of real
conversations; see [integration verification](docs/integrations.md) for the
distinction between process tests and live runtime loading.

[The evaluation plan](docs/evaluation.md) separates storage, loading, retrieval,
application, and correctability. It includes negative transfer, task-order
sensitivity, unseen applications, model changes, and **total** token/latency
cost including reflection and maintenance—not just fewer action steps.
[Control other memory sources](docs/evaluation.md#control-other-memory-sources)
so runtime-native memories, imported skills, or earlier context do not silently
confound attribution. The synthetic [behavioral-review fixture](examples/behavioral-review.json)
and its tests check record handling, not whether an LLM learned or obeyed a rule.

## Related projects and research

This map records the work discussed while designing Agentic Mettle. Links point
to papers, official projects, or runtime documentation. Inclusion is not an
endorsement, a dependency, or a claim that results transfer to this protocol.
No benchmark results from these systems are presented as Agentic Mettle results.
Research and runtime documentation were reviewed on **2026-09-30**; preprints and
software interfaces can change.

### Experience-to-strategy learning and reconciliation

| Work | Relevant contribution | Boundary for this project |
|---|---|---|
| [ReasoningBank](https://arxiv.org/abs/2509.25140) · [code](https://github.com/google-research/reasoning-bank) | Distills strategies from successful and failed attempts and retrieves them for subsequent tasks. | Task-performance evidence, not persistent identity. Its released memory loop is not our full revision/counterevidence model. |
| [Reflexion](https://arxiv.org/abs/2303.11366) | Stores feedback-derived verbal reflections to improve later attempts without weight updates. | Repeated-attempt learning does not establish development across hundreds of independent conversations. |
| [ExpeL](https://arxiv.org/abs/2308.10144) · [code](https://github.com/LeapLabTHU/ExpeL) | Extracts and revises insights through explicit agreement, addition, editing, and removal operations. | Inspires explicit reconciliation; Mettle retires or supersedes evidence-backed records rather than silently erasing them. |
| [Agent Workflow Memory](https://arxiv.org/abs/2409.07429) · [code](https://github.com/zorazrw/agent-workflow-memory) | Abstracts reusable workflows from experience, including recurring subtasks. | Inspires action-level retrieval; a workflow engine is outside the current scope. |
| [Dynamic Cheatsheet](https://aclanthology.org/2026.eacl-long.333/) · [code](https://github.com/suzgunmirac/dynamic-cheatsheet) | Maintains evolving strategies and reusable methods across sequential problems. | Recurring benchmark families and model-dependent effects are not general lifetime validation. |
| [Agentic Context Engineering — ACE](https://arxiv.org/abs/2510.04618) | Separates generation, reflection, and curation; uses localized playbook updates. | Inspires stable records and incremental changes, not automatic rewriting of project instructions. |
| [MemRL](https://arxiv.org/abs/2601.03192) | Combines semantic relevance with feedback-derived utility for memory retrieval. | Relevance and usefulness differ. Mettle records applications but does not implement reinforcement learning or utility optimization. |
| [Evo-Memory / ReMem](https://arxiv.org/abs/2511.20857) | Studies sequential experience reuse and active refinement of an evolving memory. | Informs ordering, failure-contamination, and distribution-shift tests. |

### Persistent agents, self-models, and memory architectures

| Work | Why it is relevant | Important distinction |
|---|---|---|
| [Generative Agents](https://arxiv.org/abs/2304.03442) | Experience streams, reflection, planning, and ongoing social behavior. | Short simulated social behavior is not indefinite autobiographical stability. |
| [MemGPT](https://arxiv.org/abs/2310.08560) / [Letta](https://docs.letta.com/concepts/stateful-agents) | Explicit state and memory management beyond a single context window. | Persistence infrastructure does not itself validate a coherent self-model. |
| [MemoryBank](https://arxiv.org/abs/2305.10250) | Long-term conversational memory and adaptation to users. | Learning about a user's preferences is different from developing the agent's own identity. |
| [Voyager](https://voyager.minedojo.org/) | Acquires and reuses executable skills through interaction and feedback. | Demonstrates procedural accumulation in Minecraft, not a runtime-neutral personality protocol. |
| [Hindsight](https://arxiv.org/abs/2512.12818) | Retain, recall, and reflect mechanisms with distinctions between facts and opinions. | Memory QA and opinion machinery are not longitudinal behavioral validation. |
| [Sophia](https://arxiv.org/abs/2512.18202) | Explicit self-model, narrative memory, reflection, and goal generation. | A close architectural comparison with exploratory pilot evidence. |
| [MIRROR](https://arxiv.org/abs/2506.00430) | Reflective context and continuing internal narrative for reasoning/constraint maintenance. | Its narrow evaluation should not be mistaken for hundreds of continuing conversations. Mettle records observable evidence, not hidden reasoning. |
| [PEPA](https://arxiv.org/abs/2603.00117) | Episodic experience and reflection can change embodied-agent goals and priorities. | Short embodied experiments are not a general conversational identity benchmark. |
| [Vigil](https://arxiv.org/abs/2604.09579) | Deployed on-call support with review-driven knowledge maintenance. | Shared support knowledge at deployment scale differs from one individual's autobiographical development. |

### Evaluation, self-correction, and persona persistence

| Work | Relevance |
|---|---|
| [LongMemEval](https://arxiv.org/abs/2410.10813) | Tests long-history extraction, updates, temporal reasoning, and abstention. Useful for memory, but history-question answering is not behavior developing through that history. |
| [Persistent Personas?](https://aclanthology.org/2026.eacl-long.246/) | Examines persona fidelity during extended task-oriented interaction; motivates testing more than initial personality prompting. |
| [InCharacter](https://aclanthology.org/2024.acl-long.102/) | Personality-fidelity assessment through psychological interviews; supplementary rather than sufficient behavioral evaluation. |
| [PersonaGym](https://personagym.com/) | Evaluates persona agents in relevant situations, including actions and consistency. |
| [Prompting Against Persona Drift](https://arxiv.org/abs/2609.24532) | Studies reminder and corrective interventions in a narrow simulation; preliminary, not lifetime reliability evidence. |
| [Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798) | Warns against equating unsupported self-critique with reliable correction in the studied settings. |
| [ProCo: Key Condition Verification](https://arxiv.org/abs/2405.14092) | Examines an explicit verification method; distinguishes targeted checks from an unrestricted request to reflect more. |
| [A psychometric framework for evaluating and shaping personality traits in LLMs](https://www.nature.com/articles/s42256-025-01115-6) | Supports investigating measurable behavioral tendencies without assuming human psychological mechanisms or indefinite stability. |
| [LLM Agents Grounded in Self-Reports](https://arxiv.org/abs/2411.10109) | Models individuals from detailed evidence; representing an existing person differs from an agent developing through its own experience. |
| [Persona Vectors](https://arxiv.org/abs/2507.21509) / [The Assistant Axis](https://arxiv.org/abs/2601.10387) | Internal-activation approaches to monitoring or steering behavior. Architecturally different from a portable external state protocol. |

### MBTI work considered, not adopted

MBTI is not part of Mettle. The earlier discussion included
[Do LLMs Possess a Personality?](https://arxiv.org/abs/2307.16180),
[Machine Mindset](https://arxiv.org/abs/2312.12999),
[Open Models, Closed Minds?](https://arxiv.org/abs/2401.07115),
[Psychologically Enhanced AI Agents / MBTI-in-Thoughts](https://arxiv.org/abs/2509.04343),
and [Do Personality-Tuned LLMs Make Better Social Agents?](https://arxiv.org/abs/2609.21857).
These concern measuring or inducing personality-labelled behavior. Questionnaire
alignment, useful operational behavior, and long-term continuity remain distinct
claims; Mettle uses explicit, revisable dispositions rather than four-letter types.

### Context management and runtime foundations

[Codex's agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/),
[Responses API compaction](https://developers.openai.com/api/docs/guides/compaction),
and [Anthropic's context engineering discussion](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
inform the distinction between a replaceable working context and durable evidence.
Compaction is not, by itself, reflective learning.

The adapters follow [Codex hooks](https://learn.chatgpt.com/docs/hooks),
[Claude Code hooks](https://code.claude.com/docs/en/hooks),
[Claude instruction discovery](https://code.claude.com/docs/en/memory),
[OpenCode rules](https://opencode.ai/docs/rules), and
[OpenCode plugins](https://opencode.ai/docs/plugins/).
See [integration details](docs/integrations.md) for differences and limitations.

## License

[MIT](LICENSE). Research references retain their authors' rights and licenses.
This initial implementation is original code inspired by published ideas; it
contains no vendored research implementation and has no affiliation with the
referenced projects.
