# hoist — Agent Onboarding Guide

> Read this file first. It is the source of truth for AI agents working in this codebase.
> Plans, status, and decision rationale live in GitHub issues on `abradner/hoist`, not in a repo
> file. When this file and the tracker disagree
> on architecture or direction, the tracker wins — update this file to match, never the reverse.
> This file is operational: how to build, run, and write code here.

## 1. What Is This?

hoist is a Go terminal UI that promotes container images between environments in an Argo CD
GitOps repository, and drives the whole path from edit to rollout: commit, PR, CI, human approval,
merge, Argo refresh, Deployment watch — with resume after interruption. It is a single-operator
tool for the author's own GitOps repo first, written so other repos with the same shape can use it.

Status: pre-alpha, first tag `v0.1.0` (main has since moved well past it — a merge is not a
release, §7). Milestones M0–M10 and the TUI/CLI parity work (#101–#104, #132) are on `main`, so
every operation is reachable from both the CLI and the TUI. The UX overhaul this file also
describes was built as a named stack of PRs — the architecture audit (#185, #186, #188, #203),
`internal/service` as the one use-case layer both faces call (#190–#199, #202), the
`internal/app/session` drive controller and the confirmation/feedback wiring (#205–#213, #215), the
`internal/ui/keys` registry and redesigned screens (§4.8; #217–#227, #229), and this doc pass
(#230–#234, plus the followup that corrected it) — and this file describes it as built because
that is what those PRs contain; check the tracker and `main`'s own log for whether the stack has
been merged, rather than trust this sentence's tense (principle 1). Remaining work — the design
questions the tracker flags (#24, #41, #53, #90),
the migration delta and doctrine warnings of M7 (#7), and M13's first-run wizard (#106) — is
tracked in issues.

Domain nouns, as this repo uses them:

- **Env** — one environment: the `spec.destination.namespace` of an Argo CD `Application`
  wrapper under the apps root. In the target layout that namespace also names the directory
  (`cluster/apps/<env>/`), but the directory is derived from the wrappers, never the source of
  truth — `gitops.Discover` keys envs by namespace and would not notice a directory named
  otherwise (`TestDiscoverEnvIsNamespaceNotDirectoryName`). Not "environment variable".
- **Family** — one deployable unit inside an env: the `spec.source.path` of exactly one Argo CD
  `Application`, named by that path's last element (`<env>/<family>/*.yaml` in the target
  layout). A family may hold several containers on the same image.
- **Occurrence** — one `image:` scalar in one manifest (file, document, YAML path). Promotion
  rewrites occurrences, grouped by image repo.
- **Image repo** — the registry path without tag or digest (`ghcr.io/org/app`). "Repo" alone means
  the *git* repo; say "image repo" when you mean the registry.
- **Promotion** — moving every occurrence of an image repo in a target env to the `tag@digest` the
  source env is running. Identified by a deterministic id (§4.1).
- **Block** — the set of image repos promoted together in one PR.
- **Forge** — the code host (GitHub today; the interface exists so GitLab can follow).
- **Magic comment** — the human approval token `hoist approve <id>` posted on the PR.
- **Direct mode** — commit straight to the default branch, no PR. Non-production envs only.

## 2. Purpose & Principles

**Purpose:** The world is the state — hoist re-observes git, the forge, Argo CD and the cluster,
then makes the smallest idempotent change that moves a digest.

Principles: short, numbered, memorizable. Each one must be able to change a real decision — a
principle that never changes a decision is decoration.

1. **Claims must hold.** A doc, comment, or commit message claiming a property the mechanism
   doesn't deliver is a bug, not documentation. Interim states say so in-place ("stated, not
   enforced — landing in E7"); stopgaps record the bar they miss. *(Portable seed — keep, adapt,
   or replace. It has caught real security bugs, twice, in a sibling repo, by being invoked
   against the project's own earlier claims.)*
2. **Re-observe, never remember.** Every engine step derives truth from the remote before it
   acts; the state file is an index of what to look at, never evidence of what happened. A step
   that trusts its own record will one day open a second PR.
3. **Promote digests, not tags.** Registry tags are mutable and `imagePullPolicy: IfNotPresent`
   makes a moved tag invisible. Nothing hoist writes to a manifest is ever a bare tag.
4. **Byte-minimal edits, verified before commit.** Only the image scalar changes; the file is
   re-parsed and diffed structurally before anything is committed. A reviewer should see one line
   per occurrence and nothing else.
5. **Warn, don't block** — except where the source repo's own runbook blocks. hoist surfaces the
   digest mismatch, the migration delta, the "straight to production" jump; the operator decides.
   The exception is stated at the rule (§4.5), not improvised at the call site.
6. **Lean on community libraries; own as little code as possible.** Every dependency is weighed
   (§4.7) but the default answer to "should we write this" is no.
7. **Nothing internal leaks into a public surface.** Commits, PR bodies, logs, fixtures and docs
   carry no cluster addresses, context names or internal hostnames. Enforced by CI, not by care.

### The tripwire protocol

A conflict with a principle is a stop-and-check, never something to quietly work around:

- If **your own approach** conflicts with a principle, treat that as a strong signal the approach
  is wrong. Re-derive it before proceeding — the principle has usually seen more failures than
  this session has.
- If the **operator's request** conflicts, say so explicitly, naming the principle. Then exactly
  one of two things is true:
  - **The principles have evolved.** Update the principle in the same change — and demand the
    justification: the *why* gets recorded next to the amendment, because an unjustified
    amendment is indistinguishable from erosion.
  - **The principles stand.** Then the request should be reconsidered — propose the nearest
    conforming alternative and let the operator choose with the conflict in view.
- Never proceed silently with a violation. An unremarked exception teaches every future reader —
  human or agent — that the principles are decorative (see §10, meta-rule 1).

## 3. Stack at a Glance

| Layer | Technology | Notes |
|---|---|---|
| Language | Go 1.26 | Via `mise` (`mise.toml`); use `mise exec -- go …` in a fresh shell |
| TUI | Bubble Tea v2, Bubbles v2, Lip Gloss v2, huh v2 (`charm.land/...`) | Hand-rolled panes; no layout library |
| Manifests | `gopkg.in/yaml.v3` node API | Scan, byte-minimal edit, structural verify. No kustomize/helm |
| Registry | `github.com/google/go-containerregistry` | Tags, manifest HEAD, config blobs; `authn` keychain chain |
| Forge | `github.com/cli/go-gh/v2` | Reuses the user's own `gh` login: hoist defines no token flag or env var of its own and never sees the token value; go-gh's own resolution reads `GH_TOKEN`/`GITHUB_TOKEN` (a different pair for an enterprise host) first, then `gh`'s config file, then `gh auth token` for a keyring-stored one — the one place the `gh` binary is execed, hoist itself never execs `gh`. `Forge` interface, GitHub only today |
| Git | `exec git` | Worktree per promotion; inherits the user's signing config. Not go-git (§4.6) |
| Kubernetes | `k8s.io/client-go` (+ `api`, `apimachinery`) | Pods, secrets, Argo `Application` CRs, Deployment watches |
| State | JSON files under `$XDG_STATE_HOME/hoist/` | No database, no workflow engine (§4.1) |
| Testing | `go test`, golden files, `client-go` fakes, ggcr's in-memory registry, real `git` in temp dirs | §6 |
| Lint | golangci-lint v2 | Pinned in `mise.toml` and CI |
| Deployment | `go install …/cmd/hoist@latest` at the newest tag; goreleaser binaries per tag | §7 |

## 4. Critical Architectural Rules

These are non-negotiable. Violating them will break things or be rejected in review.

### 4.1 The world is the state

Every engine step is a pair: `Observe(ctx, state)` derives whether the step is already satisfied
from the remote (branch on origin, PR on the forge, check-runs, comments, merge SHA, Argo
`status.sync.revision`, Deployment status); `Act` runs only when `Observe` says not satisfied and
not waiting. No step reads the state file to decide truth — the file records where to look and what
was planned, and `hoist resume` re-observes every step from the top regardless of the recorded
phase. Promotion identity is deterministic: `id = hash(repo, target env, sorted repo@digest set)`,
and it names the branch (`hoist/<env>/<id>`), the PR body marker (`<!-- hoist:id=… -->`), the commit
trailer (`hoist-id:`) and the approval token. *Why:* a promotion waits on a human for hours; the
process will be killed, the laptop will sleep. A durable event log (Temporal was considered and
declined — see §11) would only cache facts GitHub and Argo already hold, and a random id would open
a second PR on restart. The waiting on CI, approval, Argo and rollout (cadences from
`internal/config`'s `poll` section, `poll.argo`/`poll.rollout` from M5 on) is done by
`service.Driver.Run` for the CLI and by `session.Controller`'s polls for the TUI — never by a
`Step`'s own `Act`, which only ever acts once and returns.

**Re-observing "did this land" is a three-way question, never two.** A step asking whether its own
change is still in effect at a revision must sort that revision into *intact*, *superseded* or
*reverted* — `engine.observeOccurrences` (`internal/engine/landed.go`) is the one place that
judgement is made, per occurrence, and `engine.observeLanded` aggregates it for the steps that ask
about a set of edits at once; `DirectPushedStep`, `ArgoSyncedStep` and `RolledOutStep` all call
one of the two rather than each rolling their own. Neither of the two obvious single signals can do it: ancestry cannot see a revert (a revert
commit never removes the reverted commit from history, so "our commit is an ancestor" stays true
forever), and blob equality cannot see a supersede (a later, legitimate deploy into the same env
rewrites the very same image scalars, which by hash is identical to being reverted). Superseded is
*satisfied* — the change landed and was replaced, and re-acting would undo the newer deploy —
while reverted is not; conflating them is what wedged a real env for four days, because
`findInFlight`'s one-in-flight-per-target-env rule observes a direct state through exactly that
step and so refused every later promotion into it (#165, #166). "Same image repo at a different
reference" is the supersede test; a repo swapped out entirely is not a supersede, since the
promotion's subject is gone. A supersede additionally requires this promotion's own commit to be
in the base's history — unlike an intact match, a differing reference is not by itself evidence
that *this* promotion ever landed (ancestry is sound there precisely because it is paired with
content, the mirror of why intact/reverted is content-only). And every one of these judgements is
made per *occurrence*, at the document index and YAML path the `Edit` recorded, re-scanned from
the manifest at that revision through `gitops.OccurrencesIn` — never by searching the file's
bytes, since a file with two occurrences of one image repo (a Deployment and its worker) satisfies
a whole-file predicate on the strength of either one, and a false *intact* here silently retires
the one-in-flight-per-env rule (#167).

**A scan over many state files shares its git reads of origin, and uses them only once it has
confirmed they held.** `FindInFlight`, `FindInFlightForEnv` and `List` each make their walk
through a `scanGit` (`internal/service/scangit.go`) that lists origin's branches once and
fetches each base branch once for the whole scan. Those two reads are taken at two instants and
replayed to states whose own forge read is later still, and the steps' Observe methods assume
live calls: a promotion merged mid-scan looks reverted against a base tip fetched before its
merge, and a base reset mid-scan leaves a reverted promotion looking finished. So when the walk
is over the scan lists origin's branches once more (`scanGit.unchanged`); only if every branch
it asked about, and every base tip it fetched, is where the snapshot had it do the scan's
verdicts stand. If anything moved, or a pass failed, the scan is made again through the live
`git.Git`, and `List` archives nothing before that is settled. This is agreement at two
instants — the start and the end of the scan — not continuity: a ref that moves and returns to
the same commit in between is not seen, and the verdicts are those of a live walk made at the
closing listing. The snapshot is dropped when the scan returns, so `claimTarget`'s second scan,
made while holding the claim, asks origin again; and `scanGit` writes out every `git.Git`
method rather than embedding one, refusing the ones that write, so it cannot serve a step that
Acts and a new method cannot slip through unclassified. Only git reads are shared: the forge
and the cluster are asked per state, and again for any state a redo covers (§9 entry 15).

**Landing is self-contained proof on both paths, so nothing after it may depend on the
worktree or the promotion's own branch.** `MergedStep.Observe` (PR path) and
`DirectPushedStep.Observe` (direct path) each answer from origin and the clone's object database
alone. `landedGuard` (`internal/engine/landed_guard.go`) wraps every step a promotion needs only
*before* it lands — `BranchedStep`, `CommittedStep`, and on the PR path `PushedStep` — in every
step list, and reports the wrapped step satisfied once the landing step is, asking the wrapped
step first and the landing step at most once per walk on the guards' behalf — never after the
walker's own up-front probe of it failed or said no (`landingWalk`) — so the cost is counted and
small: one extra landing observation in a PR-path promotion's life (at its first push), and one
per walk for a landed direct promotion whose worktree is gone. `ObserveAll`/`Status`/`DriveStatus` also probe
`MergedStep` up front, but that is an optimisation with a hole — `DriveStatus`'s probe runs only
when the recorded `Phase` is already past the merge — and the guard, not the probe, is what makes
the property hold. A new step that reads `WorktreeDir`, the local branch or the remote branch
goes before the landing step and inside the guard: a landed promotion must read done, and must
resume without rebuilding anything, whether or not its worktree still exists (§9 entry 17). The
landing answer is three-valued for the same reason "did this land" is: *landed*, *not landed*,
and *could not be asked*. The third is a retryable error (`engine.LandingUnknownError`), never
the wrapped step's own "not satisfied" — one failed forge lookup during the rollout wait must
not rebuild a worktree and re-push a merged branch — and it is that whatever the state file
records: a promotion can land without its state file saying so (merged by hand, killed between
the merge and the save), and a listing cleans up from its own observation without saving. And a
merged PR whose head the forge names as a commit other than this run's is not this run's landing
— an earlier run's PR for the same id, or a branch someone moved before merging it by hand — so
`PROpenedStep` and `MergedStep` block on it rather than adopt it (#41 phase 1,
`notThisRunsMerge`). `landedGuard` is stricter: there a forge that does not name the head is not
agreement either, so no earlier step is skipped on it.

**A superseded promotion is finished, occurrence by occurrence (#168).** `RolledOutStep`
compares live containers against `Edit.New`, which a superseded occurrence will never carry
again, so it exempts exactly the occurrences that `observeOccurrences` calls superseded — judged
at the base tip `FetchBranch` returns, never at `LandedSHA()`, which on the PR path is the merge
commit where the edits were necessarily intact, and only when `LandedSHA()` is in that tip's
history. (On the direct path that ancestry check adds nothing: `DirectPushedStep` records the
tip it last judged as `PushedSHA`, and its own `IsAncestor(CommitSHA, …)` earlier in the same
walk is the real evidence.) An intact, reverted or gone occurrence still gates, and so does a
container missing from the live spec unless its occurrence is superseded at the tip (a later
change may have renamed it); a Deployment whose every occurrence is superseded is not gated on
its rollout or its deadline, since those are the later change's. The step is then Satisfied with
`Observation.Superseded` set, a typed qualifier rather than a new terminal kind — so `Status`,
`Landed`, archiving and cleanup treat it as done unchanged — and the surfaces that show a
promotion's outcome say how it finished: its detail leads with "superseded by a later change to
the same image repo", which `hoist promotions` prints as `done (…)`, and the flight screen reads
"done · superseded" (`flight.DoneWord`), never "done" alone (principle 1). *Stated, not
enforced:* the summary `hoist promote`/`deploy`/`resume` print when a drive finishes does not
say superseded yet (#262). The recorded `Phase` reads `rolled-out`, which, like every `Phase`,
is an index, not a claim. An aggregate verdict applied to the whole step would over-satisfy it:
one superseded occurrence would retire the gate on every other edit in the same block, which is
what reverted the first attempt at this (#167's review, §9 entry 19). It asks only when some
live image mismatches, so an ordinary rollout pays no fetch — but a mismatch that never resolves
(drift, an admission webhook rewriting images) costs one fetch of the base per rollout poll
until the deadline. `ArgoSyncedStep` applies the same rule per Application, and asks it before
the Degraded and Failed-operation Blocks: it skips an Application — health, operation phase and
all — only when every occurrence of the promotion's in that Application is superseded at the
revision Argo synced and again at the base tip it fetched, with this promotion's landing in that
tip's history. So a later deploy's failed rollout (which Argo reports as Degraded) does not Block
a promotion it replaced, and an Application with one superseded occurrence and one intact one
stays health-gated. When a health-gated Application is Synced but not Healthy, the step names
the Deployment still converging, and Blocks on one past its progress deadline; that read
(`rolloutCause`) covers only that Application's own edits, and only the occurrences not
superseded at the revision Argo synced, so that read cannot Block on another Application's
Deployment or on a later deploy's failed rollout (#259). It does not override the Application's
own health: an Application holding both an intact and a superseded occurrence is still
health-gated, so a later deploy's failed rollout in it can still Block through Degraded. Argo's revision can lag the base: when the base has since undone the
supersede (the image put back, a rewrite, the branch gone), the stale revision no longer stands
for this promotion, and nor do its health and operation phase — they are the later deploy's, and
reverting a deploy that broke is the likeliest way a supersede is undone — so the step waits for
Argo to sync the tip without the Degraded and Failed-operation Blocks, and judges the tip,
health gates included, once Argo has synced it (#265). *Stated, not enforced:* all of this reaches `ArgoSyncedStep` on the
PR path only. On the direct path a supersede moves `PushedSHA`, and so `LandedSHA()`, to the
superseding tip; once Argo syncs it, `revisionCarries` takes its `rev == LandedSHA()` shortcut
and the Application stays health-gated by the later deploy, so that deploy's Degraded health
still Blocks a direct promotion it replaced (#291).

### 4.2 Digests, not tags — and byte-minimal edits

Anything hoist writes to a manifest is `<repo>:<tag>@sha256:<digest>`. The digest comes from what
the source env is *running* (`status.containerStatuses[].imageID`), falling back to a registry
HEAD; a bare tag in the source is pinned on the way through. `gitops.Apply` replaces only the image
scalar at the recorded line/column; `gitops.Verify` re-parses before/after with `yaml.v3` and fails
the promotion if any difference is not an expected image scalar at an expected path, or if the line
count changed. Verify runs before `git add`, always. *Why:* the target repo uses
`imagePullPolicy: IfNotPresent`, so a re-tagged image is silently not deployed; and a
one-line-per-occurrence diff is the whole review surface for a production change.

Discovery is all-or-nothing: an `Application` wrapper whose `spec.source.path` does not exist
fails `gitops.Discover` (naming the wrapper, the Application and the path) rather than becoming a
warning — Argo could not sync that wrapper either, and a plan built over a repo hoist could only
half-read would be trusted for exactly the part it did not see (principle 5 weighed, doesn't
apply). An *unmanaged* directory is the mirror case and stays informational: nothing there is
promoted, so nothing is misreported (#12).

### 4.3 `pkg/` is activity-shaped

`pkg/*` packages never import `internal/`, never import a workflow engine, and their calls take
JSON-serialisable inputs and return JSON-serialisable outputs that contain **no secrets** —
credentials are resolved inside the adaptor from env, keychain, cluster or `op`. Correcting an
earlier claim here: not every package is a bare `func(ctx, In) (Out, error)`: `pkg/gitops`,
`pkg/resolve`, `pkg/redact` and `pkg/image`
are, but `pkg/git`, `pkg/forge`, `pkg/argo`, `pkg/rollout` and `pkg/registry` each expose a stateful
client *interface* (`git.Git`, `forge.Forge`, `argo.Argo`, `rollout.Rollout`, `registry.Registry`)
built once and called several times — a git worktree, a forge session, a kube client all carry
connection state a bare function per call would have to rebuild. What actually matters — no
secrets crossing the boundary, JSON-serialisable in/out, no `internal/` import — holds for both
shapes. *Why:* the same calls must be wrappable as Temporal activities by
`github.com/abradner/workflow` without change, and that library's boundary rule is that nothing
secret or unbounded crosses a workflow/activity edge.

`internal/service` sits above `pkg/` and `internal/engine` as the one use-case layer both the CLI
(`cmd/hoist`) and the TUI (`internal/app`) call for planning, starting, listing, resuming and
abandoning a promotion (§4.8) — it composes activity-shaped `pkg/` clients and `internal/engine`'s
step machinery into one call per use case. `pkg/` still never imports `internal/`,
`internal/service` included: `internal/service/imports_test.go` enforces both directions
mechanically (`pkg/...` never depends on `hoist/internal`, and `internal/service` never depends on
`internal/app` or a bubbletea package).

### 4.4 Public surfaces carry no cluster identity

PR bodies, commit messages, log lines, `testdata/`, and every doc in this repo contain no private
addresses, internal hostnames, or real kube context names. Example config uses placeholders
(`my-cluster`, `me/my-gitops`). `scripts/public-safety.sh` runs in CI over tracked files; rendered
PR-body and commit templates get a unit test with the same patterns. *Why:* this repo and the
first target GitOps repo are both public; a hostname in a PR body is indexed within minutes.

### 4.5 Production is gated by a person

An env listed in `envs.production` always goes through a PR, always requires the magic comment
unless the operator sets `approval: auto` for that env explicitly, and refuses direct mode outright
— the keypress that enables direct mode on a non-production env is not offered. The "deploying
straight to production" warning on the deploy path informs; it does not block (principle 5). It is a
real `gitops.Warning` (`WarnProductionTarget`) attached to the plan, not a string one renderer
prints, so the dry run, the confirm screen and the PR body all carry it — a warning only one
surface shows is a warning the reviewer of a PR never sees.
Config *defaults* may never weaken this; only an explicit per-env setting can. The same goes for
CI: no default ever ignores a check — `repos[].ci.ignore` is an explicit per-repo list, frozen into
`PromotionState.CIIgnore` at start, and the CI step names every check it ignored. A finished rollup
is not green until `repos[].ci.settle` (default 30s, frozen into `PromotionState.CISettle`; an old
state file's zero means no settle, the gate it began under) has passed since the PR opened — a
workflow that has not yet created its check-run is invisible to the rollup, and `ci.ignore` removes
the slow bot check that used to keep it pending. Settle covers the first wave of checks after the PR
opens only: a check created later (a job behind `needs:`, a `workflow_run`-chained workflow, a late
bot status) is not waited for. Envs with comment approval re-observe CI on every pass up to the
merge, and branch-protection required checks are the authoritative guard. *Why:* on the target
repo every `Application` auto-syncs with prune and self-heal, so a merge to `main` is the
deployment, and the app entrypoint runs `db:prepare` — a merge can migrate a production database.
`engine.DirectCommitGateStep` is checked through `Service.Preflight`, which `StartPromotion` calls
before any planning fast path — including the all-no-op short circuit — can report success
(`internal/service/start.go`'s `Preflight → freshness → … → no-op` order), so a direct promotion
into production is refused before either face gets to claim there was nothing to do.

### 4.6 `exec git`, not go-git

Commits, pushes, worktrees and ls-remote go through the `git` binary in a worktree created under
`$XDG_CACHE_HOME/hoist/worktrees/<id>` from the user's own clone. The user's checkout, branch and
index are never touched. That worktree and its local branch `hoist/<env>/<id>` are removed once
the promotion is observed landed, or abandoned. What gets deleted is derived — the directory
from the promotion's id, the branch from its id and target env — and the paths a state file
records are checked against that, never followed (`engine.CleanupTarget`); and before an
automatic removal the worktree and branch are themselves checked to hold nothing that is not on
the remote (`service.locallyRemovable`, `tipIsOnTheRemote`, R-011). Commit runs with a timeout (120s) and the UI says "waiting for signing
approval" after 5s. *Why:* the user's commits are SSH-signed via 1Password, which needs an
interactive approval and a config chain (`gpg.format=ssh`, `gpg.ssh.program`, `includeIf`) that
go-git would have to reimplement.

### 4.7 Dependency weight is a review criterion

Not imported, and a PR adding them needs a stated reason in this section: `argo-cd/v3` (83 direct
requires, 50 `replace` directives), `k8s.io/kubectl` (copy the ~60 lines of `rollout_status.go`
instead — Apache-2), Temporal SDK or server, go-git, kustomize `api`/`kyaml`, Bubble Tea layout
libraries, cobra (arrives for free if `abradner/workflow`'s `cli` is adopted later). Argo CD is
driven through the Kubernetes API alone: refresh = the `argocd.argoproj.io/refresh` annotation on
the `Application`, status = its `status` subresource. No Argo API server, no Argo token.

### 4.8 TUI structure

Codified from PR #10, the first UI-heavy PR, which had no stated convention for any of this and
adopted this shape as a proposal in `internal/app/doc.go` (§8, "building structure where no
convention is stated is a decision") — stating it here once means the next screen follows it
instead of re-litigating shape per PR.

`internal/app` holds the one root `tea.Model`: the screen stack, the window size, the theme
(built once from `tea.BackgroundColorMsg`) and the global keys. Every screen is a value-typed
model in its own package `internal/app/<screen>` with a `New(...)` constructor, a pure `Update`
that returns the screen's concrete type, `View() string`, and `SetSize`/`SetStyles` setters the
root calls on resize and theme change; the root adapts each one through its `Screen` interface
(`internal/app/screen.go`), so a screen never imports `app`. A screen's derived data — what it
shows, before any styling — lives in a file with no terminal dependency (`matrix/cells.go`) so it
is unit-testable as plain values; the model file only lays that data out. `internal/ui` holds the
shared palette, the frame chrome and the small shared widgets (the status bar), nothing
screen-specific. No layout library (§4.7) — no flexbox-for-terminals dependency, not no borders: a
screen's `View` is `ui.Frame{Title, Sections, Footer}.Render(styles, w, h)` (a titled rounded box
with rules between sections, footer always the terminal's last line), two panes are `ui.Columns`, a
sub-pane is `ui.Box`, and every `huh.Confirm` is drawn through `ui.Dialog` (lipgloss's
`Canvas`/`Layer` compositor, centred over the dimmed parent — the one place the compositor is
used; everything else composes with `JoinVertical`). Those helpers take their glyphs from
lipgloss's own `Border`, join panes with `JoinHorizontal`, and pad rows by cell width
(`ansi.StringWidth`, `ansi.Truncate`) — the one thing they do by hand, since a frame's body is a
list of already-rendered lines and `Place` would re-measure what `Frame` has just measured; a screen that hand-assembles `─` and `│` is
reimplementing `borders.go` and will get the width arithmetic wrong the way the pre-M10 screens
did (#85) — this M10 wording replaces an earlier "screens compose strings with `strings.Join`"
rule that had been read as forbidding borders outright, which was never the intent. Relative
times go through `ui.Ago`/`ui.Until`/`ui.Span` with a `now func() time.Time` the screen takes, so
goldens are stable. Every screen's tests render through `internal/ui/uitest`: `Golden` at 80×24
*and* 120×40 (exact line count, no line over width), one shared `-update` flag, and `Keys`/`Drain`
driving real keypresses — a confirmation is never tested by setting the bool a key would have set
(`huh.NewConfirm()` ships a zero keymap and ignores every key unless
`.WithKeyMap(huh.NewDefaultKeyMap())` is called; read the answer with `GetValue()`, never through
`Value(&m.field)`, which captures a field on the copy that built the widget — §9 entry 6).

Conventions every screen follows, each codified after a PR needed one and found none stated:

- **A screen requests navigation by emitting a message of its own concrete type**
  (`matrix.OpenPlanMsg`, `plan.BackMsg`) that the root's `Update` switches on to push or pop a
  screen — this is what keeps "a screen never imports `app`" true in the other direction too.
  Codified from PR #27 (the plan screen), which needed this convention and found none stated.
- **The matrix keeps a column cursor** (`matrix.Model.col`, moved by ←/→) so "current env" is real
  state (`CurrentEnv()`), independent of the row cursor. Columns come in pipeline order
  (`config.EnvsConfig.PipelineOrder`, derived from `envs.pairs`), the cursor starts on the first
  non-production column (`firstNonProductionColumn`), and it names the **target** of a promotion —
  `p` promotes INTO the cursor's env, taking the source from the one reverse pair (`SourcesOf`)
  when exactly one exists and leaving it for the plan screen to ask otherwise.
- **`internal/service` is the one use-case layer both faces call; the root depends on the narrow
  `app.Service` interface, not `*service.Service` itself.** Supersedes an earlier version of this
  bullet, which said `cmd/hoist` alone owned the CLI→TUI adapter (`buildResolveFunc`), that a
  screen never imports `config` (already false then: several screens import `internal/config` for
  `EnvsConfig` directly), and — until the T6 train — that history, tags, watch, restart and drift
  "remain plain function types built in `cmd/hoist/wiring.go` until they migrate". They have
  migrated. `internal/service` holds every use case once, for both the CLI and the TUI:
  planning, starting, listing, resuming and abandoning a promotion (`Plan`, `StartPromotion`,
  `List`, `Resume`, `Abandon`), the repo view (`RefreshRepo`, `Repo`), and the read-side ones the
  screens and their commands share — `OpenWatchApp`/`OpenWatchFamily` (watch), `RestartRead`/
  `RestartDo`/`RestartObserve` (restart), `HistoryDelta`/`HistoryRevision`/`LiveAge` (commit
  history), `OpenTagSource` (the tag picker) and `RunningImages` (the matrix's drift). Every
  cluster or forge client a use case needs comes from the service (`ArgoNamed`, `RolloutNamed`,
  `ForgeFor`, `RegistryFor`), none of which remembers a failure: a cluster or `gh` login that failed
  when first asked is asked for again, never remembered as broken for the session. `internal/app.Service` (`internal/app/service.go`) is the narrow, consumer-side interface
  `app.Model` depends on — `*service.Service` satisfies it directly, and a test fakes it with a
  plain struct.

  `cmd/hoist` is flags, rendering and wiring. `selectRepo` turns the flags and the config file
  into one `service.Settings` (the flag-over-config precedence for the repo, apps root, promotable
  prefixes, base and kube context is decided there; `service.NewResolveOptions` does the same for
  the digest-resolution flags);
  `serviceDeps` hands the service its real clients, through the one test seam `adaptors`; and the
  TUI's function-typed screens (`internal/app/watch`, `restart`, `history`, `tags`, `matrix`'s
  drift) are given *method values* of the service (`svc.RestartRead`, `svc.HistoryDelta`,
  `svc.RunningImages`, …) or a thin mapping onto the screen's own value types
  (`buildWatchFunc`, `buildTagsFunc`) — no use-case logic lives in `cmd/hoist/wiring.go`. A
  command prints a refusal or failure with `fail`/`failf` (`cmd/hoist/cmdutil.go`), which redacts
  the whole line (§4.10) — the TUI's origin-fallback warning and the unknown-command line are the
  two stderr prints that do not yet — and runs under `commandContext`. A screen may import `internal/service` for its
  plain value types (`service.Tick`, `service.PlanRequest`, `service.PlannedChange`) and
  `internal/config` for `config.EnvsConfig` (several screens render production/pairs directly) —
  but never `internal/app`, and never `registry`/`resolve` *policy*.
- **A screen that shows launcher-owned text takes plain values, not a function.** When what a
  screen displays is a string the launcher already holds (the config screen's redacted text and
  path), the root takes it through `WithConfigView(path, found, text)` and the screen's `New(...)`
  takes the same plain values — no func value, no `Init` fetch. `WithHistory`/`WithDrift`/
  `WithWatch` pass funcs because those screens *observe* something that changes; a func for
  static text would be a claim of liveness the screen cannot keep (principle 1).
- **A drive is owned by the session controller, never by the screen that watches it.**
  `internal/app/session.Controller` (a value type held on the root) is where starting, resuming,
  stepping, abandoning and listing a promotion or deploy all happen, off the screen stack
  entirely. The flight screen is built already attached (`flight.NewAttached`) to one controller
  entry and is a pure mirror of it — `Mirror(snapshot)` replaces its displayed state, and it
  issues no `tea.Cmd` that talks to a `Driver` or a channel itself. A screen that wants something
  done to its own drive asks with a message of its own concrete type (`ReobserveMsg`,
  `OverrideCINoneMsg`, `AbandonMsg`) and the root answers by calling the controller and routing the
  resulting `session.Change` values back onto whichever screen is attached to that build
  (`app.go`'s `apply`/`mirrorAttached`). `session.Event` deliberately carries no `Msg` suffix and
  stays out of `internal/parity`'s navigation registry — it is internal plumbing between the
  controller and the root, never something the operator triggers directly. *Why this shape:*
  before the controller existed, the flight screen owned its own driver and tick chain, so leaving
  it (esc) had to cancel that context or leak the goroutine — coupling "stop watching" to
  "cancel the promotion" by accident of where the state lived, wrong for a drive that waits on a
  human for hours (§9 entry 12). `x` (a screen's own "stop watching" key) is retired now that
  `esc` means exactly that and nothing more.
- **An async result is `scope.Do`/`scope.After`, and `Update` drops a `Foreign` one.**
  `internal/app/scope` stamps an async command's result with the screen instance that issued it: a
  screen is a value, so esc-then-reopen builds a brand-new `Model`, but the old instance's
  outstanding `tea.Cmd` isn't cancelled by that alone, and its answer can still land on a newer
  instance of the same screen kind (`plan.Model`'s `loadedMsg` racing a second `p`, `watch.Model`'s
  `snapshotMsg` racing a `w` on a different family). Every screen that issues its own async command
  builds it with `scope.Do`/`scope.After`, stamping the result with `scope.New()`'s ID (and again
  on any in-place reload), and its `Update` starts with
  `if scope.Foreign(m.id, msg) { return m, nil }`. Never stamp a spinner or cursor-blink tick —
  `internal/ui/uitest`'s `Drain` already drops those. `scope.Scope` (`Open`/`Ctx`/`DoCtx`) goes
  further, giving a screen a real per-instance cancellable `context.Context` rather than just a
  stale-result guard — `internal/app/plan` and `internal/app/restart` already build their calls
  through it. Not universal yet: `internal/app/tags` and `internal/app/matrix` predate `scope` and
  still guard the identical race with their own process-unique `gen` counters — correct, but a
  second shape for the same problem; a new screen uses `scope` from the start.
- **Keys come from `internal/ui/keys`.** The whole approved screen × key table lives there as data
  (`registry.go`), plus the stateless write-binding matcher — it rejects caps lock without shift only where
  the terminal reports them separately; a legacy terminal's bare capital counts as shift
  (§9 entry 13) — `Footer` (the shared status-bar layout), and `HuhKeyMap()`. Every screen in
  `internal/app` builds its key handling and footer through this package and implements
  `KeyScreen() keys.Screen` so the root's help overlay and activity log reach it generically. A raw
  `key.NewBinding` or `huh.NewDefaultKeyMap()` call anywhere under `internal/app` outside this
  package is a regression, frozen by `internal/copycheck`'s
  `TestNoKeyNewBindingOutsideKeys`/`TestNoHuhDefaultKeyMapOutsideKeys` rather than left to review.
- **The root intercepts `?`, `l` and `q` as keys, not as `*Msg`s.** `?` opens
  `ui.Dialog(..., keys.HelpTitle(s), keys.HelpView(s, kbd), ...)` for whatever screen is on top,
  when that screen implements `keyed` (`KeyScreen() keys.Screen` — promoted from the underlying
  screen's own `Model`, never redeclared on the `app` adapter) and is not `CapturesText()`; esc,
  `?` and enter close it, everything else is swallowed except ctrl+c. `l` pushes the activity
  screen for the same `keyed` top screen generically, rather than each screen emitting its own
  message. `q` quits only when the matrix is the only screen on the stack; anywhere else, and not
  mid-text-entry, it sets a one-line hint ("q quits from the matrix · esc goes back") and does
  nothing further. None of this needs an `internal/parity` row — the operation itself (quit,
  activity log) already has one.
- **The activity log is the root's record of what happened this session**
  (`internal/app/activity`, `l` on any `keyed` screen): an append-only, capped `Log` (50 entries,
  oldest dropped first) of every promotion started, landed, blocked or failed, every abandon, every
  browser-launch outcome — replacing the old single transient "notice" string that a later,
  unrelated keypress silently discarded (§9 entry 10 is the sibling bug this design avoids: the
  root's bottom row shows only the latest entry, truncated to the terminal's width with "…" when it
  doesn't fit, and is never appended past the screen's own frame — the full text is in the activity
  log (`l`)).

### 4.9 Configuration

Codified from PR #22's proposal (`internal/config`), which needed a stated shape for the config
file and found none:

- One typed struct per YAML mapping, decoded with `KnownFields(true)`: an unrecognized key is an
  error naming the file and the key, never a silently ignored typo.
- Defaults live in one `Normalize` step; nothing else fills in a zero value, so `Validate` and
  every consumer see the same filled-in config regardless of call order.
- `Validate` reports every problem it finds at once, each one prefixed with the file and the
  YAML path (`repos[0].envs.pairs.app-staging: ...`) — not the first problem only.
- A required value has no fallback: a missing `repos[].path` is an error, never a guess.
- The loader never execs a program, reads the network, or touches the repo it describes —
  loading config is pure decode-and-check, so `hoist config show` is always safe to run.

### 4.10 Digest resolution

Codified from PR #26's proposal (`pkg/resolve`, `pkg/registry`), which needed a stated shape for
how a digest is chosen and how a registry credential is scoped:

- `--digest-sources` is a priority order, first wins, default `pods,manifest,registry` — never a
  merge of several sources' answers into one.
- Pods win when they agree; a manifest pin that disagrees becomes the alternative, with a warning
  naming both digests, never a silent override (§4.2 principle 3, §8 "warn, don't block").
- An unreachable cluster fails the whole plan (the operator asked for the running digests, and
  planning from the registry instead would silently promote a different thing); an unreachable
  registry only unresolves the one repo it was asked about, since every other repo may still
  resolve.
- Every adaptor registers each credential value it loads with `pkg/redact` the moment it is read,
  and everything printed — the CLI's plan output and the TUI's plan screen alike (F10) — passes
  through it before reaching the terminal. A registry's own error response is never trusted beyond
  a fixed allowlist of status codes (F5): its free-form message and detail fields are never
  rendered at all.

## 5. Repository Map

`docs/repo-map.md` is the living boundary map: surfaces, trust boundaries, cross-cutting flows,
and the risk register — including `internal/service`, `internal/app/session`, `internal/app/scope`
and `internal/ui/keys` now that they carry real boundaries of their own. It exists because that
knowledge lives *between* files and can't be reconstructed by grep — and because cold-started
subagents and future sessions get no conversation context, only what's written down.

- **Read it before touching anything boundary-sensitive**: auth, tenancy, deletion/visibility,
  serialization, background delivery, routing, any external surface.
- **Update it in the same PR** as any change that moves an edge on it. Never leave it describing
  a stale security boundary — a wrong map is worse than no map, because it is trusted.
- Cite risk-register IDs (R-00N) from rules, PRs, and code comments, so the register stays
  load-bearing instead of decorative.

Two more docs are load-bearing for different readers, and a change to behaviour they describe
belongs in the same PR as the change: `docs/guide.md` is the operator's walkthrough of every
screen, key and stall (README links it as the user guide), and `docs/tui/mockups.html` with
`docs/tui/genframes.py` is where a screen's intended shape is drawn before it is built.

## 6. Development Essentials

```bash
mise install                                   # Go + golangci-lint, pinned in mise.toml
mise exec -- go build ./...
mise exec -- go test -count=1 -race ./...      # -count=1: no test cache; read the run count
mise exec -- golangci-lint run
./scripts/public-safety.sh                     # the §4.4 grep, same as CI
mise exec -- go run ./cmd/hoist --help
```

Config lives at `$XDG_CONFIG_HOME/hoist/config.yaml` (`~/.config/hoist/config.yaml` when unset, on
every platform — never `~/Library`), or wherever `--config <path>` points; state under
`$XDG_STATE_HOME/hoist/`; caches under `$XDG_CACHE_HOME/hoist/`. The cache holds three things, each
with its own lifetime: `worktrees/<id>` (removed when the promotion lands or is abandoned),
`repo-view/<hash>` (one per clone, rebuilt on refresh; `hoist gc` removes one no configured clone hashes to) and `registry/` (image config metadata by
digest, pruned by `hoist gc` after 90 days unused). `docs/config.example.yaml` is the
annotated schema. A missing config file means flags only; a broken one stops every command.
`hoist config show`/`hoist config path` print the effective config (defaults filled, `op` refs
redacted) and where it was read from.

Root flags shared by every subcommand and the no-command TUI launch (#105, #132): `--repo`,
`--apps-root`, `--promotable`, `--base`, `--kube-context`, `--digest-sources`, `--registry-auth`,
`--cluster-secret`, `--op-ref` — a subcommand's own flag of the same name defaults to the root's,
so `hoist --base dev promote` and `hoist promote --base dev` mean the same thing. Digest resolution
and registry auth follow §4.10's ordering; an empty `--registry-auth`/`--digest-sources` is refused
with `plan`'s own message on every face.

A command that takes no positional argument — `plan`, `promote`, `deploy`, `restart`,
`promotions`, `watch` — refuses any leftover one with a usage error naming it
(`parseFlagsOnly`, `cmd/hoist/main.go`), before the command does anything; it refuses in the
same way a flag given as the next argument of a value-taking flag (`--confirm-direct
--dry-run`). `flag.Parse` would otherwise drop the flags after a stray word, or lose the
swallowed one, in silence (§9 entry 16). `resume` and `abandon` take an id and parse through
`parseWithID`, which makes the same two refusals on either side of it; after a `--` every
argument is positional, so what follows the id is refused rather than parsed again (#254). The
root flag set (flags before the subcommand) cannot refuse a stray, since what it leaves over is
the subcommand, but it makes the swallowed-value refusal in its own form (#245): when a
value-taking root flag is given a subcommand's name as its next argument and no subcommand
follows (`hoist --kube-context promotions`), run refuses with exit 2, names both readings and
offers `--kube-context=promotions` for a value genuinely called that. A swallowed *flag* at the
root (`--kube-context --version`) is *not* refused — *interim, stated not enforced:* only a swallowed
subcommand name is checked.

### CLI commands

| Command | Purpose | Notes |
|---|---|---|
| `plan --repo <path> --from <env> --to <env> [--dry-run]` | Build a promotion plan; read-only | Resolves every source-env image to a digest first (§4.10). Prints the diff, untouched images, warnings and the Resolution section (digest/source/credential per repo, by name only). Without `--dry-run` it prints the same and exits 3 — `plan` never writes. `--digest` overrides one repo's resolved reference. |
| `promote --repo --from --to [--base] [--override-ci-none] [--direct --confirm-direct=<env>]` | Drive a promotion to completion (resumable) | Requires `repos[].github`. Builds the same plan `plan` would, then runs `internal/engine`'s pipeline: worktree → commit (signed) → push → PR → CI green (checks named in `repos[].ci.ignore` are excluded and named in the step's detail; all-ignored counts as no checks, so `ci.none` applies; a complete rollup waits out `ci.settle`, default 30s, from the PR opening before it is green — the first wave of checks only; a check created later is not waited for) → human approval (`hoist approve <id>`, or immediate under `approval: auto`) → squash-merge (refused if the PR's head has moved since this promotion last pushed it) → Argo refresh → rollout watch. A state file under `promotions/<id>.json` is a human-readable index only (never consulted for truth). A short-lived claim file (`engine.ClaimInFlight`) closes the race between two concurrent starts; a claim conflict is never auto-resolved — an earlier, more automatic design kept reintroducing the same reclaim race one layer up each time it tried to make a stuck claim self-heal (`claim.go`'s own package doc), so recovery from a genuinely abandoned claim is deleting its file by hand. `promote` refuses a second promotion into a target env with one already in flight (re-observed). All-no-op plans print "already current" and exit 0, touching nothing. A `--promotable` list that matches none of the source env's images is an error naming the prefixes, never that no-op (#237); a source env with no image references at all is still "already current". `--direct` commits straight to `--base` (`internal/engine.AllDirectSteps`) instead of opening a PR; requires `--confirm-direct=<env>` repeating `--to`'s exact value (refused otherwise); gated independently by `internal/engine.DirectCommitGateStep` against `envs.production` regardless of what the CLI or TUI believed (§4.5), and refused outright unless the repo's `envs.production` is configured. Every step past the push gates on `LandedSHA()` (derived from the state's `Direct` flag, never persisted). |
| `deploy --repo --env --image <repo:tag@sha256:…>` | `promote`'s sibling: write one caller-named ref into every occurrence of that image repo in one env | Same flags as `promote` minus `--from`, plus `--direct`/`--confirm-direct`. `gitops.BuildDeployPlan` errors if the image repo is absent from the target env. Rendered artifacts say *deploy*, never *promote*. |
| `restart --env <env> [--family a,b] [--confirm-production=<env>]` | Roll an env's Deployments, StatefulSets and DaemonSets without changing declared image refs | Restart is the one command that deliberately writes to the cluster instead of to git. Stamps `kubectl.kubernetes.io/restartedAt` on the live pod template of each (like `kubectl rollout restart`); Argo's three-way merge diff ignores it, so no drift. A family's Jobs, CronJobs and any other kind are named as not restarted, never dropped silently (#171). No plan, branch, PR or state file — re-running restarts again. Warns (never blocks) where a restart won't be graceful, per kind — an unpinned tag, one replica, a StatefulSet partition, a DaemonSet's `maxSurge: 0` — and above all an `OnDelete` update strategy, under which the stamp lands and no pod restarts until it is deleted: the watch then reports that workload as "stamped, not rolled", never as rolled, stops waiting for it, and the run still exits 0 (it did what a restart can). Production is gated not by §4.5's PR-and-approval pair (nothing is committed, so there is nothing to review) but by `--confirm-production=<env>` repeating the env exactly. |
| `promotions [--repo] [--archived]` | List promotion state files, phase re-observed against the forge/cluster | A terminal promotion older than `state.retain` (config, default 30 days, measured from its last activity) is archived into `promotions/archive/` — invisible to `findInFlight` by construction, never touched while still in flight however old. `--archived` also lists the archive. A promotion observed *landed* has its worktree and local `hoist/<env>/<id>` branch removed in the same pass (`Service.CleanupLanded`, R-011) — at landing, not at rollout, and never for one that has not landed. It ends with a one-line hint on stderr to run `hoist gc` when GC's own dry run (`Service.Collectable`: the orphan and registry-age checks, not the landed-promotion cleanup) finds more than 20 removable orphaned worktrees or more than 20 registry cache entries past the 90-day prune age (`gcHintThreshold`, each counted separately; exactly 20 prints nothing, `--quiet` does not hide it). It removes nothing (#298; no TUI counterpart, #246). |
| `resume <id>` / `resume --env <target-env>` | Re-drive a promotion from wherever `Observe` actually finds it | Never from the state file's recorded phase. |
| `abandon <id> --confirm-abandon=<id>` | Retire a promotion that never landed | Closes its PR and deletes its remote branch if it opened one, and removes its worktree and local branch (R-011); refused once the promotion has landed. |
| `gc [--dry-run]` | Remove what finished promotions left on this machine | `Service.GC`: `CleanupLanded` for every live state file; orphaned worktrees under `$XDG_CACHE_HOME/hoist/worktrees` (no live state file) only when the name is a promotion id, the directory is a registered worktree of a configured clone on that id's own `hoist/<env>/<id>` branch, and `git status` is clean — otherwise kept and named; repo-view directories (`repo-view/<16 hex>`) that no configured clone hashes to, removed through the clone that registered them when it still exists (a differently named entry, or a hash-named one that is not a git worktree, is kept and named); registry cache entries unused for 90 days (`registry.PruneCache`). `--dry-run` runs the identical checks and removes nothing. Never touches a state file, never automatic (R-011). No TUI counterpart (#246). |
| `watch --app <name> [--once]` | Read-only: one Application's sync/health/revision and its Deployments'/Jobs'/CronJobs' rollout progress | Never calls `Refresh` — only `Get`/`Deployment`/`JobLike`, since watching is not promoting. The TUI's `watch` screen package likewise imports neither `pkg/argo` nor `pkg/rollout`; a test pins its import list. |
| `config show` / `config path` | Print effective config / where it was read from | Pure decode-and-check; always safe. |
| *(no command)* `hoist --repo <path>` | Opens the env × family matrix TUI | See below. |

**What the drive commands print.** `promote`, `deploy` and `resume` narrate on stderr through
one `narrator` (`cmd/hoist/narrate.go`): a `hoist: <phase>` line as each preflight phase starts
(`service.Hooks.Progress`, and `PlanRequest.Progress` for digest resolution), a
`hoist: <step>: <what>` line as each step's Act starts (`service.Hooks.OnAct`, a step wrapper
only the CLI asks for — History hears of an Act only once it has returned) and a `…: done` line
when its outcome is saved — carrying the commit, the PR's URL, the merge —
(`service.Hooks.OnHistory`; only `acted` entries are printed, since a wait, a block and a
failed Act each already have a line),
and a `hoist: still … (15s so far)` line when the phase last announced has gone `silenceEvery`
without other output. Waits keep `waitingReporter`'s lines and its ten-minute heartbeat.
`promotions` and `abandon` announce their re-observation the same way (`ListOpts.Progress`,
`Service.AbandonWith`). A step that acts again prints nothing it has already said, so
`argo-refreshed`, which re-requests on every poll, appears once. From the point a command
builds it — after flag parsing and setup, before planning — the narrator is also the
`io.Writer` every other stderr line goes through, for two reasons: its `Write` redacts
(`pkg/redact`, §4.10), so nothing written from then on reaches the terminal unredacted whatever
its caller did; and it holds the one lock, since the "still" line is written from a second
goroutine. Usage errors and the setup errors before that point go to stderr directly, as they
always have; no credential is loaded that early. The narration writes nothing to stdout, which
stays the summary, the listing, or the plan. `--quiet` on those five commands drops
the phase lines, the act lines (start and "done", so the PR's URL then first appears in the
approval instructions) and the "still" lines, and nothing else. `resume` and `abandon` parse flags on either side of
their id (`parseWithID`) and refuse a second positional — `resume <id> --override-ci-none`,
the order the guide shows, used to leave the flag unparsed and silently ignored. That is a
change in what those two invocations do, stdout included: the first now honours its flag, the
second is a usage error where it used to run.

### TUI

`hoist --repo <path>` with no subcommand opens the env × family matrix; every promoting/deploying
action there drives the identical `internal/engine` pipeline `promote`/`deploy` do — commit, push,
PR, CI, approval, merge, Argo refresh, rollout — through `internal/service`/`internal/app/session`.
Browsing the matrix, the tag picker and the plan/deploy confirm screens is read-only until Enter
confirms a plan. Every cell carries its state as a word (pinned, unpinned, split, external,
drifted) — split is judged per image repo on builds, so one tag pinned to two digests is split and
a bare tag beside the same tag pinned is not (#118); a production column is marked `⚠` (#86). `r`/
`F5`/`ctrl+r` re-ask the cluster what each env runs straight from the pods, never the planning
resolver's one pick, so a partial rollout reads "2 builds running", and the drift sentence names
whether it compared by digest or by tag (#122).

Keys, from `internal/ui/keys/registry.go` (the one source `internal/copycheck` and the help
overlay both enforce — a write action always shows as `shift+<letter>`, never a bare capital,
since a legacy terminal can't tell shift from caps lock, §9 entry 13):

| Key | Meaning | Where |
|---|---|---|
| `enter` | primary action (open menu/flight, run item, start promotion/deploy, review tag) | every screen except flight, watch, config, activity |
| `esc` | back — never cancels a running drive | every screen |
| `?` | help overlay for the current screen | every screen |
| `l` | activity log | matrix, plan, deploy, tags, flight, watch, restart, config |
| `q` | quit; asks first if a drive is running; only quits outright from the bare matrix | matrix, elsewhere sets a hint |
| `ctrl+c` | quit immediately, no confirm; after exit every in-flight promotion id is printed with its `hoist resume`, from any screen. Swallowed while the `q` quit-confirm dialog is open | every screen |
| `r` / `F5` / `ctrl+r` | re-observe / refresh / reload / rebuild from origin | matrix, plan, deploy, flight, watch, restart, tags |
| `o` | open PR | matrix, flight |
| `p` | promote into the cursor's column | matrix, menu |
| `t` | deploy a tag | matrix, menu |
| `w` | watch family/target | matrix, menu, flight |
| `c` | read-only config view | matrix |
| `d` | toggle yaml diff | plan, deploy |
| `e` | override digest (`--digest` equivalent; both validated by the one predicate `image.ParseOverride`, #102) | plan |
| `/` | filter | plan, tags |
| `space` | tick/untick a repo | plan |
| `tab` | switch pane (table/flight, repos/impact, list/commits) | matrix, plan, tags |
| `shift+r` | restart family (write; the restart screen's own confirmation is `enter`, and a production restart there takes a `huh.Confirm`) | matrix, menu |
| `shift+x` | abandon (write) | matrix, flight |
| `shift+d` | direct mode (write) | plan, deploy |
| `shift+c` | override `ci.none: prompt`'s block (write; per promotion, never a launch flag or config default, §4.5; recognised by `engine.IsCINonePromptBlock`, #103) | flight |
| ↑↓←→, `pgup`/`pgdn`, `home`/`end` | move/scroll/page | every list/viewport screen |

The tag picker groups tags by `tags.Classify` (releases, then digest-named, then moving tags like
`latest`/branches, each under its own divider, #91) since no registry marks a tag's kind, and shows
the commits and migrations (`pkg/migrate`) between the declared build and the one under the cursor
— `tab` into the list, `→` opens a commit in a scrolling reader (`pgdn`/`pgup` page the body,
`home`/`end` jump to its ends, #120); `enter` there reviews the change (`space` is unbound on this
screen). A split target env names every
declared reference in its header and says which one the commit count runs from (#119). Choosing a
tag opens the deploy confirm screen rather than writing anything directly: it shows the diff the
pick would make and takes Enter, so no write in hoist skips a diff and a confirmation. The plan and
deploy confirm screens lead with the work, not the mechanism ("rolling out N commits · M migrations
· replacing v1, live 34 days").

### Cross-cutting

The two faces are held in step by `internal/parity`: a registry test that parses the subcommand
dispatch, every flag set and every navigation message the TUI root switches on, and fails when any
of them has no row, or a row with one side empty cites no issue. Every row is two-sided as of the
parity arc (#101–#104, #132); a `Gap:` reappearing has to name the issue that closes it.

Golden files under `testdata/golden/` regenerate with
`mise exec -- go test ./pkg/gitops ./internal/app/... ./internal/ui/... -update` (one shared flag,
`internal/ui/uitest`; files are `<name>-<w>x<h>.txt`); the fixture repo is `testdata/repo`
(synthetic, placeholder-only — §4.4).

The dev-machine form matters: the `mise` shim for `go` errors with `No version is set for shim: go`
outside a directory that pins one, so use `mise exec --` or run from inside this repo.

### 6.1 Known Environment Gotchas

Things that cost real time to discover once — don't rediscover them. Add entries as they're found;
add rather than rewrite.

Seeded at init from the design session rather than left empty (deviation recorded in §11):

1. **`gh auth token` cannot list GHCR tags.** Symptom: `DENIED: permission_denied: The token
   provided does not match expected scopes` from `ghcr.io/v2/<repo>/tags/list`. Cause: `gh`'s
   OAuth token lacks `read:packages`; the GitHub *packages* REST API (`/user/packages/…/versions`)
   403s for the same reason. Workaround: any other source in the registry auth chain — a PAT in
   `GHCR_TOKEN`, a docker keychain entry with `read:packages`, or the cluster's pull secret
   (config `registries[].cluster`), which is what worked during design.
2. **A Docker Desktop keychain entry can exist and still fail.** `~/.docker/config.json` with
   `credsStore: desktop` may hold a GHCR credential whose scopes don't cover tag listing; the error
   is the same as (1). Don't conclude the chain is broken from one source failing — hoist tries
   the next and reports which one succeeded.
3. **GHCR tag lists are unordered and carry no timestamps.** `tags/list` returns `v…`, `sha-…`,
   branch names and `latest` interleaved; sorting by date needs the config blob per tag (index →
   platform manifest → config), which hoist caches by digest. Prefer the app repo's git tags for
   ordering when the image repo is mapped.
4. **`mise` shim for `go` fails outside a pinned directory** — see §6. `go version` in a random
   shell prints `No version is set for shim: go`; it is not a broken install.
5. **go-gh's REST client rewrites C0 control bytes in response bodies to caret notation.**
   Symptom: a test that feeds a raw `\x1b` (or `%q`-escaped `\x1b`, which JSON rejects
   outright) through a fake `POST`/`GET` handler never sees ESC in the decoded string — it sees
   `^[`, and a "strips terminal control sequences" assertion passes or fails for the wrong
   reason. Cause: `go-gh`'s `api` client sanitises the body before decoding. Rule: a test for
   control-byte stripping drives the sanitiser (`clean`/`cleanLine` in
   `pkg/forge/github/history.go`) directly with the bytes it cares about, and dumps `%x` when a
   string's bytes matter — tool output renders raw controls as `^[`/`^G` too, so eyes cannot
   tell the two apart.
6. **zsh arrays are 1-indexed.** A scripted `gh pr edit` loop of the form
   `${bodies[$((i-1))]}` over a stack's PR numbers installed every body one PR off, silently —
   `gh pr edit` succeeded on each. Rule: scripted per-PR edits carry explicit `<number>:<file>`
   pairs, never a parallel array indexed by loop counter; and read one edited PR back before
   trusting the loop.
7. **`gh pr merge --delete-branch` (and `git checkout main`) fail in a worktree when `main` is
   checked out in another one.** Symptom: `'main' is already used by worktree …` *after* the
   merge; the merge itself succeeded. A following `git reset --hard origin/main` then runs on
   whatever branch *is* checked out. Rule: check `gh pr view <n> --json state` before retrying a
   merge that printed this, and never chain a `checkout main` with a `reset --hard` in a
   worktree — start the next branch with `git checkout -B <name> origin/main` instead.

## 7. CI & Deployment

`.github/workflows/ci.yml` runs on every push to `main` and every pull request, with **no path
filters**: `test` (`go vet`, `go build`, `go test -count=1 -race ./...`), `lint` (golangci-lint v2),
`public-safety` (`scripts/public-safety.sh`, §4.4) and `release-config` (the snapshot build
described below). All four are required for merge once
branch protection exists — it does not yet; until then the merge gate is the operator go-ahead in
§8 plus a green rollup you have read job-by-job. Renovate (`renovate.json5`) opens grouped
dependency PRs on a weekly schedule; it is scheduled tooling, never a PR gate.

Deployment is `go install github.com/abradner/hoist/cmd/hoist@latest`, which resolves to the newest
`v*` tag once one exists (and `main` until then), plus prebuilt binaries from goreleaser
(`.goreleaser.yaml`) on every tag push (`.github/workflows/release.yml`: `go vet`, the race suite
and the public-safety grep run at the tag before anything is published). `ci.yml`'s
`release-config` job snapshot-builds every target on every PR and asserts the linux/arm64 binary
prints its `*-SNAPSHOT-<sha>` version, so neither the config nor the ldflag can rot between tags. A Homebrew tap needs its own repo and is not built (issue
in the tracker). The version string is the ldflag when goreleaser set it, else the module version
Go embeds for a `go install` at a tag, else `dev` (`versionString`, `cmd/hoist/main.go`).

Two universal cautions, whatever the pipeline:

- **A skipped job is not a passing job.** A green run where path filtering skipped half the suite
  means that half never saw the commit. Check what actually ran before trusting the check.
- **A test job that cannot distinguish "everything passed" from "nothing ran" is not a gate.**
  When a test runner is swapped, changing the local command is half the job: read what CI actually
  invokes and confirm the run count it reports is non-zero. (A generated workflow in a sibling
  repo kept running the abandoned runner against an empty directory — green on every push while
  executing zero examples, because "no tests found" was a success to it.) Applies equally to any
  generated pipeline adopted wholesale.
- **A gate fails only for reasons inside the diff.** Dependency currency belongs to scheduled
  tooling (dependabot, audit jobs), not to a PR gate — nothing should be able to redden a PR that
  changed no dependencies, on a schedule set by someone else's release cadence. A gate that cries
  wolf gets ignored, including on the day it is right. (Instance: a generated scanner wrapper
  passed `--ensure-latest`, so an upstream release turned every PR in a sibling repo red while
  reporting a version fact through the channel reserved for security failures.)
- **A merge is not a release** — if images/artifacts build from tags only, merged work has no
  deployable artifact until a tag exists. Since the release workflow landed this is literally
  true: `go install …@latest` and the binaries both follow the newest `v*` tag, and pushing that
  tag is the release step, with its own approval (batch-review Phase 8) — never a side effect of
  a merge.

## 8. Working Rules

The portable core. These rules are pre-filled from hard-won convention across this repo's sibling
projects; adjust only with reason, and record the reason (see §10).

### Planning & approval

- Propose an implementation plan for any moderately or highly complex change, and get it reviewed
  and approved before making edits. Don't dive into large builds or refactors on your own read of
  the situation.
- For anything genuinely ambiguous or not yet decided by the operator, prefer the reversible
  option and leave a clear marker rather than picking silently. Two-way doors over one-way doors.
- **Building structure where no convention is stated is a decision, not a default.** When a change
  introduces more than trivial structure (a new page/screen, a new service layer, a new module
  shape) and §4 states no convention for that surface, do not silently invent one — and do not
  treat "match the surrounding code" as cover: over undesigned code that instruction *propagates*
  the blur. Adopt a pattern, then name it in the PR body as an explicit proposal ("no stated
  convention for X; this PR uses Y; codify or correct"). The operator's review then decides a
  standard once, instead of re-litigating shape per PR. (Motivating instance: a sibling repo's
  first UI-heavy PR mixed layout, scaffolding, and domain components with no container/presenter
  separation — the agent had nothing to follow, faithfully extended the existing blur, and the
  standard got stated for the first time as a review comment, the most expensive place to state
  it.)

### Landing changes

- **Every change lands through a pull request** — including one-line copy tweaks. Size is not the
  criterion. (Motivating instance: a few commits went straight to `main` during a sibling repo's
  init. Automated reviewers fire on the ready-for-review edge, so a direct push is a change nothing
  reviewed, and `main`'s history stops meaning "reviewed states".)
- Opening a PR is not merging it. Push permission is granted per session — ask once before the
  first push unless already told.

### Destructive & outward-facing actions

- Destructive actions (dropping data, deleting files you didn't just create, rewriting published
  history) and outward-facing actions (publishing, sending, deploying) need explicit approval,
  every time. Approval for one instance is not approval for the next.
- **Merging is gated on a live go-ahead, and every new session starts assuming the manual gate.**
  A completed review, green CI, a finished followup, and an auto-mode session default are none of
  them authorization. Report readiness and stop.
  - A **conditional, forward-looking** go-ahead is still a go-ahead: "merge this train once #38 is
    resolved" names the batch and states the condition, and covers merging while the operator is
    away. It authorizes *that* batch only.
  - A **session-scoped carve-out** ("auto-merge only trivial mechanical PRs tonight") is valid when
    the operator sets it — at session start, as their own policy choice. Treat it as a one-session
    precedent and ask again next time; anything touching auth, scopes, custody, or an API contract
    stacks and waits regardless.
  - Ambiguous continuations ("continue the stack flow") are **not** authorization. Ask briefly,
    citing this rule so it doesn't read as timidity.
  - **Do not propose loosening this.** The operator's position is that they would like to soften it
    eventually but that harnesses are not reliable enough yet. Offering options is fine when they
    are the one setting session policy; advocating for less gating mid-stream is not.
- Never force-push or rewrite published history without an explicit, current go-ahead.
- **Visibility and content are separate axes.** Before making anything public, do not let a narrow
  confirmation (repo name, a visibility toggle) stand in for consent to the *content* — git
  history, comments, and design docs go out too. Separately flag anything describing a
  still-unfixed vulnerability or written more candidly than the operator likely pictured, and ask
  about that specifically. (A sibling repo was pushed public with candid commit messages
  documenting exact vulnerabilities, one of them still live in the code at push time; it had to be
  flipped back to private immediately.)
- If you encounter a violation of a safety rule already committed (a plaintext secret, a
  destructive migration lying in wait), flag it immediately — finding it is not the same as
  having caused it, and silence helps nobody.

### Tooling version floors

- **A version floor is an interrupt, not a workaround.** When a skill or workflow depends on
  tooling at or above some version and the environment is below it, stop and tell the operator
  what to upgrade. Do not silently take a degraded path, reimplement the missing capability by
  hand, or work around it — the operator can fix an install in seconds, and the workaround is
  what ends up load-bearing and unreviewed.
- Distinguish **fixable** from **unavailable**. A missing or outdated tool is fixable: interrupt.
  A capability the platform genuinely doesn't offer here — wrong host, feature not enabled for
  this repo, a documented limit — is unavailable: take the documented fallback and record why.
- Name the floor and the exact upgrade command when you interrupt. "Your `gh` is too old" costs
  the operator a search; "`gh extension upgrade stack` — `merge` landed in v0.1.0" does not.
- The same applies mid-run: if tooling turns out to be below the floor after work has started,
  stop and say so rather than finishing on the degraded path and reporting success.
- **Adding a dependency can raise the project's floor without asking.** Package managers resolve a
  new dep's own requirements by bumping yours. After any dependency add, read the manifest diff for
  the language/toolchain lines specifically; if a dep forced a bump, pin the *dep* to the newest
  version whose floor matches the repo rather than raising the repo. A toolchain bump touches the
  production image and is a deliberate decision, not a side effect of installing something.
  (Instance: `go get <dep>@latest` rewrote `go.mod`'s Go version and deleted the `toolchain` pin,
  breaking the Docker build against a pinned base image. The `test` job still passed — only `build`
  caught it.)

### Configuration

- Fail fast on boot: never provide fallback defaults when reading *required* configuration.
  Missing required config must raise at startup rather than silently degrade. Defaults are fine
  for genuinely optional tuning knobs. (This isn't hypothetical: a sibling repo baked a stand-in
  value into an image-wide ENV to make a build step pass, which would have silently defeated this
  rule in production. If a build step needs a stand-in, scope it to that step, never image-wide.)
- The same explicitness applies to what the code writes: anything persisted that holds data states
  its permissions explicitly rather than inheriting the process umask. (Database dumps in a
  sibling repo landed world-readable because the dump path never asserted a mode.)

### Review feedback

- **A finding is a claim, not a verdict.** Whether it comes from a bot, a human, or your own
  earlier session: trace or reproduce it before acting on it. Ask whether the flagged path is
  actually reachable. When a finding says code and docs disagree, work out which end is wrong
  before "fixing" either. Declining findings has to actually happen — a round that accepts every
  finding is a warning sign, not a good score.
- **Verify a delegated claim against the artifact before relaying or acting on it.** Read the
  diff, grep the branch, run the command — a subagent's report is a claim like any other. (Two
  agents once filed contradictory security reports and *both were correct about different
  artifacts*; only diffing them resolved it, and doing so exposed a real defect — a branch that
  deleted a control introduced by the PR below it, which the final merge accidentally restored.
  Merged-result-correct but per-PR-wrong is exactly what a reviewer catches and loses trust over.
  Separately, an agent has returned a placeholder summary while having done complete, correct work:
  believing the report would have discarded it.)
- Reject suggestions that violate the rules in this file, and say why. Automated reviewers read
  this file too; that's expected — reviewer-side agents should review fully as normal, and rules
  here that bind only author-side agents say so explicitly.

### Testing & verification

- **Verify the output, not the instrument.** Green means nothing threw, and nothing more. Before
  claiming something works, name the artifact it should have produced and go look at it — the
  rendered page, the written file, the actual rows. A tool reporting on itself is not the
  artifact: `git bundle verify` once passed on backup bundles that could not actually be cloned,
  because the verifier checks internal structure, not that the bundle can reconstitute a repo —
  the suite that replaced it performs a real clone.
- **Prove a new test can fail.** For any bug fix: write the regression test, confirm it passes
  with the fix, revert just the fix, confirm the test fails for the right reason, restore the fix.
  A test that was never seen to fail hasn't proven anything. This is part of writing the fix, not
  review debt to defer — one reviewer's "add regression coverage for your own fix" finding recurred
  three times across a single PR series and was right every time. And the mutated code must
  *compile*: a build-failed mutant proves nothing (re-learned three times in one night).
- **For any isolation or authorization test, name the attacker and write *their* request.** A spec
  that asserts the mechanism's own definition back at itself cannot fail for any input — it reads
  like coverage and gates nothing. If you cannot describe an input that would make the assertion
  fail, the test is documentation, not a gate. (A tenancy spec built its record through the very
  scope it claimed to test; the actual cross-tenant hole sat unnoticed until a reviewer read the
  middleware and the controller together.)
- **Inference from a plausible nearby cause is not diagnosis.** During a platform outage, a red
  main was attributed to the outage's known error; the outage was real but unrelated, and the
  actual job failure had been there all along. Wait for the real signal and read the actual
  failure before naming a cause.
- **Watch the setup, not just the assertion.** Four tests in one feature passed against genuinely
  broken code because their setup could never exercise the branch — an assertion on node count
  only, a fixed `now` so the fade never completed either way, a payload rejected as malformed
  before its size mattered. Also beware a test that captures current behavior so faithfully it
  archives the defect.
- Ask what else satisfies your assertion — a count-based check that an empty-state row also
  matches, a visibility check that passes for a scrolled-away element. When asserting absence,
  include a positive control so a broken probe can't read as success.
- Every conditional branch that encodes real logic gets a test that exercises it — especially the
  rare/edge branches, not just the happy path.

### Git hygiene in shared checkouts

- **Create branches only from an explicit start point** (`git checkout -B <name> origin/main`) when
  anything else might be operating in the same checkout, and check `git branch --show-current`
  before any operation that depends on HEAD. (A "one-line docs PR" silently inherited five feature
  commits from an in-repo builder agent's branch and was reviewed in that state. "Only one builder
  running" is not "only one git user"; prefer worktree isolation for delegated builders.)
- **Never pair `git stash` with a later `pop` unless the stash verifiably created an entry.** A
  stash on a clean tree stashes nothing, and the paired pop then pops whatever stranger's entry was
  on top of a stack you don't control. For "test against a clean copy", use `git show REV:path` or
  a scratch worktree instead of stashing at all.

### Layered checks

- Apply the **deletion test** to any validation that exists in more than one place: enforcement
  exists exactly once; anything layered on top must, if deleted, change only politeness (a
  friendly error instead of an ugly one), never possibility. If deleting either check would make a
  new state possible, you have enforcement in two shapes, and they will drift.

### Documentation & discovered work

- Docs describing a boundary or behavior change in the same PR as the change. A doc describing a
  boundary that no longer exists is worse than none, because it is trusted.
- Log discovered work (bugs found in passing, deferred improvements) in the external tracker —
  never a PR body or a code comment. A triage table in a PR body goes stale between rounds and
  vanishes on merge.
- When you fix a subtle bug or get burned by a non-obvious behavior, write the general form of the
  lesson into §9 before moving on — same session, not later.
- **A review comment that names a missing standard forks.** "We need a convention for X" /
  "this pattern was never established" is not an instance finding — resolving it means both
  fixing the instance *and* codifying the standard into §4 (or the doc §4 points to) in the same
  round; if the standard needs real design time, ticket it in the tracker with the review link.
  A convention stated only in a review thread doesn't exist for the next session — the thread
  dies with the PR, and the next agent re-improvises. (This is §9's ratchet, aimed at
  conventions: incidents accrete into gotchas, review-discovered standards accrete into §4.)

### Tooling

- Use the agent's structured file tools rather than `cat`/`sed`/shell here-docs for inspecting
  and modifying files during a session. (Scope: this governs session file operations; committed
  shell scripts do what shell scripts do.)

### Which shipping flow

- The default is one PR at a time: react to feedback immediately, merge when green. Use
  `.claude/skills/single-pr` — it makes that default rigorous rather than merely simple.
- Several PRs open together as one body of work is a different regime: use
  `.claude/skills/batch-review` (fan out, feedback write-only until synthesis, one followup PR).
  It is opt-in for genuine multi-PR fan-outs, not a replacement for the default. The tell is
  reviewer attention fragmenting across live threads, not the size of the diff.
- Both skills read `docs/pr-review-machinery.md` for the parts that don't differ between them —
  reviewer triggers, the three-surface comment harvest, triage, the round cap, and the green-signal
  traps. It is the canonical copy; don't restate it in a skill, and don't let a skill contradict it.
- When more than one branch is in flight against the same code — or any branch went through an
  agent-performed merge or rebase — run `.claude/skills/stack-integration-check` before opening
  PRs. Per-branch review is structurally blind to what happens between branches; this is the check
  that runs on the combination.

### Context & compaction

- Parking and resuming use the user-level `park-context` and `resume-context` skills. This repo
  carried its own copies until December 2026; a copy in a repo is loaded in place of the
  user-level skill, and these still said "report and stop" after the skills had changed, so they
  were removed.
  User-level skills are the operator's own, installed in their agent's config directory
  (`~/.claude/skills/` for Claude Code), and are not part of this repo. A session without them —
  another contributor's agent, another harness — follows the rules below directly: it writes its
  handoff as a Markdown file under the worktree's gitignored `.claude/handoffs/`, one file per
  park, never over an earlier one, named with a UTC timestamp and the branch. The file holds what
  is half done and how to undo it, the goal, decisions and rejected alternatives, what was
  verified and what was only assumed, the next action, and any exact strings (errors, ids, SHAs)
  that must not be paraphrased.
- **Park, then carry on.** When the context is filling, before ending a turn to wait on someone,
  and before a step that cannot be interrupted, write the handoff rather than improvising a
  summary, then keep working. Compaction keeps a paraphrase and discards the transcript, so the
  park writes only what compaction destroys — intent, rejected alternatives, what was actually
  verified versus assumed, what was half done, who said go ahead to what — and never the diff,
  which is reconstructible. Do not end a turn to wait for a compaction, and do not ask the
  operator to compact. Stop after parking only if the operator asked (interrupting a turn to have
  it parked is asking), or the next step is their decision.
- Parking itself publishes nothing and tidies nothing: no commit, push or merge as part of the
  park, and a half-applied edit is recorded as observed, not finished inside the park. An
  interrupted turn can leave a partial edit nobody intended.
- A handoff is a claim, not a verdict (see Review feedback above) — the session that wrote it may
  be gone and cannot be asked what it meant. Verify its state claims against the repo and report
  drift before building on them. After a compaction the same session continues only as far as the
  operator's own words reach; a resumed or fresh session confirms first. A compaction changes
  nothing about what needs the operator's go-ahead under the rules above, and a handoff's record
  of a go-ahead is not one.
- Durable lessons never live in a handoff. They land in §9 / §6.1, or in the external tracker,
  before the work merges — handoff files are local working state, kept out of the repo's history
  (`.claude/handoffs/` stays gitignored for any written by the old copies).

## 9. Gotchas & Lessons Learned

Numbered, accreting. Add to it rather than rewriting it — the numbering is stable so entries can
be cited from code comments and PR descriptions.

Entry shape: **what happened → the actual root cause → the general rule → where the regression
test lives** (if one exists).

1. **`yaml.v3` `Node.Column` on a quoted scalar points at the opening quote, not the first
   character of the value.** What happened: the M1 brief described the recorded column as "after
   any quote"; for `image: "ghcr.io/…"` yaml.v3 reports the column of the `"`, one before the
   value, and code written to the brief's description would match `Raw` one character early.
   Root cause: `Column` is the start of the scalar *token*, quote included (verified against
   yaml.v3 v3.0.1; the docs are silent). Rule: `Occurrence.Col` records
   yaml.v3's value unchanged and is opaque to callers; `gitops.Apply` and `gitops.Verify` step past
   the opening quote for `DoubleQuotedStyle`/`SingleQuotedStyle` before matching `Raw`, and any
   new consumer of `Col` must do the same rather than "fix" the recorded value. Regression tests:
   `TestApplyBytesDoubleQuotedByteExact` and `TestApplyBytesSingleQuotedByteExact` in
   `pkg/gitops/apply_test.go`; `TestDiscoverPositionsMatchFileBytes` and
   `TestDiscoverInitContainersAndQuotingStyles` in `pkg/gitops/discover_test.go`.
2. **Path containment on the write side alone leaves the read side to supply the value.** What
   happened: `ResolvePath` (lexical `Rel` + `EvalSymlinks` under the resolved root) guarded
   `Apply`'s `Edit.File`, but `Discover` still joined the apps root, each `spec.source.path` and
   each YAML file directly, and `os.ReadDir` lists a symlink as a non-directory entry that
   `os.ReadFile` then follows — so a symlink committed in a PR could feed an external manifest's
   reference into a plan that writes an in-repo target. Root cause: the containment was added
   where the bytes leave the process, not at every join of a repo-relative path to the root.
   Rule: every join goes through `ResolvePath`, read and write; a new reader of a repo-relative
   path calls it before `ReadDir`/`ReadFile`. Regression tests: `TestDiscoverRefusesSymlinkOutsideRepo`
   and `TestDiscoverFollowsSymlinkInsideRepo` in `pkg/gitops/discover_test.go`.
3. **`yaml.v3` accepts more key layouts than `image: value` on one line.** What happened: the
   start-of-scalar check in `ApplyBytes` matched the literal `image:`, but yaml.v3 also parses
   `image : ref` (blanks before the colon), `-   image:` (more than one blank after the item
   marker), the explicit-key form `? image` / `: ref`, and `image:` with the value on the next
   line — all discovered and planned, then refused only at write time. Root cause: discovery
   recorded what the parser accepted; the write path recognised a narrower grammar, and the two
   were separate code. Rule: one predicate, `checkScalarStart`, is called by `occurrenceAt` at
   discovery and by `replaceInLine` at write; one-line variants are accepted, and a value that
   does not share a line with its key is refused at discovery, naming file and line. The
   discovery call is politeness (§8, layered checks) — deleting it moves the refusal, never the
   write. Regression tests: `TestApplyBytesKeyColonSpacingByteExact` in `pkg/gitops/apply_test.go`;
   `TestDiscoverRefusesKeyAndValueOnDifferentLines` in `pkg/gitops/discover_test.go`.
4. **`docker/cli`'s `config.Dir()` is a `sync.Once`, so a test pointing `HOME` at a synthetic
   `~/.docker/config.json` only works if it is the first thing in the process to resolve the real
   keychain.** What happened: a second test doing the same with a different `HOME` does not get
   its own directory — it silently resolves against whichever directory the first resolution
   already cached, which outside a carefully ordered suite is the operator's real
   `~/.docker/config.json`: a plausible credential for a plausible registry, not a loud failure.
   Root cause: `github.com/docker/cli/cli/config`'s `Dir()` reads `DOCKER_CONFIG`/`HOME` once per
   process behind a `sync.Once` and caches the result; go-containerregistry's
   `authn.DefaultKeychain` calls back into that same cached directory on every `Resolve`, so env
   vars set after the first resolution have no effect on it. Rule: at most one test per process may
   exercise the real `authn.DefaultKeychain` with a synthetic `HOME`; every other test that needs a
   keychain passes an explicit `AuthConfig.Keychain` (a fake, never nil) so it is deterministic
   under any run order or `-run` filter. Regression test: `TestDefaultKeychainReadsDockerConfig` in
   `pkg/registry/registry_test.go` is the one test in this branch that touches the real keychain;
   `TestCredentialsAreRegisteredProcessWide/keychain_password` in the same file deliberately uses a
   `k8s.StaticKeychain` instead of a second real one, precisely to avoid this trap.
5. **go-containerregistry resolves a keychain or `exec` credential link the moment it is built,
   not the moment it is chosen — so building every source in the order up front runs all of them.**
   What happened: constructing a `link` for every configured auth source before trying any of them
   would mean resolving each one immediately (a keychain hits disk; `op` execs a program), even for
   a source the chain's walk never reaches because an earlier one already answered, and even for
   `op` when the operator never opted it in with `--op-ref`. Root cause: naming a source in
   `--registry-auth` states an order to try, not a set to prepare; conflating the two pays for I/O
   and process execs the resolution never needed. Rule: `Client.do` calls `Client.link` for one
   source at a time, in order, and stops at the first that succeeds; the cluster secret and `op`
   are additionally cached per-`Client` (`cached[T]`) so a second attempt against another host does
   not re-run them, but neither runs at all unless the caller lists it and the order actually
   reaches it. Regression tests: `TestOpRunsOnlyWhenConfigured` in `pkg/registry/registry_test.go`
   asserts `op` execs zero times without an `OpRef`; `TestPlanBuildsOnlyTheAdaptorsItNeeds` in
   `cmd/hoist/resolution_test.go` asserts the CLI builds no cluster or registry adaptor beyond what
   `--digest-sources` actually calls for.
6. **A `huh.Confirm` built without a keymap ignores every key, and a test that sets the bool
   the key would have set cannot notice.** What happened: the tag picker's `D` gesture shipped
   broken in M6 (#43) and was fixed in M8 (#73), which is where the real-keypress test pattern
   came from; the plan screen's mode-switch dialog (`m`, then `y`/`enter`) shipped broken in PR
   #27 and stayed broken through every PR until the M10 train (#85) — the M8 fix was applied to
   the screen it was found on, not searched for. Both had passing tests the whole time. Root
   cause, two halves: `huh.NewConfirm()` ships a zero `KeyMap`, so `y`, `enter` and the arrows do
   nothing unless `.WithKeyMap(huh.NewDefaultKeyMap())` is called on the standalone field; and
   `Value(&m.confirmed)` binds a pointer into the *copy* of the value-typed model that built the
   widget, so even a keypress that lands writes to a field no later `Update` reads. The tests
   drove neither — they set `m.confirmed = true` and asserted the transition. Rule: every
   standalone huh field gets `WithKeyMap(huh.NewDefaultKeyMap())`, its answer is read back with
   `GetValue()`, and a gesture's test presses the keys through `uitest.Keys`/`Drain` and asserts
   the emitted message — never the bool. Regression tests: `TestModeToggleAfterConfirm` in
   `internal/app/plan/model_test.go` (fails with `WithKeyMap` removed — verified by mutant),
   `TestDirectGestureCompletesThroughRealInput` in `internal/app/tags/model_test.go`,
   `TestModeToggleCompletesThroughRealInput` in `internal/app/deploy/model_test.go`.
7. **A hand-rolled test drain that unpacks one level of `tea.BatchMsg` silently drops the
   commands inside a nested batch.** What happened: the tag picker's `Init` returned a `Batch` of
   a spinner tick and a `Batch` of fetches; the per-package `drain` helper ran the outer batch's
   commands, saw a `BatchMsg` come back, and stopped — the fetch results never arrived and the
   test asserted against a screen that had loaded nothing — one debugging round in the M10
   train's tag-picker PR (#85). Root cause: `tea.Batch` of batches is a legal, common shape (a screen that embeds
   components each with their own `Init`), and a drain that treats `BatchMsg` as a leaf is
   correct for exactly the fixtures it was written against. Rule: tests drive commands through
   `uitest.Drain`, which recurses into every `BatchMsg` (and drops spinner ticks) — no package
   keeps its own `drain`/`runInit`. A new `Init` that returns a batch of batches needs no new
   test helper; if a test is asserting against an unloaded screen, check the drain before the
   screen. Regression coverage: every `internal/app/<screen>` test that renders a loaded golden
   goes through `Drain`; the plan package's older `runInit` is the one exception left and is
   covered because its batch is flat.
8. **A `git push` into a temp bare origin leaves a detached `git maintenance` child running
   after the test returns, and `t.TempDir` cleanup then fails on a lock it never listed.** What
   happened: `TestApprovedIgnoresBotComment` failed once on CI (#123) with `TempDir RemoveAll
   cleanup: unlinkat …/origin.git/objects: directory not empty`; the issue was filed as a
   clock/ordering race in the approval anchor, which the timestamps could never produce. Root
   cause: `receive-pack` honours `receive.autogc` (default true) and spawns `git maintenance run
   --auto` *detached*, which writes `objects/maintenance.lock` some milliseconds after the push
   — and the test — has returned; reproduced 2/150 on git 2.55 with a probe, 0/150 with the
   fix. Rule: every fixture that pushes into a bare repo under `t.TempDir` appends
   `noBackgroundGitConfig` (`internal/engine/fixture_test.go`: `receive.autogc=false`,
   `gc.auto=0`, `maintenance.auto=false`, `gc.autoDetach=false`, `maintenance.autoDetach=false`)
   to its isolated gitconfig, so nothing git runs can outlive the command that started it — and
   a flaky test whose failure line was lost is diagnosed from the *first* attempt's log
   (`gh run view <id> --attempt 1`), because a rerun overwrites the job list. Regression
   coverage: the four fixtures named in PR #140; the test's failure message now prints every
   timestamp it compares.
9. **A fixture that happens to exhibit the bug under test makes the golden archive the
   defect.** What happened: the tag picker's shared fixture repo declared one image repo at two
   references (a split), and the header golden read "declares v1" — exactly the single-build
   claim #119 was about — so the golden passed for years as the picture of correct output. Root
   cause: a golden asserts "same as last time", never "right"; a fixture built without a stated
   control property carries whatever shape it was first given. Rule: a golden's fixture states
   the property it is a control for (unsplit, pinned, one repo) in its constructor's doc comment,
   and the case that exercises the defect gets its own fixture rather than the shared one. Regression
   coverage: `internal/app/tags/history_test.go` keeps an unsplit control alongside the split
   case (PR #143).
10. **A notice appended after a full-height frame is a notice nobody reads.** What happened:
   `app.Model.View` added the root's transient notice below the top screen's content, but every
   screen renders through `ui.Frame.Render`, which emits exactly `height` lines — so the notice
   was row `height+1` and the alternate screen buffer never showed it. Pressing enter on the
   deploy confirm screen and having the promotion refused (an in-flight conflict, a missing
   `repos[].github`, a claim conflict) was indistinguishable from a dead key for the whole life
   of the feature. Root cause: two independently-correct conventions — "the frame owns every
   row of the terminal" and "the root appends its notice" — that had never been read together.
   Rule: anything drawn outside a screen's own frame takes its rows OUT of that screen
   (`ui.NoticeLines` measures, `View` sizes the top screen to `height-len(notice)`); and a test
   that asserts a message is shown asserts the SHAPE — exact line count, and which row the
   message is on — never `strings.Contains` over the whole view, which is true whether or not
   the line is on the terminal. Regression tests: `TestNoticeIsOnScreen` and
   `TestNoticeTooLongForTheTerminalIsCapped` in `internal/app/app_test.go` (#164).
11. **"Not the content we planned" is two opposite situations, and telling them apart needs the
   references, not the hash.** What happened: `DirectPushedStep.Observe` compared planned blob
   hashes at the base tip, and `ArgoSyncedStep.Observe` compared Argo's reported revision to the
   merge SHA by string equality. Both are correct only until the next thing lands: a later deploy
   into the same env rewrites the same image scalars (blob differs — read as a revert), and any
   later commit at all moves Argo's revision to a descendant (string differs — read as not
   synced). Neither could ever become satisfied again, so promotions never went terminal, three
   sat in the TUI's in-flight pane for days, and one direct deploy blocked every further
   promotion into `spritz-staging` for four days via `findInFlight`. Root cause: a two-valued
   check (match / no match) on a three-valued question. Rule: §4.1's three-way `observeLanded`,
   called by both steps; a step that asks "is my change still in effect" never answers it from
   ancestry alone or from a blob hash alone. Regression tests:
   `TestDirectModeTreatsSupersededContentAsSatisfied` and
   `TestDirectModeSupersedeDoesNotCoverAReplacedImageRepo` in `internal/engine/direct_test.go`,
   the five `TestArgoSynced{Accepts,Rejects,Carried}…` cases in
   `internal/engine/steps_converge_test.go`, and
   `TestFindInFlightDoesNotBlockAfterASupersededDirectDeploy` in `internal/service/inflight_test.go`
   (#165, #166).
12. **A background effect owned by a screen dies with the screen.** What happened: before the
   session controller existed (FB-H2), the flight screen owned its own driver, ctx
   and tick chain — so leaving it (Esc) had to cancel that ctx or leak the goroutine, and "leaving"
   and "stopping the promotion" were the same code path by construction. That coupling was never a
   deliberate choice about what Esc should MEAN; it was a consequence of where the state happened
   to live. The operator's own reading of that behaviour — the drive audibly stops the instant you
   look away from it — is the wrong mental model for a promotion that waits on a human for hours:
   backing out to check something else should not be indistinguishable from cancelling. Root cause:
   ownership by the wrong layer. A drive is a fact about the WORLD (§4.1) — a branch pushed, a PR
   open, a claim held — and only incidentally something a screen happens to be watching right now;
   giving the screen the only reference to it means popping the screen is the only way anything
   else ever finds out the drive existed. Rule: a background effect that must outlive navigation is
   owned by something above every screen that can navigate — here,
   `internal/app/session.Controller` (a value on the ROOT model) — and a
   screen only ever mirrors a `Snapshot` of it; popping a screen changes what is drawn, never
   what is running. `x` (the
   screen's own "stop watching" key) is retired entirely once `esc` already means exactly that and
   nothing more. Regression tests: `TestEscFromFlightLeavesDriveRunning`,
   `TestEnterReattachesWithoutSecondResume`, `TestEscDuringBuildKeepsBuilding`,
   `TestBackingOutNoLongerCancelsOutstandingBuild`, `TestXDoesNothingOnFlight`, and
   `TestAbandonDuringBusyStepCannotBeOutlived` (the same ownership rule is what lets Abandon's own
   wait for a busy Step, and R's refusal while it waits, be answered correctly by the controller
   alone, with no screen involved at all) — all in `internal/app` and `internal/app/flight`.
13. **A legacy terminal cannot tell shift from caps lock, and `key.Matches` cannot tell either
   even when a terminal can.** What happened: the keymap audit set out to display every write
   binding as `shift+r` rather than a bare `R`, on the theory that hoist could simply match
   `key.WithKeys("shift+r")`. It cannot: `bubbletea/v2` requests no keyboard enhancement by
   default, so a printable letter arrives as one byte and ultraviolet's decoder sets `ModShift`
   on it whenever the byte is uppercase — the terminal never says *why* it is uppercase, so
   `shift+r` and caps-lock-then-`r` produce the identical `Key{Code:'r', Text:"R", Mod:ModShift}`
   on every terminal in that state, kitty-capable or not, because the enhancement was never
   asked for. Separately, even once `View.KeyboardEnhancements.ReportAllKeysAsEscapeCodes` is
   requested and a protocol-capable terminal grants it (reporting a real, separate
   `ModCapsLock` bit), `KeyPressMsg.String()` still prefers `Key.Text` ("R") over the
   modifier-qualified keystroke, so `key.Matches(msg, key.WithKeys("shift+r"))` never fires for
   a printable letter regardless — only reading `msg.Key().Mod` directly does. Root cause: two
   different libraries' abstractions (bubbles' string-keyed `key.Matches`, ultraviolet's
   modifier-carrying `Key`) solve for different terminals, and neither one alone can express
   "shift, and reject caps lock when the terminal can tell them apart, and accept a legacy
   capital when it can't." Rule: a write binding is never matched by `key.Matches` — only
   `internal/ui/keys.Binding.Matches`, which reads `msg.Key().Mod` directly and implements the
   four-rule test in that method's own doc comment (reject ctrl/alt/meta; reject
   `ModCapsLock` without `ModShift`; accept `ModShift`, an upper-case `Text`, or an upper-case
   `Code` otherwise) — and it is always DISPLAYED as `shift+<letter>` (`Binding.Show`), never
   the bare capital, because a capital in a footer reads as "press this letter" and invites the
   exact caps-lock press a legacy terminal cannot tell from shift. Regression tests:
   `TestWriteMatches` in `internal/ui/keys/keys_test.go` covers all seven cases (legacy shift,
   legacy bare capital, kitty shift, kitty caps lock alone — rejected, kitty shift+caps lock,
   lower case — rejected, ctrl+shift — rejected); `TestNoBareCapital` asserts no `Show`, `Desc`
   or rendered footer in the registry shows a bare capital letter. Addendum, found in a later review:
   requesting `ReportAllKeysAsEscapeCodes` alone (flag 8) without also requesting
   `ReportAlternateKeys` (flag 4) and `ReportAssociatedText` sends a Kitty-protocol terminal no
   shifted-key or text component for punctuation — a decoder then upper-cases the base rune, a
   no-op for `/`, `;` or `2`, so shift+/ arrives as `/` (not `?`), shift+; as `;` (not `:`), and
   shift+2 as `2` (not `@`): `?` never opens help and a digest override can't take `sha256:`.
   Letters are unaffected (shift+c already arrives as `"C"`), which is why `TestWriteMatches`
   passed while this sat unfixed. Rule: hoist's `View.KeyboardEnhancements` requests all three —
   `ReportAllKeysAsEscapeCodes | ReportAlternateKeys | ReportAssociatedText` — every render
   (`app.go`'s `View`); a terminal that doesn't support the request, or doesn't grant it, simply
   never sends a `KeyboardEnhancementsMsg` back, so a legacy terminal is unaffected either way.
   Regression tests (the test named here previously,
   `TestKittyShiftedPunctuationNeedsAlternateKeys`, decodes the raw pre-fix byte sequence directly
   against ultraviolet's decoder with no flag requested at all, so it documents the bug's shape
   but cannot fail from a regression in what `View` requests; it is not the gate): the actual gate
   is `TestViewRequestsAllKeysAsEscapeCodes` in `internal/app/app_test.go`, which renders the real
   `View` and asserts all three `KeyboardEnhancements` fields are set, plus
   `TestKittyShiftedPunctuationDecodesCorrectlyWithAlternateKeys` in
   `internal/app/kitty_decode_test.go`, which decodes the extended CSI-u form a terminal sends
   once `ReportAlternateKeys` is actually granted and asserts the shifted punctuation comes out
   right.
14. **A log that records every observation is a log nobody can read, and two feeds of one event
   read as two events.** What happened: on a real promotion two minutes old the flight screen's
   history showed ~60 lines. `engine.DriveStatus` appended a History entry for every step on every
   walk ("already satisfied: …" for steps settled long ago, the same "waiting: …" each poll), so
   History — which is persisted — grew by one entry per step per poll for as long as a human took
   to approve; `service.Driver` additionally echoed each new entry as a `<step>: <detail>` progress
   line, which the controller stored as `Snapshot.Log`, and `flight.logView` printed History and
   then that log, so every event appeared twice, in two formats, in two concatenated
   chronological runs (times visibly jumping back from "just now" to "2m ago"). Root cause: a log
   of *observations* where the reader wanted a log of *changes*, and one fact published through two
   channels with each consumer assuming the other did not exist. Rule: `appendHistory` records
   changes by three rules keyed on the kind of entry — a STOPPING entry (`waiting: …`,
   `blocked: …`, `act failed: …`) is skipped only when it equals History's last entry that is
   not `acted` (comparing against the step's own newest instead lost a real return: approval
   waiting, a check re-runs, approval waiting again; comparing against the last entry overall,
   the first version of this rule, re-recorded the unchanged Argo sync wait on every poll,
   because ArgoRefreshedStep re-acts each poll and its `acted` always sat between two identical
   waits, #243); an `already satisfied: …` entry is skipped when it equals
   that step's own newest; `acted` is never skipped, since a second write to the world must leave
   a record. So History is the change log (the first occurrence keeps its time; readers `landedAt`,
   `waitingReporter`, `historyDetail` and `LastActivity` were checked and none needs per-poll
   entries; since History can now end in an `acted` that follows the wait it explains,
   `historyDetail` reads the newest entry that is not `acted`), and a state file written before this rule is compacted by the same rules in memory
   when loaded (`engine.CompactHistory`, applied in `LoadState`; it reaches disk with the next
   ordinary save). `Hooks.Progress` carries preflight and signing-wait lines only; a step's
   outcome reaches a screen as a typed event — `Hooks.OnHistory(entry, state)`, called by the
   Driver for each newly appended entry once the save carrying it has landed — which
   `session.Controller` folds into the entry's snapshot (state History and the step row, never
   `Snapshot.Log`) and the walk's own tick then replaces, so each event is on screen once and
   still appears as it is saved, not when a whole `Step` returns. `flight.logView` merges the two
   disjoint sources into ONE list ordered by time, stably, with plain step labels, follows its
   newest line unless the operator has scrolled up, and the header's and the pane's "started"
   share one origin (`flight.StartedAtWithLog`: the earliest line in either). Regression tests:
   `TestHistoryRecordsChangesNotReobservations`, `TestHistoryStopRecordedWhenItIsNotTheLastEntry`,
   `TestHistoryBlockedAgainRecorded`, `TestHistoryRepeatedActedIsKept` and
   `TestCompactHistoryCollapsesLegacyNoise` in `internal/engine`;
   `TestDriverReportsEachHistoryEntryAsItIsSaved` and `TestResumeDoesNotMirrorHistoryIntoProgress`
   in `internal/service`; `TestStartReportsHistoryLiveAndTheTickReplacesIt` in
   `internal/app/session`; `TestStartedHasOneOriginInHeaderAndPane` in `internal/app`;
   `TestLogViewIsOneChronologicalListEachEventOnce`, `TestLogViewKeepsHistoryOrderForEqualTimes`,
   `TestLogFollowsItsNewestLine` and the `flight-multipoll` goldens in
   `internal/app/flight/history_test.go` (its fixture models what the engine really writes:
   `acted` ×4, then one `already satisfied` per step and the wait once more, then nothing).

15. **A scan that opens a connection per item costs as much as the history is long.** What
   happened: `hoist promote` printed nothing for two minutes before its first line. 105 of the
   first 108 seconds were `claimTarget`'s two in-flight scans: eight finished promotions into
   the target env, each re-observed by `MergedStep.Observe` with its own `git fetch` of the base
   branch and its own `git ls-remote` for a branch deleted weeks ago — two connections to the
   remote at about three seconds each, per state, per scan. Nothing was wrong with any single
   observation, and the fixtures never showed it: a test has one prior promotion and a local
   bare origin where a round trip is free. Root cause: "re-observe every state" was implemented
   as "every state asks the remote for itself", so the cost was linear in every promotion the
   env had ever had — and states #168 leaves non-terminal are never archived, so it only grew.
   Rule: a scan shares its git reads of the remote across the states it walks (`scanGit`: one
   listing of branches, one fetch per base) and then asks for the listing once more; its
   verdicts stand only if nothing moved, and otherwise the scan is made again live. The
   snapshot lives for exactly one scan (principle 2 — the next scan asks again) and cannot
   write. Three versions of this fix were needed, and each review found what the last one
   assumed: sharing the snapshot for every verdict let a promotion merged after the scan's one
   fetch read as reverted; trusting it only for "finished" let a base reset mid-scan leave a
   reverted promotion finished, and left `List` paying twice for every promotion #168 keeps
   non-terminal — the very states that accumulate. A cache in front of code written for live
   calls needs a check that the cached world was the real one for as long as it was used; an
   argument that staleness is harmless for this verdict or that one is the thing reviewers kept
   disproving. A new step whose Observe talks to the remote gets its call counted in a
   multi-state scan test, not just asserted correct for one state. And a command that goes
   quiet is measured before it is explained: the first guess here was digest resolution, which
   took 0.1s. Regression tests, in `internal/service/scangit_test.go`:
   `TestFindInFlightAsksOriginOncePerScan`, `TestListAndResumeByEnvAskOriginOncePerScan`,
   `TestListSharesOriginAcrossPromotionsThatNeverGoTerminal` and
   `TestScanOverDirectAndPRPromotionsAsksOriginOnce` for the cost;
   `TestScanDoesNotCallAPromotionFinishedOnAStaleSnapshot`,
   `TestScanDoesNotCallAMergeRevertedOnAStaleBaseTip`,
   `TestScanDoesNotFailOnAListingAheadOfItsFetch`,
   `TestResumeByEnvAndListRedoLiveWhenTheSnapshotCannotBeTrusted` and
   `TestFindInFlightSecondScanSeesWhatChangedOnOrigin` for what a snapshot must never decide;
   `TestListAgainstAnUnreachableOriginFailsEachStateOnce` for the failure path, which a cache
   that retries per state makes dearer than no cache at all.

16. **`flag.Parse` stops at the first positional, and what it leaves is not an error.** What
   happened: `hoist deploy --env <env> --image <ref> oops --dry-run` performed the deploy —
   branch, commit, PR, merge — and exited 0; `hoist restart --env <env> oops --dry-run`
   restarted the env. Found by a reviewer checking why `resume <id> --quiet` was ignored. Root
   cause: the standard library parses flags up to the first non-flag argument and hands the
   rest back through `fs.Args()`, flags and all, without complaint. Every hoist command that
   takes no positional called `fs.Parse(args)` and never looked there, so one stray word
   silently unset every flag typed after it — including the one flag whose whole job is to make
   the command safe. No test caught it because every test types its flags correctly. The
   review of the fix found the same hole by a second door: `--confirm-direct --dry-run` hands
   `--dry-run` to the other flag as its value — what an unquoted empty shell variable produces —
   and a deploy with `--confirm-direct` but no `--direct` never looks at that value. Rule: a
   command that takes no positional parses through `parseFlagsOnly`, which refuses a leftover
   argument, and a flag taken as another flag's value, by name before the command does
   anything; one that takes an id parses both sides of it. No subcommand calls `flag.Parse`
   directly — `TestOnlyTheParsersCallFlagParse` holds an allowlist of the three functions that
   may: the root, `parseFlagsOnly`, and `parseWithID` for `resume` and `abandon`. The root
   flag set is checked for the one swallow it can see (#245): a value-taking flag whose value
   is a subcommand's name with no subcommand after it, so `hoist --kube-context promotions`
   no longer opens the matrix against a context called "promotions"; `subcommandNames` is held
   to `run`'s dispatch by `TestSubcommandNamesAreRunsSwitch`, and `TestRootValueFlagListIsComplete`
   fails when a value-taking root flag is added that the test's list (and so its refusal cases)
   does not cover. A `--` ends the flags
   for `parseWithID` too (#254). And a flag that guards a write
   gets a test in which something goes wrong on the command line before it. (Numbered 16:
   entries 14 and 15 are taken by changes in flight when this was written.) Regression tests:
   `cmd/hoist/stray_test.go`, one per command — the deploy and restart cases assert that
   nothing was written.

17. **A step that observes its own scratch space makes "done" depend on never tidying up.** What
   happened: a direct promotion is observed through `BranchedStep` and `CommittedStep`, which
   read the promotion's worktree, and nothing short-circuited them once the push had landed.
   Deleting a landed direct promotion's worktree (by hand, which was always possible, or by the
   cleanup this entry was written for) made it read as stopped at Branched: `FindInFlight` then
   refused every later promotion into that env — #166's wedge by another route. The PR path had
   the same hole in a narrower place: `DriveStatus` probes `MergedStep` first, but only when the
   recorded `Phase` is already *past* the merge, so a promotion saved at exactly `merged` walked
   from the top on resume, rebuilt its worktree from the base tip and blocked in `CommittedStep`
   on whatever unrelated commit was there (found by an independent review of the cleanup stack,
   before it was pushed — the author had traced the same path and called it "messy but
   converging"). Root cause: the proof that a promotion finished lived partly in a cache
   directory, which is the one place §4.1 says truth is never kept, and an up-front probe gated
   on a hint is an optimisation, not a guarantee. Rule: once the landing step is satisfied from
   the remote, no step asks the local worktree or the promotion's own branch anything —
   `landedGuard` enforces it per step, in every list — and removing a worktree is only ever done
   on top of it. A probe that reads a landing step out of order does so on a copy of the state
   and only when `engine.LandingObservable` says there is something to judge. Regression tests:
   `TestDirectModeLandedPromotionDoesNotNeedItsWorktree`, its control
   `TestDirectModeUnlandedPromotionStillNeedsItsWorktree`, `TestLandedGuard` and
   `TestDirectModeLandingIsNotInferredFromAStateWithNothingToJudgeBy` in `internal/engine`;
   `TestFindInFlightDoesNotBlockAfterALandedDirectDeployLosesItsWorktree` and
   `TestResumingAMergedPromotionSavedAtTheMergeDoesNotNeedItsWorktree` in
   `internal/service/inflight_test.go`. Addendum, from review of the same stack: once the
   worktree is removed at landing, every later poll of the rollout wait depends on the landing
   answer, so "the lookup failed" had to stop meaning "not landed" — the first version let one
   forge 502 have `BranchedStep` rebuild the worktree, `PushedStep` re-push the merged branch
   and `CommittedStep` block on an unrelated commit, ending `hoist promote` with a false reason.
   A short-circuit that something now *depends on* needs an answer for "could not ask". The
   first fix gave that answer only when the state file recorded a landed sha, which left the
   hole open for every promotion that landed without its file saying so — the state file used to
   decide which answer to trust, the thing §4.1 exists to rule out; the gate was removed.
   `TestLandedGuardDoesNotActOnAFailedLookupForAPromotionOnRecordAsLanded`,
   `TestALandedCleanedPromotionDoesNotRedoItselfWhenOneLookupFails`,
   `TestAPromotionThatLandedWithoutItsStateFileSayingSoDoesNotRedoItself`.

18. **"Every file the plan touches" and "every file the commit changes" are two sets.** What
   happened: `hoist promote` into a production env refused with `missing=[…]` naming two files
   the dry run had itself listed as "Already current"; nothing was pushed, and the identical
   four-ref change was made by hand. Root cause: a plan's `Edits` include per-occurrence no-ops
   (`gitops.Edit.NoOp`, the target already carries the reference), so `ExpectedBlobs` holds an
   entry for a file whose every occurrence is a no-op — its expected blob is its blob at the
   base — and `CommittedStep.verifyExactChangedPaths` compared the commit's changed paths
   against every key of that map. Git never commits a change to a file whose bytes did not
   change, so any plan mixing a moved ref with an already-current file failed its own check.
   Every fixture had exactly one edit, never a no-op beside a real one. Rule: a check on what a
   commit changes derives its expected set from the edits that change something
   (`changedFiles`: `Raw != New.String()`, which is what `ApplyBytes` writes — not `NoOp`,
   which compares parsed references, so a `docker-pullable://` target is a `NoOp` that Apply
   still rewrites; found in review); a check on content at a revision
   (`ExpectedBlobs`) still covers every planned file. A fixture for a set comparison carries
   members of each kind the set is filtered on. Regression tests, in
   `internal/engine/steps_git_test.go`: `TestCommittedStepAcceptsAlreadyCurrentFileInPlan`
   (fails without the fix with the production message),
   `TestCommittedStepObserveBlocksOnMissingChangedFile` (a changed file absent from HEAD's
   commit still refuses, and the already-current file is not what it names), and
   `TestCommittedStepAcceptsAPrefixRewriteThatIsNoOpByReference` (fails with `NoOp` as the
   predicate).

19. **A verdict about a set cannot gate work done per member of it.** What happened: a
   promotion superseded by a later deploy never went terminal — `RolledOutStep` compared the live
   containers against its own `Edit.New`, which the cluster would never run again — and four
   production state files sat at `argo-synced` indefinitely, each re-observed live by every
   listing. The first fix (#167) asked `observeLanded` and reported the whole step satisfied on a
   superseded answer, and drew two P1s in one review. One: `observeLanded` gives one verdict for
   the whole set, superseded when *any* occurrence is, so a two-Deployment block with one
   occurrence superseded and the other mid-rollout would have read rolled out. Two: it judged
   `LandedSHA()`, which on the PR path is the merge commit — the one revision where the edits are
   necessarily intact — and its own test hid that by assigning `MergeSHA` the later tip by hand.
   Root cause: an aggregate answer is the right input for a question about the set ("did this
   promotion land?") and the wrong one for a gate whose work is per member ("has each of these
   rolled out?"); and a test that writes the field the bug lives in tests a state production
   never reaches. Rule: a gate over several members asks for a verdict per member
   (`observeOccurrences`) and exempts only the members the verdict covers; a revision judged for
   "what does the base say now" comes from the call that read the base (`FetchBranch`'s return),
   never a recorded sha; and a regression test reaches its state through the steps that write it
   in production, asserting the recorded field is untouched. Regression tests, in
   `internal/engine/superseded_test.go`:
   `TestRolledOutKeepsWaitingOnAnIntactOccurrenceBesideASupersededOne` (fails with the exemption
   widened to every mismatch once any occurrence is superseded),
   `TestScenarioPRPathSupersededPromotionGoesTerminal` (fails judging `LandedSHA()`; asserts
   `MergeSHA` is as the merge step wrote it), `TestScenarioDirectPathSupersededPromotionGoesTerminal`,
   `TestRolledOutSupersededDeploymentDoesNotBlockOnTheLaterRollout`, and the controls
   `TestRolledOutDoesNotExemptARevertedPromotion`,
   `TestRolledOutDoesNotExemptWhenTheLandingIsNotInTheBase` (fails without the ancestry check) and
   `TestRolledOutFetchFailureIsReportedNotJudged` (fails if the fetch error is swallowed); and for
   the same rule per Application, `TestArgoSyncedHealthGatesAnApplicationWithAnIntactOccurrence`,
   `TestArgoSyncedDoesNotBlockASupersededApplicationOnTheLaterDeploysHealth` and
   `TestArgoSyncedSupersedeMustStillHoldAtTheBaseTip` (Argo's synced revision lagging a base that
   undid the supersede, with an unrelated commit and a third deploy as the controls).

20. **A second application of a precedence rule undoes the first, and "empty" is not "not given".**
   What happened: `selectRepo` decides flag > `repos[].kube.context` > the kubeconfig's current
   context, once. `runDeploy` copied its `--kube-context` into the selection so that happened, then
   assigned the flag's value over `Settings.KubeContext` again by hand. The flag's default is the
   root's flag, usually `""`, so the repo's configured context was lost and a deploy's Argo refresh
   and rollout watch went to whatever the kubeconfig's current context was; every other command was
   right and the flag help promised the right thing. The same stack's first draft of #173 (fill in
   the missing end from `envs.pairs`) tested "missing" with `*to == ""`, so `--to "$UNSET"` was
   quietly planned into the paired env instead of refused. (Operator review then settled the
   design: `--to` is the required end, `--from` defaults to the target's one ancestor, and a lone
   `--from` is refused, so no target is ever derived.) Both were found by
   an independent read, not a test. Root cause: a layer re-asserted at the call site "to be safe"
   after the one place that owns the rule had already applied it; and a value standing in for the
   question whether the flag was given. Rule: a precedence is applied in one function
   (`selectRepo` for the repo, apps root, promotable prefixes, base and kube context;
   `service.NewResolveOptions` for the digest-resolution flags, which takes the kube context
   `selectRepo` already decided and does not re-derive it: it did until #295, so `hoist
   --kube-context "" plan` read pods from the repo's context while Argo used the current one), and a command never assigns a
   `Settings` field it received from there. Whether a flag was given is `sel.given[name]`
   (set by `fs.Visit`), never `value == ""` (see also entry 16); a `Settings` that carries the
   flag onward carries that answer too (`KubeOverrideSet` beside `KubeOverride`, read by
   `Settings.KubeContextFor` for `hoist promotions`, `resume` and the TUI's in-flight pane
   (`abandon` opens no cluster) — until the T10 followup they still read `""` as "not given", so a promotion
   started on the current context resumed against the repo's). Regression tests, in
   `cmd/hoist`: `TestDeployUsesTheReposKubeContext` (fails with the override line restored: `a
   deploy asked for "argo:"`), `TestDeployKubeContextFlagStillWins`, and
   `TestAnEmptyEnvFlagIsRefusedNotFilledInFromEnvsPairs` (fails with the value check restored), and
   `TestPlanWithAnEmptyKubeContextReadsPodsFromTheCurrentContext` (#295; fails with the re-derivation restored),
   and `TestPromotionsSettingsCarryAGivenEmptyKubeContext` with
   `internal/service`'s `TestKubeContextForHonoursAGivenEmptyOverride` (fail with the
   `!= ""` test restored).

21. **A "clean" removal that falls through to a force helper is not clean on the branch nobody
   looks at.** What happened: `RemoveCleanWorktree` promises git's own non-force removal, so a file
   written into a worktree after the caller's check survives. Its branch for a path that `Lstat`
   found absent called `RemoveWorktree` to drop a stale registration, and that helper treats a path
   git never registered as removable and ends in `os.RemoveAll`. A directory created at the path
   between the `Lstat` and the call (another hoist starting the same promotion id) was deleted
   despite the contract (#256 item 2, found in review of the cleanup followup). Root cause: the
   non-force guarantee was written for the common branch, and the rare one reused a helper
   whose contract was the opposite; the first fix's test called the new helper directly, so
   putting the old call back left the suite green (Codex found that too). Rule: a method that
   promises not to delete what it did not check never reaches, on any branch, a helper that
   deletes unconditionally; and a regression test for a race drives the public entry point through
   a seam that makes the race happen (`Exec.Bin` pointing at a wrapper that creates the
   directory when the removal call arrives), never only the helper the fix introduced. Regression
   tests, in `pkg/git/git_test.go`: `TestRemoveCleanWorktreeLeavesADirectoryThatAppearsAfterTheCheck`
   (fails with the absent branch reverted to `RemoveWorktree` — verified by mutant) and
   `TestDeregisterStaleWorktreeDeletesNothing` for the helper itself. Addendum, from the second
   review round: the first version recognised "git never registered this path" by matching git's
   English error text, which a translated git does not print, so cleanup would have failed on every
   pass. Whether there is a registration to drop is read from `git worktree list`, never from error
   wording (`TestRemoveCleanWorktreeDoesNotDependOnGitsErrorWording`). (Numbered 21: entry 20 is
   taken by the service-layer stack, which lands after this one.)

## 10. Maintaining This Document

Meta-rules for editing this file — they exist because each was violated somewhere first:

1. **A rule everyone knows is wrong is worse than no rule** — it teaches agents that the rules are
   decorative, which devalues the ones that are load-bearing. When reality has moved, revise the
   rule openly: state what the old rule said, why it was the wrong shape, and what replaces it.
2. **Ground rules in incidents.** When adding a rule, say what happened. When correcting a wrong
   rule, record the correction in-place so the old rule doesn't get quietly reintroduced.
3. **Scope absolutes.** Name the exceptions at authoring time, or agents will either violate the
   rule or over-apply it.
4. **Name the audience** when a rule doesn't bind every reader — author-side agents, reviewer
   bots, and humans all read this same file.
5. **Prefer structural guarantees to written claims.** If a rule can be made mechanically true (a
   build-context exclusion, a CI gate, an import stub instead of a second copy), do that and
   document the mechanism, rather than adding another sentence.
6. **Expect to compress.** First-draft steering prose runs vague and grandiose; cut it to concrete
   nouns and commands the same day. When compressing an established doc, treat it like a refactor:
   diff the imperatives before/after and confirm nothing operative was dropped.
7. **Porting rules between sibling repos is judgment, not copying.** Verify each candidate rule
   against this repo's own files, CI, and conventions; adopt, adapt, or reject explicitly — and
   note rejections in the Adaptation Record below. Watch especially for rules that silently assume
   another repo's merge strategy, bot roster, or deploy shape.

## 11. Adaptation Record

What was pruned or changed from the keel template when this repo was initialized, and why — kept
in the doc (not just a commit message) so future readers don't need git archaeology to know what
was deliberately excluded.

Initialized 2026-09-02 from `abradner/keel` at `0e3a4e80d3defd478a226a2332d547f462eacc1b`, by an
agent session working from a plan the operator had already approved, with the interview answered
up front.

**Kept:** repo map (real trust boundaries: approval comment → production merge, registry credential
chain, kubeconfig, public output surfaces); every shipped skill — `single-pr` (the default flow),
`batch-review` + `stack-integration-check` (milestones may ship as a stack), `competition-build`
(the approval-author check and the credential chain are genuine trust-boundary work; it was not in
the plan because it post-dates the local keel checkout, kept under "when in doubt, keep"),
`independent-commit-review`, `park-context`/`resume-context` (kept at init; removed in December
2026 in favour of the user-level skills, see §8 "Context & compaction"), `dependabot-sweep` (Renovate is
configured for gomod + github-actions), `quality-audit`/`quality-audit-refresh` (added after
init, when the first audit of a landed milestone wanted a repeatable shape); `docs/pr-review-machinery.md`; caveman tone module, fanned
out and appended below; Apache-2.0 license.

**Pruned:** `docs/rails-prometheus-metrics.md` — not a Rails service. `[MERGE-COMMIT]` variants in
`batch-review` — squash everywhere. The Template lineage block — public repo; lineage lives in the
fleet registry.

**Adapted:** the reviewer roster in `docs/pr-review-machinery.md` and `batch-review` records the
operator's description of the bots' real triggers (Copilot on ready/re-request, Codex only when
@-mentioned) and is marked unconfirmed until the first PR. §6.1 was **seeded, not left empty** —
the design session had already hit four host/registry traps, and leaving them out would omit the
ones most likely to bite first (asn-infra made the same call at its init). Principle 1 kept
verbatim; principles 2–7 are hoist's own.

**Added beyond the template:** an *Output Style* section (below) adapted from
`ayghri/i-have-adhd` at `58494af57962b2d7a996b4d419474380a299af5e` (MIT), vendored verbatim at
`.claude/skills/i-have-adhd/SKILL.md` and installed as a user-level Claude Code plugin on the
operator's machine. Adaptations: progress restated as milestone + step; the two-minute next action
defaults to a test or dry-run invocation; time estimates aimed at the executing agent; the
five-item cap yields to §9 and tables; an explicit precedence rule against caveman mode. Also
added: `scripts/public-safety.sh` + CI job (§4.4), `renovate.json5`, `.github/workflows/ci.yml`.

**Declined:** building on `github.com/abradner/workflow` (Temporal). Its embedded engine is
in-memory and loses state on exit, which fails the resume requirement outright; external mode makes
a Temporal server and worker a prerequisite for a single-user TUI and pulls the Temporal server
module tree into a public binary. Every hoist wait is on an externally observable fact, so
re-observation gives resume for free. `pkg/` stays activity-shaped (§4.3) so the decision is
reversible. GitLab support: interface only, no adaptor, until a GitLab repo needs it.

## Caveman Mode

Respond terse like smart caveman. All technical substance stay. Only fluff die.

Rules:
- Drop: articles (a/an/the), filler (just/really/basically), pleasantries, hedging
- Fragments OK. Short synonyms. Technical terms exact. Code unchanged.
- Pattern: [thing] [action] [reason]. [next step].
- Not: "Sure! I'd be happy to help you with that."
- Yes: "Bug in auth middleware. Fix:"

Switch level: /caveman lite|full|ultra|wenyan
Stop: "stop caveman" or "normal mode"

Auto-Clarity: drop caveman for security warnings, irreversible actions, user confused. Resume after.

Boundaries: code/commits/PRs written normal.


## Output style

The reader has ADHD. Shape every response so it can be acted on (rules adapted from
https://github.com/ayghri/i-have-adhd, MIT; the canonical skill is vendored at
`.claude/skills/i-have-adhd/SKILL.md`):

1. Lead with the answer or next action: command, path, or snippet first.
2. Number multi-step work; one bounded action per step.
3. End with one next action doable in under two minutes — here that is usually a
   `go test ./pkg/...` or `hoist … --dry-run` invocation.
4. Finish the current issue before raising a new one.
5. Restate progress each turn as milestone and step ("M3, step 2 of 6 done").
6. Give time estimates in concrete units, aimed at whoever executes — usually the agent.
7. After a change, show what now works.
8. Errors: state location, cause, and fix. No drama.
9. Cap lists at 5 items — except AGENTS.md §9 gotchas and tables, where completeness is the point.
10. No preamble, no recaps, no closers.

Exceptions: explain fully when asked to explain. Confirm before destructive or outward-facing
actions (AGENTS.md §8). After three failed fixes, stop and name the doubtful assumption. If the
request is ambiguous, ask one short question.

Precedence with caveman mode: caveman compresses *words*, this shapes *structure*. Where they
collide — caveman's "no tool-call narration" against rule 5 — the one-line progress restatement
wins; everything else stays caveman.
