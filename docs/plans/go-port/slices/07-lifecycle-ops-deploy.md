# 07 Feature and bug lifecycle, project operations, deployments

Paths are relative to the repository root. `L/` means `MarkView/Models/Lifecycle/`, `LV/` means `MarkView/Views/Lifecycle/`, `P/` means `MarkView/Models/ProjectOps/`, `D/` means `MarkView/Models/Deployments/`. A citation `file:line` was read in the source.

## 1. What it does
- The project keeps features in `docs/features/<slug>/` and bug reports in `docs/bugs/BUG-nnn-<slug>.md`. The Issues list shows, filters and sorts them, and follows changes made by git, an editor or an agent.
- A feature workspace guides the person through Explore, Review, Build: an assistant asks rounds of questions, writes requirements, decisions and findings, reviews them, and proposes implementation issues.
- Every status change goes through one set of rules. A person can force a step with a reason. Each change is recorded in a project journal, and changes made outside the app are found and marked as unverified.
- The person edits the project's own workflow (statuses, transitions, processes, templates) as a diagram, a list or JSON source, and can review a workflow that an assistant proposes.
- Cycle time shows waiting, cycle, lead and acceptance time with percentiles, trends, quality marks and exclusions.
- Sync closes or reopens linked GitHub issues, but only on verified completion.
- "Implement with AI" and "Fix with AI" hand work to an agent, with a Definition of Done, saved handoff revisions and required HTML previews for UI features. A bug can first be checked against the main branch.
- Project operations finds build, test, run and deploy commands, stores them in a shared file, runs each in a terminal after confirmation, and notifies when one ends.
- Deployments finds where the project runs, looks at servers over SSH, the local machine and cloud services, checks which revision is live, reads logs, runs approved commands, and explores PostgreSQL databases.

## 2. Size
Measured with `ls | wc -l` and `cat | wc -l`.

| Folder | Files | Lines |
|---|---|---|
| MarkView/Models/Lifecycle | 100 | 18,958 |
| MarkView/Views/Lifecycle | 34 | 8,342 |
| MarkView/Models/ProjectOps | 11 | 1,918 |
| MarkView/Views/ProjectOps | 1 | 308 |
| MarkView/Models/Deployments | 25 | 4,653 |
| MarkView/Views/Deployments | 15 | 2,369 |
| **Total** | **186** | **36,548** |

Used from outside the slice: 52 Swift files in other folders name `lifecycle.`, `FeatureStore`, `DeploymentStore` or `ProjectOperationsStore`; the largest groups are `Models/Workspace` (14 files) and `Models/AgentTools` (13 files).

## 3. Port units
All Go packages are below `go/internal/`. UI folders are below `go/ui/src/`. "Core", "Git", "AI", "Terminal", "Shell" (window and UI kit) and "Agent tools" are other slices. In the test column, a number is the count of `func test` functions; files with 0 hold checks that are called from a test in another file of the same family. All test files are in `MarkViewHostedTests/`.

