# 09 UI Studio and Cockpit

## 1. What it does (max 15 lines, behaviour visible to the person)
**UI Studio** opens the project's real web application in a managed browser tab, started from its own development server.
- Every request of the page, and every request the development server makes to a backend, is answered by a simulated environment (REST, GraphQL, WebSocket, server-sent events, Socket.IO, Phoenix, Supabase Auth, Electron preload calls).
- An unknown request makes the project assistant write a rule; the page gets a 503 "preparing" answer after 8 seconds and is reloaded once when the rule arrives.
- The person picks an element, asks a question or asks for a change. MarkView applies the assistant's search and replace edits, verifies them in the rebuilt page, and can undo one change without losing later edits.
- Scenarios (populated, empty, loading, error, custom) fix the data, clock, time zone, locale, viewport, theme and browser permissions. Captures are compared pixel by pixel and exported as a feature package.

**Cockpit** turns a goal into a reviewed plan of steps and runs it after an explicit approval.
- Each step runs in a new agent terminal. Up to 3 read-only steps can run at the same time.
- The agent reports through MarkView tools with a one-use ticket. A policy gate refuses tools that the controls forbid. The project is compared before and after the step.
- Limits (time, fix cycles), live switches, notes, a supervisor assistant, bounded recovery, pauses with a named next action, and a verified completion verdict surround the run.
- A run never resumes by itself after MarkView closes. The person decides.

## 2. Size (files, lines, per sub-folder; measured by command)
Measured with `wc -l` and a per-file line count.

| Folder | Files | Lines |
|---|---|---|
| MarkView/Models/UIStudio | 110 | 21,076 |
| MarkView/Views/UIStudio | 23 | 2,743 |
| MarkView/Models/Cockpit | 89 | 15,579 |
| MarkView/Views/Cockpit | 29 | 5,822 |
| Swift total of the slice | 251 | 45,220 |
| tools/cockpit-temporal, Go files that are not tests | 19 | 2,152 |
| tools/cockpit-temporal, Go test files | 15 | 2,480 (55 test functions) |
| tools/tests/studio-python | 1 | 13 |

Related assets outside this slice: the 12 page runtime scripts `MarkView/Resources/Editor/js/markview-ui-studio-*.js` (3,364 lines) and the 2 Node preload files `markview-ui-studio-node.cjs` and `markview-ui-studio-node-cookies.cjs` (572 lines).
Hosted Swift tests: 43 test functions in `MarkViewHostedTests/UIStudio*.swift` and 109 in `MarkViewHostedTests/Cockpit*.swift`. Many are one function that calls a long list of checks: the UI Studio files hold 934 `check(` calls.

## 3. Port units
Globs are relative to `MarkView/`. "S/" means `Models/UIStudio/UIStudio`, "C/" means `Models/Cockpit/Cockpit`. Every file is in exactly one unit.