| Unit ID | Swift source | Swift lines | Go package or UI folder | Depends on | Class | Difficulty | Tests to port |
|---|---|---|---|---|---|---|---|
| LIFE-01 | L/ FeatureVocabulary, Feature, FeatureModels, IssueListing, MarkdownIssueStatusStore, BugReport, BugReportLayout, BugReportWriter, FeatureStore, FeatureStore+Files, FeatureStore+Documents, FeatureStore+Objects | 2,236 | `lifecycle/lifetypes` (leaf), `lifecycle/docs`, `lifecycle/featurestore` | Core (front matter, atomic file, watcher, scheduler, settings), Git | ADAPT | L | FeatureStoreLifecycleHostTests (9 of 12), FeatureStoreSchemaChecks (0), LifecycleFileStoreChecks (0) with LifecycleSyncHostTests (1 of 3), LifecycleTransitionHostTests (2 of 4, front matter), BackdropAndIssueListHostTests (1 of 2), ExecutorAndDiscoveryHostTests (1 of 2) |
| LIFE-02 | L/ ProjectWorkflow, ProjectWorkflowStore, ProjectWorkflowValidation, StandardWorkflow, RuleVariant, ProcessTemplate, WorkflowTemplate, WorkflowTemplateLibrary, WorkflowFlow, WorkflowChanges, WorkflowEvents, WorkflowProposal, DefinitionOfDone | 2,209 | `lifecycle/workflow` | LIFE-01 (lifetypes only), Core | MECHANICAL | M | ProjectWorkflowHostTests (1) and ProjectWorkflow{BoardAdoption,Events,Impact,Policy,Process,Rules,Storage}HostTests (0), WorkflowFlowCatalogueHostTests (1), WorkflowProposalHostTests (1), WorkflowTemplateLibraryHostTests (1), WorkflowTemplateStorageHostTests (1), WorkflowEventHostTests (1), HandoffHostTests (1 of 3) |
| LIFE-03 | L/ WorkflowDescription, WorkflowDiagramConnect, WorkflowDiagramEngine, WorkflowDiagramLabels, WorkflowDiagramLayout, WorkflowDone, WorkflowEditorModel, WorkflowTransitionStory | 1,565 | `lifecycle/workflowview` | LIFE-02 | MECHANICAL | M | WorkflowDescriptionHostTests (1), WorkflowDiagramHostTests (1), WorkflowDiagramNameHostTests (0), WorkflowStoryHostTests (1), WorkflowCompletionRulesHostTests (1) |
| LIFE-04 | L/ IssueLifecycle, IssueLifecyclePolicy, IssueHistory, TransitionJournal, IssueTransitionLog, IssueTransitionService+Records, IssueCompletion, IssueReconciler, SessionLinks | 1,983 | `lifecycle/journal`, `lifecycle/policy` | LIFE-01 (lifetypes, status store), LIFE-02 | ADAPT | L | LifecycleTransitionHostTests (2 of 4), LifecycleTransition{History,Log,Recovery,Rule,Storage,Workflow}Checks (0), LifecycleCompletionChecks, LifecycleCompletionStateChecks, LifecycleCompletionCancellationChecks, LifecycleReconcilerChecks, LifecycleDiscrepancyChecks (0 each), IssueLifecyclePolicyHostTests (1) |
| LIFE-05 | L/ IssueLifecycleCoordinator+{Context,Evidence,Handoff,Reconciliation,Transitions,Workflow}, FeatureStore+Lifecycle, FeatureStore+Workflow, IssueLifecycleContext, IssueLifecycleContext+Handoff, IssueLifecycleDisplay, IssueLifecycleGuidance, FeatureAction | 1,825 | `lifecycle/coordinator` | LIFE-01, 02, 04, 07 | ADAPT | L | LifecycleSyncHostTests (1 of 3), LifecycleContext{,Handoff,History,Session,Step}Checks (0), IssueLifecycleDisplayHostTests (1) |
| LIFE-06 | L/ CycleFolder, CycleKindReportBuilder, CycleModelNames, CycleTime, CycleTimeModel, CycleTimeReport, EvidenceTimings, LifecycleLog | 1,671 | `lifecycle/cycletime` | LIFE-02, 04, Core | MECHANICAL | M | CycleTimeHostTests (1), CycleTimeEvidenceChecks, CycleTimeReportChecks, CycleTimeTrendChecks, CycleTimeFixture (0 each) |
| LIFE-07 | L/ IssueEvidenceCollector, IssueEvidenceCollector+GitHub, IssueLifecycleEvidence, IssueGitHubSync, IssueSync, IssueSyncRun, GitHubClient+Lifecycle, LifecycleCapture, FeatureStore+DeliveryEvidence | 2,092 | `lifecycle/evidence`, `lifecycle/ghsync` | LIFE-01, 04, 06 (evidence log), Git | ADAPT | L | IssueCollectorHostTests (2), IssueDeliveryEvidenceHostTests (1), IssueSyncAndCloudHostTests (1 of 2), LifecycleSyncHostTests (1 of 3), LifecycleGitHub{History,Reopen,Sync}Checks (0) |
| LIFE-08 | L/ FeatureAI and all 12 FeatureAssistant+*.swift | 2,310 | `lifecycle/assistant` | LIFE-01, 05, AI | ADAPT | L | FeatureStoreLifecycleHostTests (1 of 12) |
| LIFE-09 | L/ FeatureIngest, FeatureIntake, FeaturePreview, FeaturePreviewAI, FeaturePreviewScripts, SpecificationHandoff, HandoffPrompt, ImplementationLaunch | 1,645 | `lifecycle/intake`, `lifecycle/preview`, `lifecycle/handoff` | LIFE-01, 05, 08, AI, Dictation | ADAPT | L | FeatureStoreLifecycleHostTests (2 of 12), HandoffHostTests (2 of 3), FeaturePreviewDiscussionHostTests (2), FeaturePreviewGateHostTests (1), FeaturePreviewHostTests (2), FeaturePreviewLinkHostTests (4), FeaturePreviewPolicyHostTests (1) |
| LIFE-10 | L/ BugBasket, BugBatch, BugValidity, BugValidity+Report, FeatureBugDiscussion, FeatureBugReports, FeatureBugValidity | 1,422 | `lifecycle/bugs` | LIFE-01, 05, 08, Git, AI | ADAPT | M | BugBasketHostTests (1), BugDiscussionHostTests (1), BugValidityHostTests (1), BugValidityReportHostTests (1), BugValidityRepositoryHostTests (0) |
| LIFE-11 | P/ (all 11 files) | 1,918 | `projectops`, `projectops/shellpick` | Core (proc, atomic file, settings), Terminal, AI, Shell (prompts, notifications) | ADAPT | L | ProjectOperationsHostTests (2), ProjectOperationMergeHostTests (1), ProjectOperationWritesHostTests (1) |
| LIFE-12 | D/ DatabaseConnection, DatabaseExplorer, DatabaseKeychain, DatabaseSQL, DeploymentStore+Databases, DeploymentDiscovery*, CloudServices, DeploymentModels, DeploymentLogs | 2,326 | `deploy/model`, `deploy/discovery`, `deploy/database`, `deploy/cloud` | Core (command policy, secrets), LIFE-13 for the store half | ADAPT | M | DatabaseExplorerHostTests (1), DatabaseExplorerLocalHostTests (1), DeploymentDiscoveryHostTests (2), IssueSyncAndCloudHostTests (1 of 2) |
| LIFE-13 | D/ DeploymentAdvisor, DeploymentExecutor, DeploymentStore, DeploymentStore+Looking, DeploymentStore+Report, DeploymentVerification, DeploymentsHost, GitHubDeployments, SmokeChecks, SystemProbe, VersionProbe | 2,327 | `deploy/exec`, `deploy/probe`, `deploy/store` | `deploy/model` and `deploy/cloud` of LIFE-12, LIFE-11 (`shellpick`), Core, Git, AI | ADAPT | L | DeploymentTaskHostTests (2), DeploymentStagingHostTests (1), DeploymentCockpitEvidenceHostTests (2), DeploymentResolutionHostTests (2), DeploymentSmokeCheckHostTests (2), DeploymentStoreHostTests (1), DeploymentStoreRefreshHostTests (1), DeploymentVersionProbeHostTests (2), DeploymentVerificationHostTests and DeploymentVerificationHostDoubles (0), ExecutorAndDiscoveryHostTests (1 of 2) |
| LIFE-14 | LV/ Workflow*.swift (10 files), DefinitionOfDoneView | 2,000 | `ui/lifecycle/workflow` | LIFE-02, 03, 05, Shell | REDESIGN | M | WorkflowEditorLayoutHostTests (4), WorkflowEditorInteractionHostTests, WorkflowEditorPickerHostTests, WorkflowEditorLayoutSupport, WorkflowEditorTabMeasurement (0 each): rewrite as browser tests |
| LIFE-15 | LV/ Cycle*, Issue*, Intake*, LifecycleStatusChange, BugBasketView, HandoffViews (12 files) | 3,120 | `ui/lifecycle/issues` | LIFE-01, 05, 06, 07, 09, 10, Shell | REDESIGN | L | none in the slice; new browser tests |
| LIFE-16 | LV/ Feature*.swift (11 files) | 3,222 | `ui/lifecycle/feature` | LIFE-01, 05, 08, 09, 10, Shell | REDESIGN | L | none in the slice; new browser tests |
| LIFE-17 | MarkView/Views/ProjectOps, MarkView/Views/Deployments (16 files) | 2,677 | `ui/projectops`, `ui/deployments` | LIFE-11, 12, 13, Terminal, Shell | REDESIGN | M | none in the slice; new browser tests |

Lines by class: MECHANICAL 5,445; ADAPT 20,084; REDESIGN 11,019; REUSE, DEFER and DROP 0. LIFE-10 is a little below the target size; it is kept apart because the validity check has its own Windows edge (tar) and its own tests.

### Order of work
1. LIFE-01 lands `lifetypes` first (about 200 lines, one commit). 2. LIFE-02, 04, 06, 11, 12 (`deploy/model`) can then run at once. 3. LIFE-03, 07, 13. 4. LIFE-05. 5. LIFE-08, then 09 and 10. UI units start as soon as the snapshot types of section 4 are frozen, against recorded snapshots.

### Import cycles that must be cut (Go refuses them, Swift allows them)
- `ProjectWorkflow.swift` uses `IssueKind`, `TransitionKind`, `LifecycleCondition`, `LifecycleActorKind` from `IssueLifecycle.swift`, and `IssueLifecycle.swift` uses `ProjectWorkflow`. These four enums, `LifecycleActor`, `LifecycleRole`, `IssueStatus.normalize` and `FeatureVocabulary` go to the leaf package `lifetypes`, written by LIFE-01.
- `ProjectWorkflowStore.existingSettings` and `adopted` use `ProjectDeliveryPolicy` and `ReleaseRequirement`, which live in `IssueLifecycleEvidence.swift`. They are pure text readers: LIFE-02 ports these two types into `workflow`, and LIFE-07 imports them. This is the only split of a Swift file between two units.
- `FeatureStore` creates its coordinator and its assistant, and both point back to the store (`L/FeatureStore.swift:72,81`). In Go the store knows neither. LIFE-05 defines the `Project` aggregate that owns store, coordinator and assistant; the store calls a `StatusRules` interface.

## 4. Public contracts to freeze
```go
// lifecycle/lifetypes
type IssueKind string          // "feature" | "bug"
type Role string               // "not-started" | "active" | "completed" | "cancelled"
type Actor struct { Kind ActorKind; Name string; Session *string } // human | ai | system
type Condition string; type TransitionKind string                  // raw values as in Swift
func NormalizeStatus(s string) string                              // trim, lower, "_" and " " become "-"

// lifecycle/docs (reads and writes Markdown; no goroutines)
type StatusStore interface {
    Status(kind IssueKind, issue string) (status string, ok bool)
    CompareAndSet(kind IssueKind, issue, expected, to string) (written bool, err error)
}

// lifecycle/journal
type Storage interface { Append(Record) error; Load() ([]Record, error) }
type Service interface {                    // ONE instance per canonical project root in the process
    Apply(Request) ApplyResult              // applied|unchanged|duplicate|rejected|stale|failed|unrecorded
    ApplyReplacement(...) ApplyResult
    History(kind IssueKind, issue string) History
    RecoverPending() []Recovery
}
func Decide(Request) Decision               // pure

// lifecycle/coordinator: what agent tools, Cockpit, QA, UI Studio, Workspace call
type Project interface {
    Snapshot() ProjectSnapshot              // immutable, versioned
    Transition(kind, issue, to string, actor Actor, o TransitionOptions) ApplyResult
    Request(ctx context.Context, kind, issue, to string, actor Actor, o RequestOptions) ApplyResult
    StartByHandoff(kind, issue, tool string, actor Actor) ApplyResult
    ConfirmDelivery(kind, issue, note string, actor Actor) ConfirmResult
    CreateFeature(title, idea string) (slug string, err error)
    CreateBug(BugDraft) (id, path string, err error)
    CreateObject(kind ObjectKind, slug string, d ObjectDraft) (Object, error)
    UpdateObject(id, slug string, edit func(*frontmatter.Doc)) error
    Context(kind, issue string) string      // text for markview_issue_context
    ProposeWorkflow(raw json.RawMessage, summary, by string) (Proposal, error)
}

// lifecycle/evidence
type Transport interface {                  // replaces IssueEvidenceCollector.Transport
    GHAvailable() bool
    Repos(ctx context.Context, root string) []git.Repo
    Run(ctx context.Context, args []string, root string, git bool, timeout time.Duration) git.Output
}

// projectops
type Store interface {                      // one per canonical project root
    Payload() Payload                       // same JSON as payloadJSON()
    Run(id string, host PresenterID) error; Cancel(id string, confirm bool); ForceStop(id string)
    Save(Operation) error; Delete(id string) error; Discover(nodes []Node) error
    StopAllBeforeQuit(ctx context.Context) (mayQuit bool)
}
type ShellPlan struct { Shell ShellID; Exe string; Args []string; Reason string } // Shell "" = unavailable
func PlanShell(op Operation, host HostTools) ShellPlan

// deploy
type Executor interface { Run(ctx context.Context, command, stdin string, timeout time.Duration) CommandResult }
type Probe interface { Look(ctx context.Context, checks []Check, system bool) (Snapshot, error) }
type SecretStore interface { Set(service, account, value string) error; Get(service, account string) (string, bool, error); Delete(service, account string) error }
```
Events for the UI, each with `{root, version}` and a snapshot or the changed part: `lifecycle.project`, `lifecycle.assistant` (jobs, partial answer), `lifecycle.cycle`, `lifecycle.sync`, `workflow.templates`, `projectops.payload`, `projectops.run`, `deploy.store`, `deploy.approval`, `deploy.database`, `deploy.advice`. The payload names of `P/ProjectOperationsStore+Payload.swift` are already read by an existing JavaScript page and stay unchanged.

## 5. macOS dependencies and the Windows replacement

| macOS use | Evidence | Windows replacement |
|---|---|---|
| FSEvents watch, latency 1 s | `MarkView/Models/Shared/ProjectChangeMonitor.swift` (whole file), started at `L/FeatureStore.swift:128` | Core watcher on `ReadDirectoryChangesW` with `bWatchSubtree` on `docs`. On buffer overflow report "everything changed". Keep the fallback poll. |
| Trash | `L/FeatureStore+Objects.swift:123,163,215` | Recycle Bin through `IFileOperation` with undo allowed. If the volume has no bin, ask before a permanent delete; do not fall through silently. |
| Full user name as actor | `L/FeatureStore.swift:225` | `git config user.name` first (unchanged), then `GetUserNameExW(NameDisplay)`, then `user.Current().Username` without the domain part. |
| `stat` device, inode, nanoseconds | `L/TransitionJournal.swift:114-119,182`, `L/MarkdownIssueStatusStore.swift:51` | `GetFileInformationByHandle` (volume serial, file index, size, last write time). |
| `/usr/bin/tar` | `L/BugValidity.swift:180` | Go `archive/tar` reading `git archive` output. Refuse absolute names, `..`, and links that leave the folder. Skip, and count, names that Windows cannot hold. |
| PDFKit text | `L/FeatureIngest.swift:189` | Text through the pdf.js that D10 already brings, or a pure Go reader; see risk 9. |
| UTType audio and image tests | `L/FeatureIngest.swift:192-196` | Fixed extension table. |
| JavaScriptCore syntax check | `L/FeaturePreviewScripts.swift:136` | esbuild's Go API (`api.Transform`, no output used), pure Go. It must reject `import` and `export` in a classic script itself, because esbuild accepts them. Message texts differ; tests compare file and line, not the text. |
| AppKit panels, drag, clipboard, alerts | `LV/IntakeTextEditor.swift:70-135`, `LV/HandoffViews.swift:278`, `LV/IssueSyncViews.swift:219`, `LV/WorkflowTabView.swift:272` | Shell slice dialogs, HTML drop and paste events; pasted images are written as PNG by Go. |
| Drag of requirements between issues | `LV/FeaturePanelBuildViews.swift:128,155` | HTML drag and drop with the same `from|id` value. |
| Workflow diagram on SwiftUI `Canvas` | `LV/WorkflowDiagramView+Canvas.swift:50,104` | SVG in React. Layout and hit tests stay in Go (LIFE-03) and are sent as geometry. |
| UserNotifications | `P/ProjectOperationNotificationRouter.swift:8,34`, `P/ProjectOperationsStore+Runs.swift:74,139-148` | Toasts of the shell slice; see 5.4. |
| Login shell in a PTY | `MarkView/Models/Terminal/TerminalSession+Process.swift:75-81` | Shell plan of 5.1 in ConPTY. |
| `kill` of process groups | `MarkView/Models/Terminal/TerminalSession+Process.swift:163-168`, `P/ProjectOperationRun.swift:36,44,60` | Cancel ladder of 5.1. |
| `/bin/sh -c` for local and cloud commands | `D/DeploymentExecutor.swift:113` | Direct argv execution or an approved shell; see 5.2. |
| `/usr/bin/ssh`, `ssh-keyscan`, `ssh-keygen` | `D/DeploymentExecutor.swift:190,211,216` | `%SystemRoot%\System32\OpenSSH\*.exe`, then PATH, then Git for Windows. |
| SSH connection sharing | `D/DeploymentExecutor.swift:137-168` | Not available on Windows; see 5.2. |
| Keychain | `D/DatabaseKeychain.swift:7-26` | Windows Credential Manager; see 5.3. |
| `psql` through a POSIX script | `D/DatabaseExplorer.swift:80-100` | `pgconn` for local and cloud environments; see 5.3. |
| Local system script (`/proc`, `sysctl`, `df`, `ps`) | `D/SystemProbe.swift:90-135` | Native Go probe; see 5.2. |
| `log show` as the system log | `D/DeploymentLogs.swift:18` | `wevtutil qe System` and `Application`, last 200 events, run as a built-in reader. |
| Install advice (`brew ...`) | `L/IssueSyncRun.swift:232`, `D/DatabaseConnection.swift:206`, `MarkView/Models/AI/ProviderHints.swift:18-24` | One table with a `winget` or `npm` line per tool; "On this Mac" becomes "On this computer". |