| Unit ID | Swift source | Swift lines | Go package or UI folder | Depends on | Class | Difficulty | Tests to port (functions) |
|---|---|---|---|---|---|---|---|
| STU-01 Models and stores | S/{Models, ScenarioModels, JSON, KeptModels, Store, Redaction, Validator, Reply, Work, History, Screens, Log, ProposalParsing, ProposalValidation, Coherence, Review, RuleApplication}.swift | 2,925 | `go/internal/studio/model`, `studio/store`, `studio/redact`, `studio/slog` | core files, versioned store, settings | MECHANICAL | M | 8: testScenarioStorageAndCompatibility, testRealtimeProposalModel, testBrowserProfileModel, testScreenBook, testSessionLog, testRedactionAndBridgeValidation, testUserRole, testEnvironmentReview |
| STU-02 Gateway, dev server, connection discovery | S/{Gateway, GatewayConnections, GatewayStreams, HTTPParser, HTTPParserHead, HTTPParserBody, Server, Connections, Connections+Discovery, Connections+Scan, RouteScanner}.swift | 2,362 | `studio/gateway`, `studio/devserver`, `studio/discover` | STU-01, `proc`, web app preview (Browser slice) | ADAPT | L | 6: testGatewayParser, testGatewayIntegration, testServerConnectionsModel, testDevelopmentServerLifecycle, testSecrets, testRouteScanner; plus the unchanged Node suite `tools/tests/ui-studio-node.test.js` on Windows |
| STU-03 Simulation engine and channels | S/{Simulator, Simulation, SimulatedData, Placeholders, AuthMock, Channels, ChannelValidator, ChannelConnection}.swift, S/ChannelHub*.swift, S/GraphQL*.swift | 3,669 | `studio/sim`, `studio/graphql`, `studio/channels` | STU-01 | MECHANICAL | L | 7: testAuthMock, testDocumentSimulation, testEnvelopes, testGraphQLModel, testRealtimeChannels, testSimulationAndLegacyStores, testElectronIPC |
| STU-04 Source changes, selection, data fix | S/{Changes, Selection, SourceResolution, Evidence, Tracking, FeatureWriter, Context, ContextParsing, ContextScenario, DataFix, DataFixApply, DataFixPrompt, Repair}.swift | 2,757 | `studio/changes`, `studio/selection`, `studio/evidence`, `studio/context`, `studio/datafix` | STU-01, STU-03, `proc`, git | ADAPT | L | 8: testChangeManager, testChangeTrackingModel, testSelectionModel, testEvidencePackageModel, testRepairPolicy, testDataFixModel, testContextPlanningModel, testReadsRealFeatureFiles |
| STU-05 Assistant preparation and prompts | S/{Agents, Preparation, PreparationPrompts, Prompts, RealtimePrompts, ConversationPrompts, EditPrompts, ContextBlock, EnvironmentMap, MapAssistant, MapParsing, MapPlanner, MapPrompts}.swift, S/EnvironmentMapper*.swift | 3,250 | `studio/prepare`, `studio/prompts`, `studio/envmap` | STU-01, STU-03, `AIOperation` of the AI slice | MECHANICAL | M | 4: testPreparationQueue, testConversationModel, testEnvironmentMap, testPromptRules |
| STU-06 Managed page and request path | S/{Bridge, Policy, MessageHandler, ElementPicker, KeptData, ExternalPage, Captures}.swift, S/RequestPath*.swift, S/Session+{Page, Navigation, SimulatedNavigation, Restore, Parts}.swift | 2,687 | `studio/page`, `studio/route`, page shim `go/assets/studio/bridge-shim.js` | STU-01 to STU-05, `BrowserDriver` (D11) | REDESIGN | L | 1 function that runs the whole page runtime: testUIStudioWebRuntime |
| STU-07 Session orchestration | S/Session.swift, S/Session+{Launch, Lifecycle, Environment, Events, Map, Records, Review, Scenarios, Screens, ServerConnections, Tracking}.swift, S/{ChangeFlow, ChangeFlow+Context, ChangeRun, Packages, Repairing, RepairingData}.swift, `tools/tests/studio-python/sitecustomize.py` | 3,426 | `studio/session` | STU-01 to STU-06, lifecycle feature store | ADAPT | L | 9: six in UIStudioSessionHostTests, three in UIStudioLifetimeHostTests |
| STU-08 UI Studio screens | `Views/UIStudio/*.swift` | 2,743 | `ui/src/studio` | STU-07 snapshots | REDESIGN | M | none in Swift; new component tests |
| CKP-01 Plan, run record, stores | C/{Plan, Plan+Blockers, PlanRequest, Controls, Approval, RunEvent, Run, RunStore, DraftStore, Results, ManagedState, DeliveryEvidence, AgentChoice, FailureResolution}.swift, C/Run+*.swift | 2,579 | `go/internal/cockpit/model`, `cockpit/store` | core files, versioned store, QA retention | MECHANICAL | M | 22: CockpitRunRecovery (1), PlanValidation (1), Continuation (3), ParallelSteps (12), ManagedFindings (5) |
| CKP-02 Policy, feasibility, recovery, verdict | C/{StepPolicy, StepAudit, StepMeter, StepBookkeeping, CompletionVerifier, EvidenceTokens, EnvironmentVerification, PauseHistory, ContinuationPlan, RecoveryRequest, Reliability, ReconciliationAndCompletion, RecoveryAndSubstitution, QAReview}.swift, C/{Feasibility, FeasibilityStepCheck}.swift, C/PauseHandoff*.swift, C/RecoveryPlanner*.swift | 3,899 | `cockpit/policy`, `cockpit/recovery`, `cockpit/verify` | CKP-01 | MECHANICAL | L | 22: Policy (1), ReadOnlyPolicy (1), UnattendedReliability files except StepPulse and Telemetry (20) |
| CKP-03 Execution engine | C/{Runtime, Child, HostBridge}.swift, C/Execution*.swift, all of `tools/cockpit-temporal` | 1,487 plus 2,152 Go | `cockpit/engine`, `cockpit/execution` | CKP-01, CKP-02 | REDESIGN | L | 10 Swift: HostBridge (1), Child (1), RuntimeIntegration (8); 55 Go tests to sort (section 8) |
| CKP-04 Agent attempts and delivery probes | C/{AgentRegistry, AttemptHooks, DelegateWatch, EndedStep, GroupAudit, StepPulse, QAAttempt, DeliveryProbe}.swift, C/AgentAttempt*.swift, C/ManagedRun*.swift | 1,819 | `cockpit/attempt`, `cockpit/delivery` | CKP-01, CKP-02, `proc`, Terminal slice, git and gh, QA, STU-04 (`RevisionProbe`) | ADAPT | L | 34: AgentRegistry (1), StepPulse (4), QAAttempt (2), ManagedRun (12), ManagedConvergence (6), ManagedDelivery (7), CIRepair (2) |
| CKP-05 Planner, supervisor, notices, telemetry | C/{Planning, PlanComposer, Supervisor, Autopilot, Notice, Notifier, Instruments, Telemetry, StepTelemetry, StepMeasurement}.swift, C/Conversation*.swift, C/PostVerification*.swift | 2,636 | `cockpit/planner`, `cockpit/supervisor`, `cockpit/notice`, `cockpit/telemetry` | CKP-01, CKP-02, `AIOperation` | MECHANICAL | M | 21: ConversationAutopilot (8), Conversation (10), PlanningParser (1), Instruments (1), Telemetry (1) |
| CKP-06 Session orchestration | C/Session*.swift | 3,159 | `cockpit/session` | CKP-01 to CKP-05, window host | ADAPT | L | end-to-end scenarios S5 to S27 of `tools/tests/cockpit-e2e` |
| CKP-07 Plan screen | `Views/Cockpit/`: CockpitPlanScreen*.swift, CockpitQAPlanView, CockpitComponents, CockpitMarkdownBlock, CockpitMarkdownView, CockpitView | 2,035 | `ui/src/cockpit/plan`, `ui/src/cockpit/shared` | CKP-06 snapshots | REDESIGN | M | Markdown parser cases from CKP-02's PlanAndParser test |
| CKP-08 Run screen | `Views/Cockpit/`: all other files (Run*, Step*, FlightPath, InstrumentPanel, LeverPanel, Autopilot, Delivery, PauseHandoffCard*, SupervisorConversation, Telemetry*) | 3,787 | `ui/src/cockpit/run` | CKP-06 snapshots, CKP-07 shared | REDESIGN | L | none in Swift; new component tests |

Order of work: {STU-01, CKP-01} first; then {STU-02, STU-03, STU-05, CKP-02, CKP-03, CKP-05} in parallel; then {STU-04, STU-06, CKP-04}; then {STU-07, CKP-06}; the four UI units can start on fixed JSON snapshots as soon as section 4 is frozen.