### 5.1 Running project operations on Windows
**What exists today.** An operation is one line of shell text run as `$SHELL -l -c <command>`. Discovery asks the assistant for "the exact runnable shell text" and reads only `*.sh` scripts (`P/ProjectOperationDiscovery.swift`, `isProjectInput`). The file `.markview/operations.json` is shared by the team through git, so the same command is offered on every platform.

**Rule 1: do not translate commands.** The app never rewrites POSIX text into PowerShell. It picks a shell, or says why the command cannot run here.

**Rule 2: an override per platform lives in unknown keys.** The Swift decoder keeps keys it does not know in `extra` and writes them back (`P/ProjectOperation.swift:56`, `merged` copies `extra` for an unchanged operation). So the Go app may add these optional keys without a version change:
```json
"shell" : "bash",
"windows" : { "command" : "powershell -File deploy.ps1", "cwd" : ".", "shell" : "powershell" }
```
`shell` is one of `cmd`, `powershell`, `bash`, `wsl`. `version` stays 1, because a Swift app treats version 2 as read-only.

**Rule 3: `PlanShell` decides in this order**, and the confirmation dialog shows the chosen shell, the full command and the folder.

| Step | Test on the command | Result on Windows |
|---|---|---|
| 1 | `windows` override present | Use it. |
| 2 | `shell` present | Use it, or "not installed". |
| 3 | A program that exists only on macOS: `xcodebuild`, `xcrun`, `codesign`, `notarytool`, `hdiutil`, `osascript`, `launchctl`, `defaults`, `pbcopy`, `sw_vers`, `brew`, `pod`, `open -a`, `/usr/bin/sample` | Unavailable: "needs macOS". The operation stays in the list, disabled, with "Add a Windows command". |
| 4 | `.ps1` script, or a `Verb-Noun` first word | `pwsh.exe`, else `powershell.exe`, with `-NoProfile`. The app does not pass an execution policy bypass; a policy error is shown as it is. |
| 5 | `.cmd` or `.bat` script | `cmd.exe /d /s /c`. |
| 6 | POSIX syntax: `./x.sh`, `*.sh`, `sh`, `bash`, `source`, `export`, `NAME=value cmd`, `$NAME`, `$(...)`, backquotes, single quotes, a here-document, `/dev/null`, `~/`, `;` between commands, a trailing `&` | Git Bash: `bash.exe -l -c <command>`. |
| 7 | Plain words, double quotes, `&&`, `||`, `|`, `>` with programs found through PATH and PATHEXT (`npm`, `go`, `dotnet`, `docker`, `gh`, `make`, ...) | `cmd.exe /d /s /c`. It is chosen over PowerShell because `npm` resolves to `npm.ps1` in PowerShell, which a policy may refuse, and because Windows PowerShell 5.1 has no `&&`. |
| 8 | Git Bash missing in step 6 | Unavailable, with "Install Git for Windows" and "Run in WSL". |

- Find Git Bash through the registry value `InstallPath` of `SOFTWARE\GitForWindows` (HKLM, then HKCU), then beside `git.exe`. Never take `bash.exe` from PATH: `System32\bash.exe` starts WSL.
- WSL is only used when the person selects it for the operation. It sees another home folder, other credentials and other tools, and the project under `/mnt/<drive>/`.
- PATH: a program started from Explorer keeps the environment of its start. Build a fresh one with `CreateEnvironmentBlock`, so tools installed later are found. This replaces the reason for the login shell.
- Add to discovery on every platform: `*.ps1`, `*.cmd`, `*.bat` at the root and in `scripts`, `bin`, `deploy`, `tools`, and tell the assistant the platform. Restricted locations gain `%APPDATA%`, `%LOCALAPPDATA%`, `%ProgramData%\ssh`, drive roots, `C:\Users`, `C:\Windows`; the reference pattern gains `[A-Za-z]:\` and `..\` paths.
- `cwd`: the file always stores `/`. `resolve` treats a leading `/` as absolute (`P/ProjectOperationsStore.swift`, `resolve`); on Windows such a path is "Working directory unavailable", never a folder of the current drive. `storedPath` writes `/Users/<user>/...` for another person's folder; on Windows write `C:/Users/<user>/...` in the same way.

**Cancel ladder** (Swift: SIGINT, 30 s, SIGTERM, 5 s, SIGKILL). Windows: write byte 0x03 to the ConPTY input; after 30 s close the pseudo console, which sends `CTRL_CLOSE_EVENT`; after 5 s `TerminateJobObject`. "Force stop" goes to the last step at once. States and countdown text stay the same.

**Exit codes.** A process ended by Ctrl+C returns 0xC000013A (3221225786). Swift stores `exitCode` as `Int32`; a larger number makes the whole run record undecodable there. Store `int32(uint32(code))`, here -1073741510, and show the hexadecimal form.

### 5.2 Deployments on Windows
- **SSH.** Keep the OpenSSH client, because it brings the person's config, agent, ProxyJump and hardware keys; do not use `golang.org/x/crypto/ssh`. Remove `ControlMaster`, `ControlPath` and `ControlPersist` on Windows: multiplexing [does not work with Windows OpenSSH](https://www.github.com/openssh-rust/openssh/issues/46). Each command is then a new connection, so run at most 2 per host at a time and cache nothing across a changed key file.
- The remote side stays POSIX: `sh -s` with the script on standard input (`D/DeploymentStore+Looking.swift:67`). The script must have LF line ends. Embed it with `go:embed`, add a `.gitattributes` rule `*.sh text eol=lf`, and test that it holds no CR.
- `known_hosts`: `HostKeys.trust` writes mode 0600. On Windows set an access list for the current user, SYSTEM and Administrators only; OpenSSH refuses files that others can write.
- **Local look.** There is no `sh`. `Probe` is implemented in Go for all platforms: host, uptime, CPU count, memory, fixed disks, six busiest processes, `docker ps` with its 2 s limit. Windows has no load average: leave `load` empty and show CPU use instead, so that the "load per CPU" health rule does not fire. `systemd` checks answer `unknown`, not `fail`; a `fail` would turn health critical.
- **Checks in Go** when the environment is local or cloud: port = dial with 3 s; http = GET with 8 s and no redirects (the script uses `curl` without `-L`), `expect` empty means 2xx or 3xx, `2xx` is a prefix, else an exact code; docker, postgres, redis and mysql call their own CLI with an argument list.
- **Version probe over HTTP** uses Go's client for local and cloud environments with the same limits (3 redirects, 8 s, 65,536 characters of body) and keeps the `curl` text for SSH, where the request must start on the server.
- **Security: `CommandPolicy` only understands POSIX shell text.** In `cmd.exe` the words `date`, `type`, `sort` and `echo` have other effects, and `%NAME%`, `^` and `&` are syntax that the splitter does not know. Therefore a command classified read-only may run unattended only when it goes (a) over SSH, (b) through Git Bash, or (c) as one command split by `CommandSplitter` and started directly, without any shell. Any command that needs `cmd.exe` or PowerShell always asks the person. Arguments that hold `%`, `^`, `&`, `|`, `<`, `>`, `"` or `!` are never passed unattended to a `.cmd` shim.
- Add blocked patterns: `format <drive>:`, `diskpart`, `rd /s` and `del /s` on a drive root or the profile, `Remove-Item -Recurse` on the same, `Stop-Computer`, `Restart-Computer`, `vssadmin delete shadows`, and `iwr`, `irm` or `curl` piped into `iex`. The pattern table belongs to the Core slice (`Packages/MarkViewCore/Sources/MarkViewCore/CommandPolicy.swift`).
- Node versions: `searchPath` prefers the default nvm version, then Volta (`D/DeploymentExecutor.swift:84-106`). On Windows use `%NVM_SYMLINK%` (nvm-windows), Volta's `bin`, then the fresh PATH.

### 5.3 Database explorer and secrets
- Use `github.com/jackc/pgx/v5/pgconn` with the simple protocol and text results for local and cloud environments. The server then sends the same text that `psql --csv` prints, NULL is an empty cell, and nobody has to install `psql`. For SSH environments keep the script, because the database is often reachable only from the server.
- Settings to pass: `default_transaction_read_only=on` for reads, `statement_timeout` (20 s), `lock_timeout=3000`, `idle_in_transaction_session_timeout=20000`, `application_name=MarkView`, connect timeout 15 s, plus the URL's `options`, `sslmode` and `channel_binding`.
- `SQLPolicy` still decides first. It allows one statement; `pgconn` in simple mode would run several, so this check is the only guard.
- The password never appears in an argument, a log line or an error: keep `scrub` for the plain and the percent-encoded form.
- **Credential Manager:** generic credential, target `MarkView database connection/<account>`, `CRED_PERSIST_LOCAL_MACHINE`, value in UTF-8. The blob limit is 2,560 bytes; refuse longer text with a clear message. The account is `<project path>|<environment>|<database>` (`D/DeploymentStore+Databases.swift:83`); on Windows use the canonical path with one drive-letter case.
- `deployments.json` stores `source: "keychain"`. Keep that word on every platform: another value makes the whole file undecodable for Swift.
- `.env` target paths: refuse a drive letter, `\`, a leading `/` and `..` after cleaning (`D/DatabaseConnection.swift:185-186` checks only `/` and `..`).

### 5.4 Notifications
An operation notifies only when the app is not active and notifications are not suppressed by closing. The router also carries Cockpit notices and assistant questions, so its `Destination` type (cockpit, operation, assistantQuestions) belongs to the shell slice and LIFE-11 only sends. A Windows toast needs an AppUserModelID and a Start menu shortcut; a click must bring the window that started the run to the front and open the run. Swift asks for permission at the first run; Windows has no such question, so read the notification setting and stay silent when it is off.

## 6. Behaviour that is easy to break

### Front matter: what "round trip" really means
The source is `MarkView/Models/Shared/FrontMatter.swift` and `FrontMatterFile.swift` (425 lines, owned by the shared slice; LIFE-01 is its first client and should own the golden tests).
- It is not byte-preserving in general. It has one canonical output, and files the app wrote are a fixed point of parse and write, with the exception below. Go must reproduce the canonical writer byte for byte and must not use a YAML library.
- Reading turns CRLF into LF (line 83), tabs into two spaces, and drops blank lines inside the block. A comment line or an unmodelled line sets `isLossless = false` (line 117), and then every writer refuses the file with the message "has YAML the app cannot rewrite safely".
- **Silent change:** a block scalar (`|` or `>`) loses its inner indentation and blank lines, and a trailing `# comment` on a value is dropped, while `isLossless` stays true (line 125, `stripComment`). Keep this behaviour for parity; list it as a known defect to fix in both apps together.
- **Fixed-point exception:** an empty map is written as `key: {}` (line 308) but read back as the string `{}`, which is then written as `key: "{}"`.
- The writer puts `---`, the entries, `---`, one blank line, the body without leading and trailing newlines, and one final LF (line 99).
- A list is inline when it has at most 8 items and each is shorter than 40 characters without a line break (line 318). "Characters" are grapheme clusters, so an emoji counts once: use `github.com/rivo/uniseg`, not runes.
- Quoting: empty text, outer spaces, `: `, a final `:`, ` #`, LF, CR, TAB, or a first character of ``[]{}#&*!|>'"%@`-?,`` (line 348). Inline items also when they hold a comma, a quote or a bracket.
- `schema: 1` is added at the end when missing; a file with a newer schema is never written.
- The status writer has a second path for files that are not lossless: it replaces only the value of the one top-level `status` line, keeps CRLF, comments and all other bytes, and refuses ambiguous files (`L/MarkdownIssueStatusStore.swift:103-160`). Port the regular expressions with their tests; this path is the one that is byte-preserving.
- On Windows, `core.autocrlf` gives CRLF working files. A normal app edit then writes LF for the whole file. Keep LF: git shows no difference, and D12 asks for equal bytes.