Lines by class (Swift): MECHANICAL 18,958; ADAPT 13,523; REDESIGN 12,739; REUSE 0; DEFER 0; DROP 0 as whole units. Inside CKP-03, `CockpitRuntime`, `CockpitChild` and `CockpitHostBridge` (529 lines) disappear if the in-process engine is accepted.

## 4. Public contracts to freeze (Go interface/type sketches)

### 4.1 What the window gives (replaces `StudioWindowServices`, UIStudioSession.swift:10, and `CockpitWindow`, CockpitSession.swift:10)
```go
type StudioHost interface {
    EditorBuffers(root string) map[string]string // project-relative path with "/" -> unsaved text
    RecordUsage(input, output int, cost float64)
    OpenFile(path string)
    FeatureStore() lifecycle.FeatureStore        // may be nil
    DidExportFeature(slug string)
}
type CockpitHost interface {
    Assistants() terminal.AssistantProvider
    Features() lifecycle.FeatureStore
    QA() qa.Model
    CockpitTabActive() bool; WindowFocused() bool
    ShowCockpit(); ShowQA(); ShowAgentConsole(); FocusWindow(); OpenFile(path string)
    HandOffDirectly(f cockpitmodel.FeatureContext)
}
```
### 4.2 Gateway and development server
```go
type GatewayRequest  struct { Variable, Method, Target string; Headers map[string]string; Body []byte } // lower-case names
type GatewayResponse struct { Status int; Headers map[string]string; Body []byte; DelayMs int; Hang bool }
type Gateway interface {
    Open(ctx context.Context, variables []string) (map[string]uint16, error) // variable -> port
    Ports() map[string]uint16
    ReleaseHeld()                                    // Reset: 503 to every held request
    AcceptStream(id uint64, protocol string)
    RefuseStream(id uint64, status int, text string)
    SendStream(id uint64, f ChannelFrame)
    Close()
}
type DevServer interface { Start(env []string) error; Output() string; ExitStatus() (int, bool); Stop(ctx context.Context) }
func LaunchEnvironment(base, overrides map[string]string, nodePreload string) (env map[string]string, removed, overridden []string)
```
### 4.3 Simulation, request path, page
```go
type Simulator interface { Handle(HTTPRequest) SimOutcome; Reset(); Activate(Scenario); Generation() int } // one owner goroutine
type RequestReply struct { Kind string; Response *SimResponse; AddHeaders map[string]string; Reason string } // respond | pass | dropped
type PageDriver interface {                          // implemented by STU-06 over BrowserDriver (D11)
    Load(ctx context.Context, url string, headers map[string]string) error
    Call(ctx context.Context, body string, args map[string]any) (json.RawMessage, error) // async function body, returns JSON
    InstallRuntime(source string) error              // for every new document of the main frame
    SetPolicy(PolicyRules); SetViewport(w, h int, scale float64); SetColorScheme(string)
    Cookies(ctx context.Context) ([]Cookie, error); SetCookie(Cookie) error; ClearData(ctx context.Context) error
    Screenshot(ctx context.Context, clip *Rect) ([]byte, error) // PNG
    Events() <-chan PageEvent // navigation, commit, load, fail, message, processGone
}
```
The slice that owns `BrowserDriver` must offer: script at document start, a page-to-host message with frame and origin, request interception at the request stage with the resource type, fulfil/fail/continue, cookies, clear storage, screenshot with a clip, device metrics, media emulation and permission denial.
### 4.4 Shared with other slices
```go
// studio/changes, also used by cockpit/attempt (CockpitAgentAttempt.swift:387)
func ComputeRevision(ctx context.Context, root string, buffers map[string]string) (Revision, WorkingSnapshot)
// cockpit/attempt, called by the AgentTools slice
type AgentRegistry interface {
    Gate(tool string, args map[string]any, caller Caller, env GateEnv) *Decision // nil: caller is no Cockpit step
    Report(root string, ticket uuid.UUID, p Progress) bool
    Complete(root string, ticket uuid.UUID, r HostResult) bool
    Ask(root string, ticket uuid.UUID, q Question) (string, bool)
    AskByCaller(caller Caller, q Question) (string, bool)
    Findings(root string, ticket uuid.UUID) (string, bool)
    CancelAllAndWait(reason string)
}
type Caller struct { PID uint32; Ancestors []uint32; StepJob string } // StepJob: section 5, row 14
// cockpit/store, used by QA retention
type QARunLinks interface { WithLock(root string, f func() error) error; LinkedRunIDsLocked(root string) (map[string]bool, error) }
```
### 4.5 Execution engine (the seam that hides Temporal)
```go
type Engine interface {
    Start(ctx context.Context, plan EnginePlan, host StepHost) (EngineRun, error)
}
type EngineRun interface {
    Approve(EngineStart) error          // fingerprint, step, kept members
    Control(cmd string) error           // pause | resume | retry | stop
    Replan(EngineRevision) error
    State() EngineState                 // same JSON fields as contract.go State
    Changed() <-chan struct{}           // replaces the 2 s poll
    Close()
}
type StepHost interface { RunStep(ctx context.Context, t StepTask) (StepResult, error) } // returns only after the result is saved
```
The Go types `Plan`, `Step`, `Start`, `Revision`, `Result`, `Entry`, `StepTask` and `State` in `tools/cockpit-temporal/contract.go` are reused as they are.
### 4.6 Events to the UI (D13 snapshots, each with `version`)
`studio:session`, `studio:log` (append only, ring of 2,000), `studio:requests` (400 kept), `studio:thread`, `studio:map`, `cockpit:session`, `cockpit:run` (whole record), `cockpit:drafts`, `cockpit:notice`.
Commands go the other way as typed calls, one per public method of `StudioSession` and `CockpitSession`.

## 5. macOS dependencies and the Windows replacement
Swift paths are under `MarkView/Models/` unless they start with `Views/`.