### Ids, names and layout
- Object folders and prefixes: `requirements/REQ-`, `questions/Q-`, `decisions/DEC-`, `findings/F-`, `research/R-`, `references/SRC-`; plus `overview.md`, `discussion.md`, `implementation/plan.md`, `preview/index.html`.
- The next id is above every id in front matter, every file name, and every mention of that id in any text of the feature, so a deleted id is never reused (`L/Feature.swift:140-158`). The format is `%03d` and grows beyond 999.
- A slug keeps ASCII letters and digits only, at most 8 words (`L/FeatureModels.swift:237-239`); a title without ASCII letters becomes `feature`, then `feature-2`. **Windows:** `con`, `prn`, `aux`, `nul`, `com1` and similar are valid slugs in Swift and invalid folders on Windows. Add the suffix `-2` to such a slug on creation, and report an existing one as unreadable instead of skipping it.
- A bug file name is the id plus 50 characters of the slug, created exclusively (`L/BugReportWriter.swift:28,50`). Swift reports the failure when two writers take one number; Go should retry with the next number.
- `isStructured`: a folder without `overview.md` is a hand-written feature. It is listed with status `draft` and gets an overview at the first change.
- Bugs sort by file name descending and objects by id ascending with `localizedStandardCompare` (numbers inside text compare by value); features sort by title with `localizedCaseInsensitiveCompare`. Write one natural comparison in Core and check it against recorded Swift orders. Do not use the Windows locale.
- `created` and `updated` are UTC days. `IssueSort.parseDate` reads such a day as local midnight, while cycle time reads it as UTC (`L/CycleTimeModel.swift:94`). Keep both.

### Journal and transitions
- One change is `begin`, a compare-and-set of the status, then `applied`. A repeated command id returns the first applied outcome; a rejected one is decided again. A repeated identical rejection by the system actor is not written again.
- `at` always has exactly three fraction digits and `Z`. `sessions.jsonl` and `lifecycle-events.jsonl` use whole seconds; Swift's `.iso8601` decoder rejects a fraction, so a line with one would be skipped.
- **Every non-optional key must be written, also when empty**: `id`, `phase`, `command`, `kind`, `issue`, `from`, `to`, `actor`, `at`, `override`, `bypassed`, `missing`, `evidence`. Swift's generated decoder does not use the property defaults. Optional keys (`reason`, `transitionKind`, `message`, `verified`, `target`, `githubOutcome`, `workflowRevision`, `variant`, `humanEvidence`) are left out when nil. The same rule holds for `DeploymentEnvironment`, `DeploymentCheck` and `RuleVariant`, where one missing key makes the whole file unreadable.
- JSON text: `transitions.jsonl` has sorted keys, `/` written as `\/`, and no HTML escaping. Go's encoder must have `SetEscapeHTML(false)` and a slash replacement. UUIDs are upper case.
- Unknown phases or damaged lines are skipped and stay in the file. Appending first ends a line that has no newline.
- The history cache is valid only while size, time, identity and device are equal (`L/TransitionJournal.swift:114-182`). Without it a project with 150 items read the log 150 times on the main thread (BUG-117 in the comment). On Windows the time resolution is 100 ns; also compare the size.

### Races found in the Swift code; fix them in Go, do not copy them
1. **Recovery can close a live operation.** `IssueTransitionService` has its lock per instance (`L/IssueTransitionLog.swift:33`), and every window creates its own instance (`L/FeatureStore+Lifecycle.swift:54`). `recoverPending` runs in a detached task (`L/IssueLifecycleCoordinator+Reconciliation.swift:39`). Window B can read window A's `begin` and append `aborted` before A writes the status; the journal then holds `aborted` and `applied` for one operation. Go: one service per canonical root in the process, found by a registry.
2. **Two processes.** The Swift app and the Go app, or two Go processes, have no common lock. Go takes a lock file `.dde/lifecycle/.lock` around `Apply` and `RecoverPending`, and recovers only a `begin` older than 10 s. Swift does not honour the lock, so document "one app at a time per project" until parity.
3. **Lost edits.** `writeFile` reads, checks and replaces without comparing the content it was based on (stated in `FrontMatterFile.swift`). Go: `UpdateObject` reads bytes, edits, reads again, and retries up to 4 times when they differ, as `operations.json` already does (`P/ProjectOperation.swift:248`).
4. **Watcher echo.** `generation` drops a background read that started before the app's own write (`L/FeatureStore.swift:67,184,190,251`). Keep it: compare the generation, the root and cancellation before publishing.
- Timings: watcher latency 1 s, debounce 0.7 s, poll 60 s with a file check at every second tick, delivery check at most every 300 s per item, session sighting at most every 60 s, retry of recovery after 0.5 s. The poll pauses while the app is in the background.
- Windows: a rename over a file that another program holds open fails with a sharing violation. Retry for up to 2 s, then report. Renaming the staging folder of a handoff fails while any file in it is open, so close every handle first (`L/SpecificationHandoff.swift:143`).

### Cycle time
- Durations come from roles, never status names. Waiting is start to first active; cycle is first active to first completed in the same round; lead is start to completed; acceptance is first to second completed. A real reopening starts a new round; the latest round with a value counts.
- A baseline, a replacement or a first sight is not an event. The start is known only when `created` is the same UTC day as the first record.
- Median = middle or mean of two; P85 = nearest rank `ceil(0.85 n)`; pace needs 8 samples; trend compares 30 days with the 30 before, needs 5 samples each, and changes colour above 20 percent; 5 items in one minute are a bulk import (`L/CycleTimeReport.swift:43,57,159-161,324-327`).
- A record older than the one before is moved forward and marked. Rounding is half away from zero: use `math.Round`.
- Swift iterates dictionaries in random order in `markBulk` and in some validation messages; sort in Go, and compare messages as sets in the golden tests.

### Workflow
- Four roles: `not-started`, `active`, `completed`, `cancelled`. Names of statuses mean nothing to the code except for a status the workflow does not have.
- A save needs the revision it started from, writes `pending-replacements.json` before `workflow.json`, then moves the items, and finishes at the next start. Only a person saves. A damaged file or one from a newer app is never overwritten; standard rules apply and the reason is shown.
- An unknown rule `event` is kept but reported by validation, so such a file loads as damaged.
- Ready and every start need the HTML preview when the feature records `ui_change: yes`, although no rule lists it.

### GitHub evidence and sync
- Close only when all linked items have verified completion; reopen only when linked work was reopened after the closing time; anything else is a note. GitHub never changes a local status.
- The documents are read again just before each write, and the issue is read back after it; the result is `confirmed`, `failed` or `unconfirmed`. Outcomes count issues, not rows.
- Short references (`12`, `#12`, `owner/name#12`) count only when the whole field is a list; full URLs always count.
- Limits: 400 mainline commits, 30 units, 20,000 merged messages, 300 side matches, batches of 40 pull requests, 30 releases of which 6 are compared, 3,000 files per commit (then "unknown"). Shallow clones take file lists from GitHub.
- The discussion scan also accepts the Russian words "коммит" and "слил" (`L/IssueEvidenceCollector.swift:205`).
- `git` output is decoded as UTF-8; pass `-c core.quotepath=off` and `-c i18n.logOutputEncoding=UTF-8` on Windows. Paths in `--name-only` always use `/`. `relativePath` must also return `/`, because commit messages name `docs/features/<slug>`.

### Regular expressions
Go's `regexp` has no lookaround. 14 source lines of this slice use it (measured by `grep` for `(?<`, `(?!` and `(?=`): `IssueSync.swift`, `IssueLifecycleEvidence.swift`, `IssueEvidenceCollector.swift`, `LifecycleCapture.swift`, `MarkdownIssueStatusStore.swift`, `ProjectOperationDiscovery.swift`, `DatabaseSQL.swift`. Use `github.com/dlclark/regexp2` with a match timeout for these and for the person's own version probe pattern, or hand-written boundary checks. `\d`, `\b` and `\s` are Unicode-aware in ICU and ASCII in RE2.

### Assistant rounds
- 30 call sites in the Lifecycle folder build a prompt with a JSON schema or plain text. Default effort is `low` and timeout 400 s; discovery, answers and intake use `medium`; review, research, decide-the-rest, resolve-all and preview generation 900 s; consolidation 1,200 s; planning and apply 600 s.
- One job per key (`explore:<slug>`, `answer:<slug>`, ...). A second start is refused with "That is already running". An answer is dropped when another folder was opened.
- At most 3 questions per round and 6 at intake; no new round while a question is open; a question with the same title is not created twice; `questions_left` is never below the number just asked.
- "Apply" routes settlements to requirements first, then rewrites up to 4 documents side by side, and marks them `applied` only when all succeeded. A second apply waits for the first.
- Overview edits apply only when `find` occurs exactly once. A ticked criterion stays ticked when its text is unchanged.
- An AI that says "already fixed" closes a bug only with a valid basis, at least one existing file of the exported commit with a finding, and an explanation (`L/BugValidity.swift`, `alreadyFixed`). Compare evidence paths case-sensitively on Windows too.
- Context limits count grapheme clusters (45,000 in all, 6,000 for the overview, 10,000 for the original request). Prompt texts are part of the behaviour: move them unchanged into embedded files.

### Operations and deployments
- `operations.json`: order by `id`, sorted keys, slashes not escaped, all standard keys present with `null` for absent ones, `discoveredFields` left out when absent. The file on disk is read every 1.5 s; source fingerprints every 15 s.
- The definition is read again from disk between the click and the confirmation, and a run keeps its own snapshot.
- Re-discovery never overwrites a field the person changed; a deleted discovered operation stays as a tombstone; a rejected command is remembered by hash on this machine.
- Scan limits: 10,000 files, 128,000 bytes per file, 5 external folders, 500 files each, 200 files and 2,000,000 bytes in all.
- Deployment approval: one dialog at a time, a queue behind it, and "no" after 180 s; closing the window answers "no" to all.
- Output is cut at 2 MB; the command log shows the last 200 entries; the load history keeps 120 samples; auto refresh is every 30 s.
- Smoke check: no required check gives Unknown; one failed gives Failed, even when another is missing; results of an earlier look are never reused.

## 7. Persistent formats and protocols touched