| # | Today (evidence) | Windows replacement |
|---|---|---|
| 1 | Network framework listeners and connections: UIStudio/UIStudioGateway.swift:181, 201-212 (IPv4 loopback only, no delay, port chosen by the system), UIStudioGatewayConnections.swift:16-59 | `net.Listen("tcp4", "127.0.0.1:0")` plus the ported parser. **Do not use `net/http.Server`**, see 6.1. One goroutine owns the state (the Swift type uses one serial queue, UIStudioGateway.swift:51-54); one reader goroutine per connection posts to it. Binding only loopback also avoids the firewall prompt. |
| 2 | `posix_spawn` of `/bin/sh -c 'cd "$1"...'` in a new process group: UIStudio/UIStudioServer.swift:66-95 | `proc.Start` with `cmd.exe /d /s /c "<command>"` through `SysProcAttr.CmdLine` (Go's own quoting breaks `cmd` rules), `Dir` instead of `cd`, no window. Put the process in a Job Object while it is suspended, or with the job-list start attribute, so no child escapes before it is assigned. |
| 3 | Tree kill: `killpg` SIGTERM, 3 s, SIGKILL (UIStudioServer.swift:138-145); the leader's exit also ends the group (:118-139, :202-210); `stopAllNow` at quit, 1.5 s (:183-200) | `TerminateJobObject`. A window-less Windows process has no reliable soft stop, so the first release ends the job at once; the grace remains on macOS and Linux. `KILL_ON_JOB_CLOSE` replaces `stopAllNow` and also covers a crash of MarkView, which Swift does not. |
| 4 | `PATH` from an interactive login shell (UIStudioServer.swift:304-319) with Homebrew folders (:313) | Windows: merge the machine and user `Path` from the registry with the process `PATH`; no shell start. Keep the login shell on macOS and Linux. |
| 5 | Protected and removed names compared by case: `protectedNames` (UIStudioServer.swift:267), prefixes in UIStudioRedaction.swift:202 | Windows names ignore case. Build the environment with an upper-case key map, add `PATHEXT`, `COMSPEC`, `SYSTEMROOT`, `TEMP`, `TMP`, `USERPROFILE`, `APPDATA`, `LOCALAPPDATA` to the protected set, and never drop `SYSTEMROOT`. |
| 6 | Preload path in `NODE_OPTIONS=--require "<path>"` (UIStudioServer.swift:297-299), file from the app bundle (UIStudioSession.swift:149) | Write the path with **forward slashes**. Measured with Node v22.24.0: inside the quotes `"/tmp/a\b\Users.js"` is read as `/tmp/abUsers.js`, and doubled backslashes are read correctly. The file and its neighbour `markview-ui-studio-node-cookies.cjs` must be real files, so extract both from the binary to `%LOCALAPPDATA%\MarkView\runtime\<hash>\`. |
| 7 | WKWebView with a private data store and a reply handler (UIStudioSession.swift:186-191) | A WebView2 instance of its own with a temporary profile. A 40-line shim defines `window.webkit.messageHandlers.markviewStudio.postMessage` as a function that returns a promise; `markview-ui-studio-core.js:38-41` then runs unchanged. The host answers by message id. |
| 8 | Content rule list: UIStudioPolicy.swift:12-37, compiled at :59 | CDP `Fetch.enable` for all URLs at the request stage. Evaluate the same ordered regular expressions in Go, and allow the resource type Image for any http(s) address (DEC-011). See risk 2 for sockets and workers. |
| 9 | User script at document start, main frame only (UIStudioSession+Page.swift:31-66); `callAsyncJavaScript` (:124-135) | `Page.addScriptToEvaluateOnNewDocument` with a first line that returns when `window.top !== window`; `Runtime.callFunctionOn` with `awaitPromise`. Keep the "answer or cancel, once" rule of `StudioPageCall` (UIStudioBridge.swift:22-77). |
| 10 | Navigation delegate and `loadSimulatedRequest` (UIStudioSession+Navigation.swift:5-120, UIStudioSession+SimulatedNavigation.swift:161-168) | Intercept documents with `Fetch.requestPaused`; it holds method and body. Answer simulated services with `Fetch.fulfillRequest`, so the cancel-and-reload dance is not needed. Each redirect is paused again, which keeps the limit of 5. |
| 11 | Cookies and storage: UIStudioKeptData.swift:23-92, UIStudioSession+Restore.swift:59-67 | `Storage.clearDataForOrigin`, `Network.clearBrowserCookies`, `Network.getAllCookies`, `Network.setCookie`. |
| 12 | Zoom by view bounds (`Views/UIStudio/UIStudioPreviewHost.swift`), theme by `NSAppearance` (UIStudioSession+Page.swift:114), snapshot (:171), CoreGraphics diff and PNG (UIStudioEvidence.swift:52-120) | `Emulation.setDeviceMetricsOverride` with scale; `Emulation.setEmulatedMedia`; `Page.captureScreenshot` with a clip; Go `image/png`. The diff formula ports one to one. A native web view covers HTML, so the shell must hide it while a stale preview, a comparison or a menu overlaps it. |
| 13 | `/usr/bin/git` (UIStudioChanges.swift:26) and `/usr/bin/diff` (:344) | Find `git` on `PATH`. Windows has no `diff`: use a Go unified diff that produces the same headers, or `git diff --no-index`. |
| 14 | The caller of a tool is matched by the shell in its parent chain (Cockpit/CockpitAgentRegistry.swift:100-104); surviving processes by the `sysctl` table every 2 s (CockpitDelegateWatch.swift:10-31, 86-103) | Give every step terminal its own named Job Object. `IsProcessInJob` for the pipe client's process id answers "which step", also when a parent has exited or its id was reused. Survivors come from the job's process id list. Keep pid plus start time in the record; read the time with `GetProcessTimes`. |
| 15 | Terminal watchdog process that holds the PTY (`tools/cockpit-temporal/cmd/terminal-watchdog/main.go:21-37`, CockpitAgentAttempt.swift:200-212) | Not needed on Windows: the job dies with MarkView. macOS and Linux keep it as a hidden subcommand of the one binary; `TIOCGETA` is a BSD constant and needs `TCGETS` on Linux. |
| 16 | `shellInForeground` (used in CockpitAgentAttempt.swift:242) reads the PTY's foreground group | Windows: the shell is in the foreground when the step's job has no process other than the shell and the console host. |
| 17 | Host socket in `/tmp/mvc-<uuid>` (CockpitHostBridge.swift:70-73) | Disappears with the in-process engine (direct call). |
| 18 | `flock` on `retention.lock` (CockpitResults.swift:35-38) and in `localserver/runtime.go:36,85` | `LockFileEx` on the same file. |
| 19 | POSIX modes 0700 and 0600 (CockpitRunStore.swift:16-20, UIStudioLog.swift:220) | Windows: inherit the user's access list in the project; restrict only `%LOCALAPPDATA%` folders. |
| 20 | User notifications (CockpitNotifier.swift:15-30) | Wails notifications with the run id and the project path as payload; no permission prompt on Windows. |
| 21 | `ProcessInfo.systemUptime` for the time limit (CockpitExecution+Steps.swift:51, 82) | See 6.9. |

**Temporal and PostgreSQL.** Swift starts four helper programs: `server` (one per project), `worker` (one per run), `control` (one process per request) and `terminal-watchdog` (one per step terminal). The server starts PostgreSQL 16 through `postgres-supervisor` (CockpitRuntime.swift:129-207). The Go code does not run on Windows today:
- `syscall.Stat_t` and `O_NOFOLLOW` in `activity.go:91,103`, `Flock` in `localserver/runtime.go:36`, and the terminal calls do not compile there.
- `PrivateDir` and `localtls.Generate` refuse any folder whose mode has group or other bits (`localserver/storage.go:20`, `localtls/tls.go:35`). Go reports such bits for Windows folders, so both would always fail.
- The build script packages Postgres.app for Apple Silicon only (`scripts/build-runtime.sh`).

There are three ways to link it into the Go app:

| Option | What changes | Judgement |
|---|---|---|
| A. In-process engine without Temporal (recommended) | Port `workflow.go`, `step_group.go`, `recovery.go`, `host_step.go` and `plan.go` (896 lines) to one goroutine with channels, behind `Engine`. | No PostgreSQL, no TLS files, no loopback ports, no helper processes. |
| B. Temporal server in the app process with SQLite | `temporal.NewServer` plus the SQLite plugin. `modernc.org/sqlite` is already an indirect dependency (`go.mod:211`), so it should need no cgo. | Temporal's guide marks embedded servers "Not for production use" and SQLite as a development store (docs.temporal.io/self-hosted-guide/embedded-server). It also opens 9 local ports (`localserver/config.go:18-46`). Keep as the fallback. |
| C. As today with Windows PostgreSQL files | Package `postgres.exe` and all helpers. | Largest download, most processes, virus scanner exposure. Assumption: PostgreSQL also refuses to run from an elevated account. |

Option A loses no durability, because the app never uses Temporal's history after a restart:
- Every start makes a new workflow id and queue (CockpitExecution+Start.swift:101-102); no code reads an old id back.
- A continued run is a new workflow that receives the earlier results from the JSON record (CockpitExecution+Start.swift:74-79, CockpitRuntime.swift:36-46).
- A step is never retried by Temporal (`workflow.go:97-100`, one attempt), and a lost worker means "interrupted".
- A step's result is saved in `.dde/cockpit/runs` before the workflow hears it (CockpitExecution+Record.swift:36-55).

## 6. Behaviour that is easy to break
Paths as in section 5.

### 6.1 Gateway HTTP rules (why not `net/http.Server`)
The parser refuses in a fixed order with fixed codes and texts, and the tests check them (UIStudioHTTPParser*.swift).
- Limits: target 8 KiB (414), 100 fields and 64 KiB head (431), body 5 MiB (413), method 32 bytes, chunk line 4,096 bytes.
- 400 for both Content-Length and Transfer-Encoding, for folded lines, and for a target that does not start with "/"; 501 for a coding other than one `chunked`; 505 for a version other than 1.x. Go's server handles several of these silently or with other codes, and it changes the case of header names.
- Header names become lower case, repeated values are joined with ", ". Bytes that are not UTF-8 are read as Latin-1. A zero-length body is nil.
- The guards run on the head **before** the body arrives: `sec-fetch-site` or `origin` present gives 403, a wrong `Host` gives 421 (UIStudioGatewayConnections.swift:77-113).
- One request per connection. At most 64 connections; an extra one is closed without an answer. The whole request must arrive in 30 s (408). Delay is capped at 120,000 ms.
- A client that half-closes together with its request still gets the answer (:72-73). A client that leaves later is dropped.
- Responses: status outside 200 to 599 becomes 500; 204 and 304 carry no length; hop-by-hop headers and values with control characters are dropped; `connection: close` and `x-markview-simulation: 1` are added. There is no `Date` header.

### 6.2 WebSocket, Socket.IO, Phoenix, GraphQL
- WebSocket: version 13 only (426 with the header otherwise). Client frames must be masked (1002). Frame and message limit 1,048,576 bytes (1009). Text that is not UTF-8 gives 1007. A close code of 1005 or 1006 is echoed as 1000. Close reason is cut at 123 bytes (UIStudioGatewayStreams.swift).
- The hub has its own, smaller message limit of 1,000,000 bytes, 64 connections, 200 waiting IPC listeners, 20,000 messages per connection, a shortest repeat of 250 ms (UIStudioChannelHub.swift:11-19).
- Bytes that arrive before `AcceptStream` are kept and replayed once without starting a second read (UIStudioGatewayStreams.swift:285-290).
- Engine.IO v4: ping "2" every 25,000 ms, polling packets joined with U+001E, a second waiting GET releases the first with "6". An emit with an acknowledgement id always gets a "43" answer, empty if no rule matches.
- Phoenix: a five-element array switches the connection to array answers for good. A push with a ref always gets `phx_reply` ok. `access_token` is never logged.
- GraphQL over WebSocket: the protocol `graphql-transport-ws` is preferred to the old `graphql-ws`. Parser limits: 100,000 characters, depth 40, 50,000 tokens.

### 6.3 JSON values
- `StudioJSON` keeps whole numbers below 2^53 as integers when written, so an id 7 never becomes 7.0. Ids 7, "7" and 7.0 are the same record (UIStudioJSON.swift:48-140). In Go use an own value type, not `map[string]any` with float64.
- `.text` is compact with sorted keys and unescaped slashes, and it is hashed. Go escapes `<`, `>`, `&`, U+2028 and U+2029 by default: turn HTML escaping off and undo the last two.
- Swift omits a nil optional but requires every other key. Go must use pointers with `omitempty` for optionals, and must write `[]`, never `null`, for empty lists. A `null` list makes the Swift app call the whole run file corrupt.
- `CockpitControls` writes `allowDelegation` and `parallelSteps` only when true, and still reads old text limits such as "1h30m" (CockpitControls.swift:49-140).

### 6.4 Identifiers, dates, file names
- Swift's `uuidString` is **upper case**. Run and result files are named `<UUID>.json` with it (CockpitRunStore.swift:12), and `stepID` is compared as text in many places. Go's usual UUID text is lower case. One helper must print upper case.
- Workflow ids and socket names are lower case; they are not stored.
- Runs and results store dates as seconds since 2001-01-01 (a JSON number); drafts and all UI Studio files use ISO 8601 with whole seconds (CockpitRunStore.swift:10, CockpitDraftStore.swift:40, UIStudioStore.swift:45-56).
- Capture ids are `cap-<ISO time without colons>-<4 hex>` and are valid Windows names. A feature slug or scenario id such as `con` or `nul` is not: add a reserved-name rule for writing.

### 6.5 Change and undo of source files on Windows
This is the largest correctness risk of UI Studio.
- **False conflicts.** `startHash` compares the working file with `git show HEAD:<path>` (UIStudioChanges.swift:46-56). With `core.autocrlf=true`, the usual Git for Windows setting, a clean file has CRLF and the blob has LF, so every clean file would be refused as "Changed while the assistant worked". Use `git cat-file --filters HEAD:<path>`, which applies the same conversion as a checkout.
- **Search text not found.** The assistant returns LF; the file may have CRLF. The match is exact and must occur once (:241-256). Detect the file's dominant line ending, match on an LF copy, and write back with the original ending. A new file takes the ending that Git attributes ask for, else LF.
- Prompts, `snippet` and `lineHash` should use the LF view. Swift trims only spaces for `lineHash`, so a CR would change the hash.
- `validatedURL` (:180-196) knows only "/" paths. On Windows also refuse: back slashes that hide "..", drive letters, `\\` and `\\?\` roots, ":" (alternate streams), trailing dots and spaces, reserved names, and 8.3 names such as `GIT~1`. Compare `protectedFolders` without case. Open files through `os.Root`, so a junction cannot lead outside.
- `write` puts files back when a later one fails. Replacing a file can fail while an editor, a scanner or the dev server holds it: retry for about 2 s before the roll-back, and report which file is locked.
- Undo runs `git merge-file` on three temporary files; its exit status is the number of conflicts (:312-326). Feed it LF text and restore the ending.

### 6.6 Swift text rules that Go does not share
- In Swift, "\r\n" is one `Character`. `split(separator: "\n")` therefore does **not** split CRLF text: CockpitDeliveryProbe.swift:24 and :108, UIStudioDataFix.swift:71, and the line count in UIStudioSourceResolution.swift. Go must split on LF and trim CR; the result is better, not equal.
- `count` and `prefix(n)` count grapheme clusters (4,000 for log text, 300 for run events, 6,000 for a conversation message). Decide once: use a grapheme helper for stored text, bytes or runes elsewhere.
- Output of the server is decoded piece by piece (UIStudioServer.swift:107), so a split UTF-8 character is damaged today. In Go keep the incomplete tail.
- Sorted lists use `localizedStandardCompare` (UIStudioSimulatedData.swift:49): "item 2" before "item 10", case and accents folded. Use one natural-order comparer with golden cases.
- `candidates.max` returns the first of equal rules (UIStudioSimulator.swift:54). Keep the order of the rule list for ties.
- Regular expressions: Go has no look-behind. `(?<==)` in `redactGlued` (UIStudioLog.swift) must become a manual scan.

### 6.7 Times of UI Studio
Provisional answer 8 s; late rules 3 s; address wait 180 s; first load 180 s, later loads 45 s; install 600 s; expected state 45 s; clock file settling 300 ms; server log refresh 250 ms; preparation 90 s, ahead of a page 240 s, queue wait 120 s, 2 attempts, 2 at a time, 40 contracts; edit call 900 s; data fix 600 s; map inventory 420 s and refill 240 s.
- A new `generation` drops every late answer. Text typed into the page always wins over an automatic reload (UIStudioRequestPath+Preparation.swift:206-222, 275-291).
- An address that differs only by its fragment needs `about:blank` first (UIStudioSession+Page.swift:88-101). Chromium behaves the same way.
- The clock file must be replaced atomically. The preload polls it every 250 ms and keeps the last good value.
- Servers built with webpack or Rspack keep the real clock (UIStudioServer.swift:221-262).
- `TZ` is set for the server (UIStudioSession+ServerConnections.swift:70). Node accepts names such as `America/Chicago` on Windows. Assumption: programs that use the Microsoft C runtime, for example Python, misread them, so set `TZ` only for Node servers on Windows.
- Shell syntax in commands: `cd web && npm run dev` works in `cmd`; `PORT=3000 npm run dev` does not. Parse leading `NAME=value` words into the environment. The file `.markview/preview.json` is shared with macOS users, so it must not need a Windows variant.

### 6.8 Cockpit engine rules
- Commands act at step boundaries, except that pause and stop cancel a running step. A paused step becomes "interrupted", and an interrupted workflow accepts **only** stop (`host_step.go`). Going on means a new start with the saved results.
- The engine waits until the cancelled step has really ended before it moves on (`WaitForCancellation`).
- The Temporal selector looks at step results first, then controls, then revisions. A Go `select` picks at random among ready channels. The port must check in that order explicitly.
- A failed step that is not a prerequisite is recorded and the run goes on. A failed prerequisite gets at most 3 distinct recovery assignments; a remedy is never repeated. The last step follows the final verification rules.
- A group is 2 or 3 adjacent steps with the same label, without recovery or QA scenario, and never the last step (`plan.go`, CockpitPlan.swift:328-340). Results are recorded in plan order. Retry runs only the failed members.
- A pending revision is dropped when it would skip a failed prerequisite, or when it starts after a step that just failed.
- The step result is saved before the engine hears it. If the save fails, the run is interrupted and no later step starts.
- The five `GetVersion` rules exist only to replay old histories. The in-process engine always uses the newest behaviour.
- Plan fingerprint: SHA-256 of the plan encoded with sorted keys and unescaped slashes (CockpitRuntime.swift:24-26). It is stored in `pendingRevision.fingerprint` of a run. A Go program that continues a Swift run must recompute it instead of comparing across programs. Assumption: Swift's key order equals byte order for these ASCII keys; a golden file settles it.

### 6.9 Cockpit clocks and watchdogs
- Pulse check every 20 s: 3 minutes without any call and without output restarts an agent that never began; 20 minutes without a call when the screen still prints; a reminder is typed after 20 minutes without a call; interruption 20 minutes after the reminder; two checks in a row with the shell in the foreground end the attempt (CockpitStepPulse.swift, CockpitNotice.swift:7-17).
- Silence notice every 60 s. Both jobs run while the window is hidden (`pausesWhenHidden: false`).
- A question that waits for the person counts as a sign of life and stops the run's clock.
- The time limit counts awake time only (`systemUptime` stops during sleep). Assumption: Go's monotonic clock includes sleep on Windows, so read `QueryUnbiasedInterruptTime` for the limit. The pulse uses wall time; after a wake-up give each step a fresh 20 s check before it is judged, or every sleeping laptop interrupts its run.
- Registry limits: progress 16,000 bytes, 100 entries per list, pass number 1 to 1,000; completion detail 32,000 bytes, build 2,000 bytes; 50 kept refusals.
- Supervisor: 25 questions per step, 90 s per answer; conversation answer 180 s; autopilot 2 decisions per step, 20 per run, 2 asks per pause, 180 s settling. Automatic retry of a clean interruption: 1.
- Record caps: 1,000 events of 300 characters, 200 exchanges, 50 notes, 200 messages.

### 6.10 Git worktrees on Windows
- The app does not create or remove worktrees: a search for `worktree add` and `worktree remove` in `MarkView/` finds nothing. Agents and people do. The app reads `git worktree list --porcelain` and picks the approved path, then the one on the feature branch, then the project (CockpitDeliveryProbe.swift:49-68).
- Git prints `C:/x/y`, the app stores `C:\x\y`. Compare through one canonical function that also handles drive letter case, junctions and 8.3 names. The same function decides whether the agent terminal is in the project (CockpitAgentAttempt.swift:88).
- Paths over 260 characters: run Git with `-c core.longpaths=true`. Tools inside the agent's shell still need the system setting, so the feasibility check should warn when the worktree path is longer than about 120 characters.
- A folder cannot be deleted while a terminal has it as its current folder. The step's job must have ended before anything asks an agent to remove a worktree.
- `git status` and `git show` take locks and can meet another Git process: use `GIT_OPTIONAL_LOCKS=0` for the read-only probes.

## 7. Persistent formats and protocols touched
| Path (project relative) | Content | Version and notes |
|---|---|---|
| `.markview/studio/environment.json` | rules, entities, seed, channels, connections, kept browser data | `schemaVersion` 1, no envelope, committed; pretty, sorted keys, unescaped slashes |
| `.markview/studio/screens.json`, `screens-<folder>.json` | screen book | `version` 1 |
| `.markview/studio/scenarios/<id>.json`, `packages/<id>.json` | scenarios, feature packages | plain JSON; id is lower case, 60 characters |
| `.dde/studio/history.json`, `captures.json`, `active-scenario.json` | session data | envelope `{schema: 1, updatedAt, data}` |
| `.dde/studio/captures/*.png`, `selection/*.png`, `attachments/*.png` | pictures | `.dde/studio/.gitignore` ignores everything |
| `.dde/studio/session.log`, `.1` | one entry per line, local time with milliseconds | rotates at 2 MiB |
| `.dde/cockpit/runs/<UUID>.json` | whole run record | envelope, dates as reference seconds |
| `.dde/cockpit/drafts/<slug>.json` | feature drafts | envelope, ISO dates |
| `.dde/cockpit/results/<UUID>.json` | results linked to QA runs | envelope, under `.dde/cockpit/retention.lock` |
| `.dde/cockpit/temporal/` | PostgreSQL data and password of the Swift app | the Go app never reads or deletes it |

Settings: `uiStudioInspectorWidth`, `uiStudioSelectionExpanded` (window), `cockpit.plannerAgent.<project>`, `cockpit.plannerModel.<project>`.
Protocols: page message kinds `request`, `event`, `channel` with `session` and `generation` (UIStudioBridge.swift); agent tools `markview_cockpit_report_progress`, `_complete_step`, `_ask`, `_findings`; `NODE_OPTIONS`, `MARKVIEW_STUDIO_CLOCK`, `MARKVIEW_STUDIO_ORIGINAL_TZ`.
Two programs on one project: the "one unfinished run" rule lives in memory (CockpitDraftStore.swift:83-121), and loading a running record marks it interrupted. The Go app should hold a lock file `.dde/cockpit/engine.lock` during a run; the Swift app will not see it.

## 8. Test plan
**Port one to one (no window, no process):** STU-01, STU-03, STU-05, CKP-01, CKP-02 and CKP-05 tests, plus testGatewayParser, the selection, data fix, repair and context tests. Turn each `check(` line into a named subtest.

**Need a fake:** a scripted assistant (the Swift fixture is `UIStudioAssistantFixture.swift`); a fake terminal with a clock for StepPulse and AgentRegistry; a fake `gh` for delivery probes; a fake `Engine` for CKP-06. Use `testing/synctest` for all timers.

**Go Temporal tests (55 functions):** keep the workflow, group, recovery, remedy, final and revision tests as the specification of the new engine by giving them a small harness with the same steps. Drop `workflow_legacy_test.go` (3) and the `localserver`, `localtls` and `cmd/control` tests (10) with option A. The 5 activity tests become tests of the direct host call and its cancellation.

**Golden files made by the Swift app (one export command on a Mac, run once):**
1. `CockpitPlan` encodings with their fingerprints: minimal, managed, grouped, non-ASCII.
2. Full run, draft and result files, including an old run without envelope.
3. `StudioJSON.text`, scenario contract fingerprints, `localizedStandardCompare` pairs.
4. Every prompt of STU-05 and CKP-05 for fixed inputs, compared as text.
5. Round trip: Go reads and rewrites a Swift file, and the Swift app loads it without a notice.

**Page runtime:** run the shim and the 12 scripts in WebView2 against a loopback page, with the checks of `UIStudioWebHarness.swift` and the `UIStudio*Checks.swift` files. The Node suite runs unchanged on Windows.

**New Windows-only tests:**
- CRLF repository with `core.autocrlf=true`: plan, write, undo, no false conflict.
- Dev server that starts grandchildren and a detached child: nothing is left after Stop, after its shell exits, and after MarkView is killed.
- Preload under a user folder with spaces and non-ASCII letters.
- Refused paths from 6.5, a junction that leads outside, a file held open by another process.
- A tool call from a grandchild whose parent has exited is still matched to its step.
- Worktree path of 300 characters; a worktree on another drive.
- Sleep and resume during a step.

**End to end:** scenarios S5 to S18 and S20, S21, S25, S26 of `tools/tests/cockpit-e2e` with `fake-claude.py`; the probe library `e2eprobe.m` is macOS only and is replaced by browser automation of the shell. `sitecustomize.py` (13 lines) stays as a test helper for Python servers.

## 9. Risks and open questions (ranked)
1. **Source edits on CRLF repositories** (6.5). Without the fix, nearly every UI Studio change on Windows ends as a conflict. Experiment: the first Windows-only test above; it needs only STU-04 and Git.
2. **Request policy in WebView2.** Swift blocks every load by rule. Assumption: CDP `Fetch` does not pause WebSocket handshakes, and shared or service workers are separate targets. The page runtime already replaces `WebSocket`, but a worker could bypass it. Experiment: a page that opens a socket, a worker and a service worker to a second loopback port; count what arrives. Fallback: a loopback proxy given to that browser instance that refuses hosts outside the policy.
3. **Replacing Temporal.** The behaviour is defined by 740 lines in three files with many version rules. Experiment: run the 37 workflow and group tests (without the legacy file) on both engines and compare the sequence of states. The owner should confirm the choice, because it removes a component that the project chose on purpose.
4. **Agent terminals on ConPTY.** Paste of a long assignment, "shell in the foreground" and process counting depend on the Terminal slice. Experiment: one real agent CLI in a job, with the prompt of a managed step, 20 runs.
5. **Native view over HTML.** Menus, the comparison overlay and the stale preview would be hidden behind the page. Experiment: a Wails window with a second WebView2 at 50 percent scale and a menu above it.
6. **Virus scanners and locked files** when a run file is replaced about once per event. Experiment: 10,000 atomic replacements with a reader in a loop; measure failures and choose the retry time.
7. **Engine differences.** The runtime reports the engine from the user agent (`markview-ui-studio-api.js:50`), so a Chromium page would be called "WebKit 537.36", and Swift writes "macOS" as the system (UIStudioCaptures.swift:44). Go should overwrite both. Captures of the two systems then count as not comparable, which is correct. The error filter also looks for the text "Script error. WebKit hides" (UIStudioDataFix.swift:50), which the page script writes: change both or neither.
8. **Node versions and tools.** `NODE_OPTIONS` also reaches npm, Electron and Bun. The quoting was measured on one Linux version only. Experiment: Node 18, 20, 22 and 24 on Windows.
9. Open question: should the first Windows release offer Git Bash for commands with POSIX syntax when it is installed? Recommendation: no, `cmd` plus the `NAME=value` rule; report a clear error otherwise.
10. Open question: may a user continue on Windows a run that began on a Mac? The record holds absolute paths (`worktreePath`, `delegates`). Recommendation: open it read only and offer a new start.

## 10. Objections to D1-D13
- **D7:** a plain Job Object is right for the dev server, but a soft stop is lost. Accept this for the first release and say so in the server log.
- **D8:** the Cockpit needs no private socket with option A. Pipes remain necessary for the agent tool server.
- **D11:** `BrowserDriver` must include the operations of 4.3 (interception with resource type, fulfil, device scale, media emulation). If it is planned only for navigation and screenshots, STU-06 is blocked. The page must not be an iframe of the shell: script injection, cookies and interception need a separate instance.
- **D12:** byte compatibility holds for the formats in section 7, except `.dde/cockpit/temporal/`, which only the Swift app uses, and run fingerprints, which are recomputed.
- **New decision requested (D14):** replace Temporal and PostgreSQL by an in-process engine behind the `Engine` interface of 4.5; Temporal with SQLite is the fallback. The existing Go files are otherwise not usable on Windows.
- No objection to D1 to D6, D9, D10 and D13.