| Path | Format and version | Notes for Go |
|---|---|---|
| `docs/features/<slug>/overview.md` and object files | Front matter, `schema: 1` | Main keys of the overview: `type, id, title, status, owner, created, provenance, understanding, understanding_notes, questions_left, issue, issues, priority, ui_change, intake, handoff_files, removed_since_explore, restarted`. Objects add `feature, updated, applied, resolved_by, superseded_by, produces, depends_on, decisions, sources, refs`. |
| `docs/features/<slug>/implementation/plan.md` | Front matter with `issues` as a list of maps, `epic` | The body is generated again at each save. |
| `docs/bugs/BUG-nnn-*.md` | Front matter: `type, id, title, status, severity, reporter, created, provenance, questions, feature, duplicate_of, regression_of, ready_to_fix` | Sections kept by a rewrite: Agreed, Validity check, Attachments, Clarifications, Discussion, Original description. The last one runs to the end of the file. |
| `docs/handoffs/<slug>/revisions/<000001>/record.json` and `files/` | Bare JSON: `number, actor, createdAt, linkedFiles, hashes` | **`createdAt` is a number: seconds since 2001-01-01 UTC** (default `JSONEncoder`, `L/SpecificationHandoff.swift:137`). Hash keys use `/`. Key order is not defined in Swift, so compare values, not bytes. |
| `.dde/lifecycle/transitions.jsonl` | JSON lines, no version field, 11 phases | See section 6. |
| `.dde/lifecycle/sessions.jsonl` | JSON lines, `op` is `attach` or `seen` | Whole seconds. |
| `.dde/lifecycle/cycle-time.json` | Envelope `{schema: 1, updatedAt, data}`, ISO 8601 dates | A bare older payload is still read. |
| `.dde/workflow/workflow.json` | `schema: 1`, `revision`, pretty, sorted keys, final LF | Swift drops unknown keys at the next save. Do not add keys. |
| `.dde/workflow/assignments-pending`, `pending-replacements.json` | Empty marker; envelope, schema 1 | Marker is written before the workflow file. |
| `.dde/definition-of-done.json` | Envelope, schema 1 | Built-in wording always comes from the app. |
| `.markview/operations.json` | `version: 1` | Unknown keys survive; section 5.1 uses this. |
| `.dde/state.db` | Tables `project_operation_runs(id, json)`, `project_operation_run_events(id, started, json)` | The dates inside `json` are seconds since 2001; the column `started` is seconds since 1970 (`P/ProjectOperationHistory.swift:76,90`). Busy timeout 5 s. Other slices use the same file. |
| `.dde/deployments.json` | Envelope, schema 1 | Unknown keys are dropped by Swift. |
| `.dde/deployments-verification.json` | Envelope, schema 1 | `versionProbeOutcome` uses Swift's enum form: `{"ok":{"revision":"..."}}`, `{"unconfigured":{}}`. |
| `.dde/deployments-log.jsonl` | JSON lines: `id, time, environment, command, origin, outcome, status` | `status` is a signed 32-bit number. |
| Application Support `MarkView/lifecycle-events.jsonl` | JSON lines keyed by the absolute project path | Per machine, never shared. On Windows `%APPDATA%\MarkView\`, with the canonical path. |
| Application Support `MarkView/WorkflowTemplates/<id>.json`, `default.json` | `schema: 1`; at most 2,000,000 bytes | A template can be copied between machines, so its bytes follow `workflow.json`. |
| Settings keys | `features.active.<h>`, `features.issues.filter.<h>`, `features.issues.sort.<h>`, `projectOperations.fingerprints.<h>`, `projectOperations.rejected.<h>`, `lifecycle.models` | `<h>` is a prefix of a hash of the project path (12 or 24 characters, `ContentHash` in `MarkView/Models/AI/OutputLanguage.swift:49`). |
| `git`, `gh`, `ssh` | Argument lists in `L/IssueEvidenceCollector.swift`, `L/IssueSyncRun.swift`, `D/DeploymentExecutor.swift` | Keep the argument order; test doubles match on it. |

Pretty JSON of Swift writes `"key" : value` with a space before the colon, two-space indents, and an empty array over several lines. Go's `MarshalIndent` does not. The Core slice needs one `swiftjson` encoder; this slice needs it for `workflow.json`, `operations.json`, templates and all envelopes. Assumption: the sort of `sortedKeys` is plain byte order for the keys used here; the golden files settle it.

## 8. Test plan

**Port 1 to 1 (pure logic, table tests):** the policy, transition rule, workflow, catalogue, process, impact, story, description, diagram, cycle time, completion, reconciler, discrepancy, delivery evaluator, GitHub planner, SQL policy, CSV, database URL, smoke check, revision, cloud parsing, log plan and operation merge tests. Most Swift files hold many checks behind few test functions, for example 90 lines with checks behind one function in `IssueLifecyclePolicyHostTests.swift`. Give each group a Go subtest name, and compare the number of checks per file as the completeness measure, not the number of functions.

**Need a fake:**
- `evidence.Transport` with recorded `git` and `gh` answers (Swift already injects one).
- An assistant that returns queued JSON answers, for LIFE-08, 09 and 10; `ProjectOperationDiscoveryService.Fixture` shows the pattern.
- `Executor`, GitHub deployment fetcher, prompts, clock, notifier, secret store.
- A journal storage in memory that can fail at a chosen append, for the recovery tests.

**Golden files made once by the Swift app and stored under `go/testdata/golden/lifecycle/`:**
1. Front matter: about 60 inputs with the canonical output, `isLossless` and the parsed tree. Include CRLF, tabs, comments, block scalars, nested lists of maps, `{}`, emoji at the 39/40 limit, Cyrillic text, NBSP.
2. One `transitions.jsonl` with every phase and with `/`, `<`, quotes, U+2028 and Cyrillic text in the reason.
3. `workflow.json` for the standard workflow and every flow of the catalogue; one `operations.json` with unknown keys; every envelope file.
4. A handoff `record.json` and a `state.db` with two runs, for the 2001 epoch.
5. The cycle time report of a fixture journal as numbers and as `describe` text.
6. Sorted lists for the natural and the case-insensitive comparison.
7. All prompt texts for one fixture feature.

**Both directions:** a script opens a project written by Go in the Swift test host and reads it back. Run it on macOS CI until parity, because a missing key makes Swift skip a record without an error on screen.

**New Windows-only tests:**
- `PlanShell`: a table of about 80 commands with the expected shell; one real run in each installed shell; `System32\bash.exe` is never chosen.
- Cancel ladder with a child that ignores Ctrl+C and has a grandchild; exit code stored as a signed number.
- `CompareAndSet` and handoff publishing while another handle holds the file open.
- 200 parallel `Apply` calls from two processes on one project: no lost line, no `aborted` followed by `applied` for one id.
- Watcher: rename, `git checkout` of 500 files, buffer overflow.
- Slugs with reserved names; project path with spaces, Cyrillic letters, more than 260 characters, and a lower-case drive letter.
- Probe script holds no CR; an SSH look at a Linux container started by the test.
- Read-only policy: `date`, `type`, `echo x > f`, `%COMSPEC%`, `sort /o` never run unattended through `cmd.exe`.
- Credential Manager round trip and the 2,560-byte limit.
- Tar export with `aux.txt`, a symbolic link, two names that differ only in case, and `../x`.

**UI:** each React unit gets component tests on recorded snapshots and a few browser tests: intake to feature, one question round, forced status with a reason, workflow edit with replacements, operation run and cancel, approval timeout.

## 9. Risks and open questions

| # | Risk | What settles it |
|---|---|---|
| 1 | **Swift and Go write a shared file differently.** A missing key or a fraction in a date makes Swift skip records without a visible error. | Golden files and the two-way script before any other unit builds on LIFE-01 and LIFE-04. |
| 2 | **Team operations are POSIX or macOS text.** On Windows many will need Git Bash or a Windows command. | Run `PlanShell` over the `operations.json` files of five real projects and count the results per step. Question for the owner: may the app offer to write the `windows` override with the assistant's help? |
| 3 | **A POSIX command policy applied to Windows shells could run a harmful command unattended.** | The rule in 5.2 plus its test table; a security review of `shellpick` and `deploy/exec` before the first release. |
| 4 | **Two apps on one project** can close each other's journal operations. | The two-process test. Decide whether the first release refuses to open a project that the Swift app has open. |
| 5 | Front matter edge cases (graphemes, ICU trimming, block scalars). | Fuzz test: parse and write in both apps for all Markdown files of this repository's `docs/`, compare bytes. |
| 6 | Without connection sharing, a refresh of ten SSH environments every 30 s opens many connections and may trigger a server's limits. | Measure on Windows with three hosts. If slow, put the look, the version probe and the logs into one remote script. |
| 7 | Key agents: Windows has the OpenSSH agent service (off by default), Pageant and 1Password. | Try each with BatchMode; write the help text for `authFailed` per case. |
| 8 | `pgconn` and `psql` may differ in `sslmode` defaults, `channel_binding` or the text of some types. | Run the explorer tests against PostgreSQL 14 to 18 and a Neon database with both clients. |
| 9 | Text of PDF attachments: pure Go readers are weak on fonts without a map. | Compare a pure Go reader and pdf.js on 20 PDFs with the PDFKit text. |
| 10 | esbuild is more tolerant than a browser in some classic-script cases. | Run the preview tests, then a list of 30 broken scripts, against WebView2. |
| 11 | The assistant units have only a few direct tests in Swift (1 function for LIFE-08). | Record the prompts and the resulting files for one full feature in Swift first, then replay in Go. |
| 12 | A feature folder can hold hundreds of files, and each write reloads it. Antivirus makes opening files slow on Windows. | Measure `Feature.load` on 300 objects; if above 100 ms, cache objects by path, size and time. |

Open questions for the owner: Is WSL support needed in the first release? Should a `keychain` database that was connected on a Mac be offered for reconnection on Windows, or shown as an error as today? Should MySQL and Redis checks ship in the first Windows release, given that their command-line tools are rarely installed there?

## 10. Objections to D1-D13
- **D12, limited objection.** "Byte compatible" cannot be reached for files whose Swift key order is undefined: `record.json` of a handoff, the `json` columns in `state.db` and `deployments-log.jsonl` (no `sortedKeys`). For these the goal must be "same values, readable by both". For front matter the goal is "same canonical output", not "input bytes kept".
- **D7, addition.** The `proc` package needs a "console" mode with Ctrl+C and console close, next to Job Objects. A Job Object alone can only kill, which would lose the 30-second grace of an operation.
- **D9, addition.** Credential Manager limits a value to 2,560 bytes. The secrets interface should state the limit and return a typed error.
- **D13, addition.** The journal service, the operations store and the evidence log must be one instance per canonical project root for the whole process, not per window. In Swift only the operations store and the evidence log are.
- No objection to D1 to D6, D8, D10 and D11.
