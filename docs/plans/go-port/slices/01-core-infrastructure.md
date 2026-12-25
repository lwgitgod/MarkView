# 01 Core infrastructure

Path shorthand used below: `C/` = `Packages/MarkViewCore/Sources/MarkViewCore/`, `CT/` = `Packages/MarkViewCore/Tests/MarkViewCoreTests/`, `S/` = `MarkView/Models/Shared/`, `T/` = `MarkView/Models/Terminal/`, `V/` = `MarkView/Views/`, `H/` = `MarkViewHostedTests/`. Go paths are relative to `go/`.

## 1. What it does

This slice is the floor under every other slice. The person sees it only indirectly:
- Assistants, `git`, `gh` and helpers start, stream output, stop on cancel or timeout, and leave no stray processes after a timeout.
- A save never leaves half a file. A damaged file is copied aside, and a file from a newer MarkView is never overwritten.
- Settings survive a restart; panels follow file changes made by other programs; background polling stops while the window is hidden.
- Terminals run the person's own shell, keep long pastes complete, make paths and addresses clickable, and open web pages in MarkView.
- Project search covers file names, text, PDF, Word and names inside archives.
- A command proposed for a server is run at once, shown for approval, or refused.
- Agents reach the app through a local socket that other users cannot open.
- Presentation rules, the assistant question inbox, dictation language choice and prompts are pure values that live here too.

## 2. Size (measured with `wc -l`)

| Folder | Files | Lines |
|---|---|---|
| `C/` (only the files this slice owns) | 53 | 6,040 |
| `S/` | 20 | 3,490 |
| `T/` | 13 | 1,464 |
| `V/Terminal/` | 1 | 491 |
| `V/Shared/` | 6 | 206 |
| **Total** | **93** | **11,691** |

Use outside `S/` and `T/`, counted by grep in `MarkView/`: `AtomicFile.` 101 lines in 68 files; `Settings.standard` or `Settings(` 122 lines in 56 files; `TaskBag(` 57 files; `Subprocess.run/runBlocking/start` 33 calls in 24 files; `SchemaVersionedStore<` 20 files; `FrontMatter.split` 20 files; `SideBySide.` 19 files; `UserPrompts` 18 files; `PrivateSocket.` 4 files; `ProjectChangeMonitor(` 4 files; `CommandPolicy.` 7 files.

## 3. Port units

Lines are Swift source lines without tests. Several units are below 1,500 lines on purpose: they are small in Swift and hard on Windows.

| Unit ID | Swift source | Swift lines | Go package or UI folder | Depends on | Class | Difficulty | Tests to port (test functions) |
|---|---|---|---|---|---|---|---|
| CORE-01 Processes | `C/Subprocess`, `SubprocessChild`, `SubprocessSpawn`, `AgentProcesses`, `PausableDeadline`, `LoginScript` | 999 | `internal/proc`, `internal/proc/winlaunch` (also used by CORE-08), `internal/loginflow` | none (the extra PATH is injected) | REDESIGN | L | `SubprocessProcessGroupTests` (13), `SubprocessStartTests` (15), `MarkViewCoreTests` (5 of 6), `CoreInfrastructureTests` (2, one is for CORE-02), `AgentProcessesTests` (1), `LoginScriptTests` (1); the deadline is covered inside `AssistantInboxTests` |
| CORE-02 Files and JSON | `C/CoreFiles`, `StoredJSON`, `AnyCodable`, `S/SchemaVersionedStore`, `FrontMatter`, `FrontMatterFile` | 1,274 | `internal/fsx`, `internal/paths`, `internal/appdirs`, `internal/swiftjson`, `internal/jsonstore`, `internal/frontmatter` | CORE-03 `applog` (interface only) | ADAPT | L | `MarkViewCoreTests+AtomicFileWrite` (6), `+AtomicFileCreateAppend` (8), `+ProjectPaths` (5), `StoredJSONTests` (9), `H/StorageSecurityHostTests` (1). Front matter has no test of its own: write one |
| CORE-03 Settings, log, scheduling | `C/Settings`, `SettingsKeys`, `AppLog`, `PollingScheduler`, `TaskBag`, `FeatureJobs`, `OrderedWork`, `SideBySide` | 837 | `internal/settings`, `internal/applog`, `internal/sched` | CORE-02 `fsx`, `appdirs` | ADAPT | M | `SettingsTests` (8), `SettingsKeyTableTests` (1, with `SettingsKeyTable` and `SettingsKeyTableRows`), `PollingSchedulerTests` (10), `FeatureJobsTests` (3), `OrderedWorkTests` (3), `SideBySideTests` (7), the log test in `MarkViewCoreTests` (1) |
| CORE-04 Local IPC, watcher, open requests | `C/PrivateSocket`, `FinderOpenRequests`, `S/ProjectChangeMonitor` | 338 | `internal/ipc`, `internal/watch`, `internal/openreq` | CORE-02 | REDESIGN | L | `PrivateSocketTests` (1), `FinderOpenRequestsTests` (3), `H/ProjectChangeScannerHostTests` (1, the monitor part) |
| CORE-05 Workspace files | `C/FileInfo`, `FileTransfer`, `BackgroundFileScans`, `ImageSiblings`, `S/ArchiveSupport`, `FileType`, `ImageAttachments`, `LinkedFolderStore`, `LinkedFolders`, `ProjectNaming`, `ProjectProviding`, `UserPrompts`, `WikiLinkResolver` | 1,309 | `internal/wsfiles`, `internal/filetype`, `internal/archive`, `internal/linked`, `internal/naming`, `internal/project` (interfaces), `internal/textcmp` | CORE-02, CORE-03 | ADAPT | M | `FileInfoTests` (1), `BackgroundFileScansTests` (9), `ImageSiblingsTests` (1), `ListSelectionTests` (its file transfer part), `H/ImageAttachmentHostTests` (1), `H/NewProjectDraftChecks` (17 naming checks), `H/FileBrowserRulesHostTests` (1, shared with slice 04) |
| CORE-06 SQLite, index, search | `C/SQLiteSchema`, `S/SemanticDatabase`, `SemanticSchema`, `SemanticSchema+DocumentTables`, `SemanticSchema+StructureTables`, `SemanticRecords`, `ProjectSearch` | 1,813 | `internal/sqlitex`, `internal/semdb`, `internal/search`, `internal/doctext` | CORE-02, CORE-05 (`archive`, `linked`, `textcmp`) | ADAPT | L | `SQLiteSchemaTests` (9), `H/SemanticDatabaseHostTests` (1, with `SemanticDatabaseMigrationChecks`, `FileChecks`, `IndexerChecks`), `H/ProjectIndexHostTests` (4) |
| CORE-07 Command policy | `C/CommandPolicy`, `CommandSplitter`, `CommandRules`, `CommandRules+Cloud`, `+Data`, `+Services`, `+System` | 576 | `internal/cmdpolicy` with `posix`, `powershell` and `cmd` dialects | none | ADAPT (the two Windows dialects are new code) | M | `CommandPolicyTests` (1 function; table of 60 read, 63 ask and 19 blocked commands) |
| CORE-08 Terminal backend | `C/PTYWriter`, `C/TypedLine`, `T/*.swift` (13 files) | 1,604 | `internal/ptyx`, `internal/term`, `internal/term/openbridge` | CORE-01, CORE-03, CORE-04, slice 05 (assistant providers, questions, dictation) | REDESIGN | L | `PTYWriterTests` (1), `H/TerminalLinkHostTests` (4), `H/TerminalLayoutHostTests` (1), `H/EditorTerminalHostTests` (5), `H/JSCallTerminalChecks`, `H/WebPreviewTerminalChecks`, the typed line part of `AssistantInboxTests` |
| CORE-09 Terminal panel and page host | `V/Terminal/TerminalView`, `V/Shared/*` (6), `C/WebHost`, `C/JS` | 968 | `ui/src/terminal`, `ui/src/kit` (see note 1), `internal/pagehost` | CORE-08, SHELL-03 | REDESIGN | M | `JSCallTests` (11) become envelope tests, `WebPrimitiveTests` (1), `WebHostIntegrationTests` (1, rewritten) |
| CORE-10 Pure values | `C/AssistantInbox`, `AssistantQuestion`, `AutoAnalysisScheduler`, `BrowserElementPick`, `ConflictPrompt`, `DeploymentPrompt`, `DictationInsertion`, `DictationLanguage`, `FeatureReviewGate`, `ListSelection`, `PresentationDeckAnswer`, `PresentationModels`, `PresentationSources`, `PresentationTopics`, `RecordingLevel`, `TabClosing` | 1,609 | `internal/inbox`, `internal/analysissched`, `internal/prompts`, `internal/dictation`, `internal/presentation`, `ui/src/lib` (`listSelection.ts`, `dictationInsertion.ts`) | CORE-02 `paths`, `internal/textcmp` | MECHANICAL | S | `AssistantInboxTests` (17), `AutoAnalysisSchedulerTests` (7), `BrowserElementPickTests` (1), `ConflictPromptTests` (1), `DeploymentPromptTests` (3), `DictationInsertionTests` (1), `DictationLanguageTests` (1), `FeatureReviewGateTests` (1), `ListSelectionTests` (1), `PresentationModelTests` (11), `PresentationSourcesTests` (9), `RecordingLevelTests` (2), `TabClosingTests` (1) |
| CORE-11 No agent | `S/SemanticModels`, `C/NotificationObservers`, `C/StreamedText` | 364 | none | none | DROP | S | none |

Notes:
1. Slice 04 also claims `V/Shared/*` (206 lines) in SHELL-03. Let SHELL-03 implement those six files and take them out of CORE-09, which then has 762 lines. Until the coordinator decides, the lines are counted twice across the two documents.
2. `S/SemanticModels.swift` (326 lines) is dead: none of its types is referenced by another Swift file. `Transition` and `Diagnostic` match elsewhere only as other things.
3. `CT/RepositoryHygieneTests.swift` checks the Swift repository layout. Drop it.
4. Order: CORE-02 and CORE-03 first (freeze section 4 as compiling stubs on day one), then 01, 04, 05, 07 and 10 in parallel, then 06 and 08, then 09.

Lines by Class: REDESIGN 3,909 (01, 04, 08, 09); ADAPT 5,809 (02, 03, 05, 06, 07); MECHANICAL 1,609 (10); DROP 364 (11).

## 4. Public contracts to freeze

A shortened form of the central types below was checked with `go vet` (Go 1.27.5) for `linux` and `windows`. The `winlaunch` attribute calls were compiled for Windows against `golang.org/x/sys` v0.51.0. Nothing here has been run on Windows.

### 4.1 `internal/proc` (replaces `Subprocess`)

```go
type Routing uint8
const ( Capture Routing = iota; Discard; ToFile; MergeWithStdout ) // MergeWithStdout: stderr only

type Spec struct {
    Executable          string            // name or path; resolved by Resolve
    Args                []string
    RawCommandLine      string            // Windows only: the tail after argv[0], for cmd.exe. Args must be empty.
    Dir                 string
    Env                 map[string]string // merged over the inherited environment
    RemoveEnv           []string          // applied after the merge
    Stdin               []byte            // written, then closed; nil means the null device
    KeepInputOpen       bool              // Start only
    Timeout             time.Duration     // <= 0: no limit. NewSpec sets 30 s
    MaxOutputBytes      int64             // Run only, per stream. NewSpec sets 4 MiB; Unbounded = math.MaxInt64; floor 1,024
    Stdout, Stderr      Routing
    StdoutFile          *os.File          // for ToFile; the caller keeps ownership
    StderrFile          *os.File
    TerminationGrace    time.Duration     // NewSpec sets 500 ms
    TerminateOnOverflow bool
    KillWithParent      bool              // NEW: the tree dies if MarkView crashes (agents, dev servers)
}
func NewSpec(executable string, args ...string) Spec

type Result struct {
    ExitCode            int32  // -1 on timeout, cancel before start or launch failure; 127 when not found
    Stdout, Stderr      string // valid UTF-8, bad bytes replaced
    TimedOut, Truncated bool
    Duration            time.Duration
}
func (r Result) Succeeded() bool // !TimedOut && ExitCode == 0

type Exit struct { Status int32; Signaled, TimedOut bool; Duration time.Duration }
type LaunchError struct { Message string; Err error } // Message is shown to the person

type Handlers struct {               // called one at a time, in order; all output comes before Exit
    Stdout, Stderr func([]byte)      // the slice is only valid during the call
    Exit           func(*Child, Exit)
}
type Runner interface {              // inject it; tests use proctest.Fake
    Run(ctx context.Context, s Spec) Result // blocks; ctx cancel ends the tree. Covers run and runBlocking.
    Start(s Spec, h Handlers) (*Child, error)
    Resolve(name string, dirs []string) (path string, ok bool) // nil dirs = SearchPath()
    SearchPath() []string
}
func (c *Child) PID() int
func (c *Child) Running() bool
func (c *Child) ExitState() (Exit, bool)
func (c *Child) Write(p []byte) (int, error) // blocks; an error after CloseInput or exit, never a panic
func (c *Child) CloseInput() error           // idempotent
func (c *Child) Terminate(grace time.Duration) // 0 = the spec's grace; only the first call sets the timer
func (c *Child) Kill()
func (c *Child) PauseTimeout(); func (c *Child) ResumeTimeout() // pauses nest
func (c *Child) Wait(ctx context.Context) (Exit, error)         // returns after the Exit handler has run
func (c *Child) Descendants() ([]int, error)                    // Windows: job process list; Unix: process group

// Shell runs a command LINE. Every "/bin/sh -c" and "/bin/zsh -lc" call goes through it (section 5.2).
type Shell struct { Kind ShellKind; Path string } // ShellPosix, ShellPowerShell, ShellCmd
func ProjectShell(override string) (Shell, error) // for commands stored in a project
func (s Shell) Spec(line string) (Spec, error)    // sets UTF-8 output and quoting for the shell

// Live registry of agent processes; TerminateAll blocks and is for quitting only.
var Agents interface { Add(c *Child, stop func()); Remove(c *Child); Count() int; TerminateAll(grace time.Duration) }

type Deadline struct{ /* PausableDeadline */ } // NewDeadline(d, fire), Pause, Resume, Cancel; fires at most once
```

`Start` takes no context on purpose: in Swift a child outlives the handle and the caller. A caller that wants cancellation calls `Terminate`.

### 4.2 `internal/fsx`, `paths`, `appdirs`

```go
package fsx
func WriteFile(path string, data []byte, perm os.FileMode) error  // perm 0: keep the old mode, 0644 for a new file
func CreateFile(path string, data []byte, perm os.FileMode) error // errors.Is(err, os.ErrExist) when it exists
func Append(path string, data []byte, perm os.FileMode) error     // one append write, creates the folder
func AppendLine(path string, line []byte) error                   // JSONLinesFile.append: ends an open last line first
func ReadFile(path string) ([]byte, error)  // MUST be used for files MarkView rewrites (section 5.3)
func Open(path string) (*os.File, error)    // read, shares delete on Windows
func OwnerOnly(path string) error           // 0600/0700, or a protected owner-only access list on Windows
func IsOwnerOnly(path string) (bool, error)
const TempPrefix = ".mvtmp-"                // watchers, search and file trees ignore names with this prefix

package paths                               // every returned relative path uses "/"
const LocalFolderName = ".dde"; const InsightFolderName = ".markview-insight"
func Canonical(path string) string          // links resolved; missing leaf allowed
func Key(path string) string                // comparison key: Canonical, case folded on Windows
func Contains(path, root string) bool
func ContainsStrictly(path, root string) bool
func Relative(path, root string) (rel string, ok bool) // "" when equal
func ProjectCacheIdentifier(root string) string        // "<leaf>-<12 hex>"
func ProjectKey(root string) string                    // the key of project settings (slice 04 ProjectColor)
// One function per location of C/CoreFiles.swift lines 258-341: WorkflowFile, LifecycleFolder, CycleTimeFile,
// TransitionsLog, SessionsLog, QAFolder, StudioFolder, Cockpit{,Runs,Results,Temporal,Drafts}Folder, AuditFolder,
// DiscussionsFolder, PresentationsFolder, UnderstandingFolder, XRayFoldersFolder, CacheFolder, XRayCacheFolder,
// XRayContentFolder, ExplainCacheFolder, Organism{,Snapshots,Sources,Recordings,Boundaries}Folder,
// OrganismMappingsFile, InsightFolder, PlaceholderName, SentinelRelativePath, IsInLocalFolder.

package appdirs
func Support() string // macOS ~/Library/Application Support/MarkView; Windows %LOCALAPPDATA%\MarkView; Linux $XDG_DATA_HOME/markview
func Caches() string; func Logs() string; func Runtime() string // Runtime: tokens and spools, owner only
```

### 4.3 `internal/swiftjson`, `jsonstore`

Slices 02, 07 and 08 ask who owns the Swift-compatible encoder. CORE-02 owns it. Freeze it in the first wave.

```go
package swiftjson
type Dates uint8
const ( ISO8601 Dates = iota; ReferenceDate ) // whole seconds "2026-11-15T00:00:00Z"; or seconds since 2001-01-01 as a number
type Options struct { Pretty, SortedKeys, WithoutEscapingSlashes bool; Dates Dates }
func Marshal(v any, o Options) ([]byte, error)
func Unmarshal(data []byte, v any, d Dates) error // strict like Codable: a missing required key is an error
type Any struct{ V any }                          // AnyCodable: nil, bool, int64, float64, string, []Any, map[string]Any
func Describe(err error) string                   // StoredJSON.describe: names a key or type, never content

package jsonstore
type State uint8
const ( OK State = iota; Missing; NewerSchema; Corrupted )
type Loaded[T any] struct { State State; Value T; Schema int; Path, Reason string } // Schema 0 = legacy bare payload
func (l Loaded[T]) Problem() string           // the sentence of S/SchemaVersionedStore.swift:34-43
func (l Loaded[T]) Get() (T, error)
type Store[T any] struct { Schema int; Dates swiftjson.Dates }
func (s Store[T]) Load(path string) Loaded[T]
func (s Store[T]) Save(path string, v T, perm os.FileMode) error // *NewerSchemaError; backs a damaged file up first
type VersionField struct { Key string; Supported int }
func ReadPlain[T any](path string, d swiftjson.Dates, v *VersionField, owner string) Loaded[T]
func WritePlain[T any](path string, data []byte, d swiftjson.Dates, v *VersionField, owner string) error
func DecodeLines[T any](text string, d swiftjson.Dates, owner string, last int) (records []T, skipped int)
func UnreadableCopyPath(path string) string   // <name>.corrupt-<yyyyMMddHHmmss UTC>-<8 hex>
func DecodeRecord[T any](data []byte, name string, d swiftjson.Dates) (T, bool) // PreferenceRecord
```

Field rules for every ported struct: tag `swift:"required"` is the default, a pointer field is optional and is omitted when nil, a nil slice is written as `[]`, a nil map as `{}`, `[]byte` as base64, a UUID in upper case.

### 4.4 `internal/frontmatter`

```go
type Value struct { Kind Kind; Str string; List []Value; Map []Entry } // String, List, Map
type Entry struct { Key string; Value Value }
type FrontMatter struct { Entries []Entry; Lossless bool }
func Split(text string) (FrontMatter, string)
func (f FrontMatter) Join(body string) string
func (f FrontMatter) String(key string) string; func (f FrontMatter) Strings(key string) []string
func (f *FrontMatter) Set(key string, value *string); func (f *FrontMatter) SetList(key string, list []string)
func (f FrontMatter) WriteFile(path, body string) error // stamps schema: 1; *NewerSchemaFile
```

### 4.5 `internal/settings`

```go
type Scope uint8 // App, Window, Project
type Value interface { ~bool | ~int | ~float64 | ~string | []byte | []string | map[string]any }
type Key[T Value] struct { Name string; Default T; Scope Scope }
type AnyKey interface{ KeyName() string }
func Get[T Value](s *Store, k Key[T]) T              // the default when unset or of another type
func Stored[T Value](s *Store, k Key[T]) (T, bool)   // false when unset: "a choice never made"
func Set[T Value](s *Store, k Key[T], v T); func Remove[T Value](s *Store, k Key[T])
func (s *Store) Observe(keys []AnyKey, fn func()) (cancel func()) // only when the value of a listed key really changed
func (s *Store) Snapshot() map[string]any            // WindowUIState seeds a new window from it
func (s *Store) Flush() error                        // at quit
// keys.go: one var or func per entry of C/SettingsKeys.swift, same names. NEW keys: "terminal.shell", "terminal.projectShell".
```

### 4.6 `internal/applog`

```go
func Logger(area string) *Log // areas: app, app-delegate, finder, file-tree, workspace, window-session, store, bridge, insight, index, dictation, browser
func (l *Log) Error(msg string, args ...any); Warn; Notice; Debug // msg is constant text with %v verbs
func Public(v any) any // strings, errors and paths are written as <private> unless wrapped; numbers and bools stay readable
```

### 4.7 `internal/sched`

```go
type Bag struct{} // NewBag(parent context.Context); Close cancels all
func (b *Bag) Go(key string, fn func(ctx context.Context))            // replaces and cancels the previous run of key
func (b *Bag) GoIfIdle(key string, fn func(ctx context.Context)) bool // FeatureJobs.start
func (b *Bag) Cancel(key string); CancelAll(); Contains(key string) bool; Active() int
type Poller struct{} // NewPoller(clock Clock, appActive bool); App() is the process-wide one
type Job struct { Key string; Interval func() time.Duration; Immediately, KeepWhenHidden bool; Run func(ctx context.Context) }
func (p *Poller) Every(j Job); Stop(key string); StopAll(); SetAppActive(bool); SetWindowVisible(bool); Keys() []string
type Serial struct{} // OrderedWork: Enqueue(fn) never drops; Drain(ctx) waits for what was enqueued before the call
func Map[I, O any](ctx context.Context, items []I, limit int, work func(context.Context, I) (O, error), done func(int, O)) ([]O, error)
type Slots struct{} // NewSlots(limit); Do(ctx, fn) error; first come, first served
```
`done` in `Map` runs on the caller's goroutine, in completion order. Clock is an interface with `Now` and `Sleep(ctx, d)`, so the ten scheduler tests drive time by hand.

### 4.8 `internal/ipc`, `watch`, `openreq`

```go
package ipc
type Peer struct { PID int; SameUser bool }
type Listener interface {
    Endpoint() string                 // Windows \\.\pipe\markview-<random>-<name>; Unix a socket path. Pass it on as an opaque string.
    Accept() (net.Conn, Peer, error)  // closes and skips a peer that is not this user
    Accepts(token string) bool        // constant time, fails closed
    Close() error                     // also removes the token file
}
func Listen(name string) (Listener, error)
func Dial(ctx context.Context, endpoint string) (net.Conn, error)
func ReadToken(endpoint string) (string, bool) // no environment fallback
func RemoveStale() error                       // endpoints of MarkView processes that are gone

package watch
type Options struct { IncludeGenerated bool; Include func(path string) bool; Latency time.Duration } // default 1 s
type Event struct { Paths []string; Rescan bool } // Rescan: changes were lost, or the root was moved or removed
func New(root string, o Options, changed func(Event)) (*Watcher, error); func (w *Watcher) Close() error

package openreq
func Claim(args []string) (first bool, err error) // the second instance hands its paths to the first and exits
func Serve(ctx context.Context, open func(paths []string)) error
```

### 4.9 `internal/sqlitex`, `semdb`, `search`

```go
package sqlitex
type Migration struct { Version int32; Name string; Apply func(ctx context.Context, c *sql.Conn) error }
type Opened struct { DB *sql.DB; Start, End int32; Backup string } // DB has exactly one connection
func Open(ctx context.Context, path string, m []Migration, pragmas []string, busy time.Duration) (Opened, error)
func OpenInMemory(ctx context.Context, m []Migration, pragmas []string) (Opened, error)
type NewerSchemaError struct{ Found, Supported int32 }; type MigrationError struct{ Version int32; Name string; Err error }

package semdb // DB owns .dde/state.db; Path() is "" while the session uses an in-memory index
func Open(ctx context.Context, workspace string) (*DB, error)
func DocumentID(file, root string) string
// EnsureProject, UpsertDocument, AllDocumentMeta, UsageStats, AddUsage, UpsertModule, InsertSymbol, InsertRelation,
// IndexDocumentFTS, Search, AllModules, ForgetDocuments. Conn() lets slice 06 add its arch_* queries.

package search
type Root struct { Prefix, Path string } // "" or "@linked/<name>/"
type Result struct { Scope, Title string; Path, Snippet *string; Line, Page *int }
func (x *Index) Rebuild(ctx context.Context, roots []Root, progress func(int)) error
func (x *Index) Search(ctx context.Context, query string) []Result
func Documents(dbPath, query string, limit int) []Result // read-only connection
```

### 4.10 `internal/cmdpolicy`

```go
type Dialect uint8 // Posix, PowerShell, Cmd
type Risk struct { Kind RiskKind; Reason string } // ReadOnly, NeedsConfirmation, Blocked
func Classify(d Dialect, command string) Risk // d comes from the target: ssh hosts are Posix, "this computer" is proc.Shell.Kind
```

### 4.11 `internal/ptyx`, `internal/term`

```go
type PTY interface {
    Read(p []byte) (int, error); Write(p []byte) (int, error) // Write never blocks: it queues, in order
    Pending() int
    Resize(cols, rows int) error                 // clamped to 2...1000
    PID() int
    Interrupt() error; Hangup() error; Kill() error // SIGINT, SIGTERM/SIGHUP and SIGKILL roles
    ShellInForeground() (foreground, known bool)
    WorkingDirectory() (string, bool)
    Wait(ctx context.Context) (proc.Exit, error); Close() error
}
func Start(o Options) (PTY, error) // Options{Argv, Dir, Env, Cols, Rows, KillWithParent}

package term
type Connection interface { SetObserver(ConnectionObserver); Start(); Write(string); Resize(cols, rows int); Stop() } // remote endpoint
type LinkTarget interface { OpenFile(path string, line, endLine *int); OpenInAppBrowser(url string) }
type Launch struct { StartupCommand, ResumeCommand, Model, OperationCommand string }
// Session: Start, Restart, Terminate(beforeReap), TerminateStep, Write, Paste(text, submit), PasteWhenReady,
// ScreenTail(ctx, n), PrintedWithin(d), AdoptRunningModel, InjectOutput([]byte).
type AssistantProviding interface { CurrentAssistant() (Assistant, bool); Sessions() []*Session; ShownID() string
    LiveModelReported(model, terminalID string); OpenAITerminal(p Profile, resuming bool, model string) (*Session, bool); ShowAIConsole() }
type AssistantPrompting interface { AssistantIsBusy() bool; SendToAssistant(submit bool, to *Session, prompt func(*Session) (string, bool)) *Session }
```

Other protocols: `S/UserPrompts.swift` becomes `prompts.UserPrompts` with a context on `Ask` and `ChooseFiles` (slice 04 owns the dialog); `S/ProjectProviding.swift` becomes `project.Provider` with the same ten members, paths as strings.

UI events (D13), each carrying `{version, ...}`: `terminal.state` (id, title, profile, model, running, exitCode, remote state, transcribing), `terminal.output` (id, base64 chunk), `terminal.call` (id, function, args), `agent.activity` (entries), `settings.changed` (names only), `project.filesChanged` (rescan flag), `inbox.changed`.

## 5. macOS dependencies and the Windows replacement

### 5.1 Child processes

| macOS today | Evidence | Windows design |
|---|---|---|
| `posix_spawn` with `SETPGROUP`, so the child leads its own group | `C/SubprocessSpawn.swift:128-138` | One Job Object per child, given at creation with `PROC_THREAD_ATTRIBUTE_JOB_LIST` (Windows 10 and later). Go's `syscall.SysProcAttr` has no job field in 1.27.5 and `x/sys` has no constant for it (value `0x0002000D`), so `winlaunch` calls `windows.CreateProcess` itself. This closes the race in which a child starts a grandchild before it is in the job. |
| `CLOEXEC_DEFAULT`: the child gets only its three streams | same lines | `PROC_THREAD_ATTRIBUTE_HANDLE_LIST` with exactly the three stream handles |
| SIGTERM to the group, SIGKILL after the grace | `C/SubprocessChild.swift:131-142` | No SIGTERM exists. Step 1: close the input and send `CTRL_BREAK_EVENT` to the child's console group. `AttachConsole` is process wide, so a short helper (`MarkView.exe --ctrl-break <pid>`) does it. Step 2 after the grace: `TerminateJobObject(job, 9)`. Flags: `CREATE_NO_WINDOW` and `CREATE_NEW_PROCESS_GROUP`. |
| A normal exit leaves background descendants alive | `CT/SubprocessProcessGroupTests.swift`, `testNormalExitLeavesBackgroundDescendantsAlone` | Do NOT set `KILL_ON_JOB_CLOSE` by default. Set it only for `KillWithParent`. Keep the job handle until the grace timer has fired, so survivors of a dead leader are still reached. |
| Exit is reported when the leader ends, not at end of file on the pipes | `C/SubprocessChild.swift:231-236` | Wait on the process handle. Then drain what `PeekNamedPipe` reports, at most 256 reads of 64 KiB, and cancel the pending read. Use overlapped pipes: `os.Pipe` on Windows gives synchronous handles, whose reads cannot take a deadline. `exec.Cmd.WaitDelay` alone is not equal: it waits a fixed time and returns `ErrWaitDelay`. |
| Status is the signal number when signaled | `C/SubprocessChild.swift:221-223` | `Signaled` is true when MarkView ended the job, or the exit code is `0xC0000000` or higher. `Status` is then 15 (ended in the grace period) or 9 (killed). Callers add 128 (`MarkView/Models/Remote/RemoteCommand.swift`). |
| PATH joined with `:` and six fixed folders | `C/Subprocess.swift:95-102, 118-131, 149` | Split on `;`. The setting `settings.cli.extraPATH` splits on `:`, newline and comma today; on Windows split on `;` and newline only, or `C:\x` breaks. Environment names compare without case (`Path`). Defaults: `%APPDATA%\npm`, `%USERPROFILE%\.local\bin`, `%LOCALAPPDATA%\Microsoft\WinGet\Links`, `%ProgramFiles%\nodejs`, `%ProgramFiles%\Git\cmd`, `%ProgramFiles%\GitHub CLI`. |
| Executable bit | `C/Subprocess.swift:155-170` | Try `PATHEXT` per folder, `.exe` before `.cmd`. Never take a file without extension (npm also installs a POSIX script with the bare name). Never search the current folder. Skip zero-byte `WindowsApps` aliases that only open the Store. |
| Login shell to find tools (`zsh -lc "command -v x"`) | `MarkView/Models/AI/AIAssistants.swift:252` | Has no equivalent and is not needed. A GUI process already has the person's PATH, but an old copy: read `HKCU\Environment` and the machine key again, expand them and merge, so a tool installed while MarkView runs is found. |

**`.cmd` and `.bat` targets.** `claude`, `codex` and most npm tools are `.cmd` shims. Go's documentation says its quoting does not fit `cmd.exe` and batch files. Order of handling:
1. Recognize the npm shim (it names one `node_modules\...\*.js` or `.exe`) and start `node.exe` with that script directly. This removes the quoting problem and one process.
2. Otherwise build `cmd.exe /e:ON /v:OFF /d /c "..."` by the rules of the Rust standard library (`library/std/src/sys/args/windows.rs`): double every `"`, double backslashes before a quote, put `%%cd:~,` before `%`, and refuse arguments that hold CR, LF or NUL and scripts whose name holds `"`, `^` or `%`.
3. Send prompts through stdin. The limits are 32,767 characters for `CreateProcess` and 8,191 for `cmd.exe`.

**Text encoding.** Swift decodes UTF-8 always (`C/Subprocess.swift:312`). `cmd` and Windows PowerShell write the OEM code page to a pipe. `Shell.Spec` therefore prefixes `chcp 65001>nul` or sets `[Console]::OutputEncoding`.

### 5.2 Shells

31 multi-line `SubprocessSpec(` calls exist in `MarkView/`, and fixed Unix tools are named in them: `/usr/bin/env` 9 times, `/bin/sh` 2, `/bin/zsh` 1. `env VAR=x git ...` (`MarkView/Models/Architecture/ChangeSource.swift:15`) must become `Env` plus `git`.

`ProjectShell` for commands stored in a project: the setting, else Git for Windows `bash.exe` found next to `git.exe`, else `cmd.exe`. Never `System32\bash.exe`, which is WSL. Reason: stored and AI-written commands use POSIX syntax, and Windows PowerShell 5.1 does not know `&&`. The interactive terminal shell is a separate choice: the setting, `pwsh.exe`, `powershell.exe`, `%COMSPEC%`.

`LoginScript` writes a `.command` file for Terminal.app (`C/LoginScript.swift:14-18`). On Windows `loginflow.Open(name, argv, env, removeEnv)` runs the sign-in in a MarkView terminal tab. No script file is written. Two callers: `AIAssistants.swift:411` and `MarkView/Views/Git/GitHubSettingsSection.swift:203`.

### 5.3 Files on NTFS

| macOS today | Evidence | Windows design |
|---|---|---|
| Temporary file in the volume's item replacement folder, then `rename` | `C/CoreFiles.swift:63-69` | Temporary file beside the target, named `.mvtmp-<16 hex>` and hidden. A file moved from `%TEMP%` keeps the access list of `%TEMP%`; one made in the target folder inherits the right one. The watcher, search and file tree ignore the prefix. |
| `rename(2)` replaces at once | line 69 | `SetFileInformationByHandle(FileRenameInfoEx)` with `REPLACE_IF_EXISTS` and `POSIX_SEMANTICS`; fall back to `MoveFileEx` where the volume does not support it (FAT, some shares). Retry sharing violations and access denied with growing waits for up to 2 s: antivirus, the search indexer and OneDrive hold files briefly. |
| Readers never block a writer | POSIX rule | Go's `os.Open` shares read and write but NOT delete (`syscall_windows.go`, checked in 1.27.5), so MarkView's own readers would block its own saves. `fsx.Open` and `fsx.ReadFile` add `FILE_SHARE_DELETE`; a lint forbids `os.ReadFile` and `os.Open` on store files. |
| `renamex_np(RENAME_EXCL)` | line 70 | The same call without the replace flag; `ERROR_ALREADY_EXISTS` becomes `os.ErrExist` |
| Modes 0600 and 0700 | lines 61, 86 | Protected access list with the current user and SYSTEM. Other modes are ignored on Windows; `perm` is still passed for Unix. |
| Extended attributes and ACL are copied | lines 157-174 | Copy alternate data streams (`Zone.Identifier`), attributes and an explicit access list. Best effort, as today. |
| `realpath` | lines 176-180 | `GetFinalPathNameByHandle` without the `\\?\` prefix. It follows junctions and gives the real letter case. Do not resolve OneDrive placeholders by opening their content. |
| One `O_APPEND` write | lines 45-51 | Go opens with `FILE_APPEND_DATA`, which keeps concurrent appends whole on a local disk. Network shares do not promise that. |

### 5.4 Sockets

`bind` in a 0700 staging folder, `chmod 0600`, `rename` (`C/PrivateSocket.swift:76-95`) become a named pipe through `github.com/Microsoft/go-winio` v0.6.4:
- Name `\\.\pipe\markview-<16 random hex>-<name>`; security descriptor `D:P(A;;GA;;;<user SID>)`. The library refuses remote clients and creates the first instance exclusively, so a squatted name makes `Listen` fail instead of joining a foreign pipe (`makeServerPipeHandle` in its `pipe.go`).
- The peer check (`LOCAL_PEERPID`, `LOCAL_PEERCRED`, lines 190-199) becomes `GetNamedPipeClientProcessId` on the connection's `Fd()`, then a comparison of the process token's user SID. Fail closed.
- The 256-bit token in lower-case hex stays, in `appdirs.Runtime()/<endpoint hash>.token` with an owner-only list. `ReadToken` refuses a link, a file of another owner, a wider access list, more than 8,192 bytes, or blank text (lines 155-174).
- Slice 09's Go helper dials `unix` directly and finds the token by replacing `.sock` with `.token` (`tools/cockpit-temporal/activity.go:69, 95-101`). It must import `internal/ipc` or receive a copy.
- `removeStaleSockets` tests `kill(pid, 0)`. Pipes vanish with their process; only token files need cleaning.

### 5.5 File watching

FSEvents reports recursively with a latency of 1.0 s and `WatchRoot` (`S/ProjectChangeMonitor.swift:44-46`). On Windows use `ReadDirectoryChangesW` with `bWatchSubtree` directly. `fsnotify` v1.10.1 has recursion in its Windows code, but the switch is off outside its own tests. Rules:
- Two overlapped 64 KiB buffers. 64 KiB is also the upper limit on network folders.
- Zero bytes or `ERROR_NOTIFY_ENUM_DIR` means that changes were lost: send `Rescan: true`. Callers must then treat everything as changed.
- The call does not report changes to the root itself: watch the parent for removal and renaming.
- Batch for 1 s, map `\` to `/`, expand short names, drop `.mvtmp-*`, then apply the include rules once per batch.
- An open directory handle blocks renaming of the parent folder. Close it before MarkView renames a project folder.
- Linux has no recursive watch: one inotify watch per folder, with the excluded folders left out.

### 5.6 Settings, log, app state

- `UserDefaults` (`C/Settings.swift`) becomes `appdirs.Support()/settings.json` with `{"schema":1,"values":{"<name>":{"t":"data","v":"..."}}}`; types `bool,int,double,string,data,strings,dict`. Writes update memory at once and reach the disk after 200 ms and in `Flush`. No registry. A macOS build of the Go app may import `com.markview.app` once; Windows has nothing to import.
- `os.Logger` (`C/AppLog.swift`) becomes `log/slog` JSON lines in `appdirs.Logs()`, five files of 5 MB, and the privacy rule of lines 14-17 is enforced by the wrapper.
- `NSApplication` and `NSWindow` notifications (`C/PollingScheduler.swift:150-175`) come from Wails window events. Windows has no occlusion event: hidden means minimized, or the page reports `visibilityState = hidden`. A fully covered window keeps polling.
- `FinderOpenRequests` polls two files each second (`C/FinderOpenRequests.swift:13-15, 22`). Windows uses a shell verb on `Directory` and on Markdown files, and `openreq` for the hand-over. Nothing polls.

### 5.7 Terminals

| macOS today | Evidence | Windows design |
|---|---|---|
| `forkpty` and a login shell | `T/TerminalSession+Process.swift:74-106` | `CreatePseudoConsole`, started by `winlaunch` with the pseudo console and job attributes together |
| `operationCommand` is `shell -l -c <cmd>` | lines 79-81 | `ProjectShell().Spec(cmd)` in the pseudo console |
| Non-blocking writes with `EAGAIN` | `C/PTYWriter.swift:53-73` | One writer goroutine with an unbounded ordered queue; `Close` drops the queue. `Write` returns at once. |
| Descriptor closed only after both sources let go (BUG-147) | `T/TerminalSession+Process.swift:171-192` | Before Windows 11 24H2 `ClosePseudoConsole` waits until its output is drained. Call it from its own goroutine while the reader goes on to end of file. |
| SIGINT, 30 s, SIGTERM, 5 s, SIGKILL | `MarkView/Models/ProjectOps/ProjectOperationRun.swift:32-46` | Write `0x03` to the console; `ClosePseudoConsole` (sends `CTRL_CLOSE_EVENT`); `TerminateJobObject` |
| SIGHUP, 2 s, SIGKILL, then reap | `T/TerminalChildProcess.swift:13-26` | Close the pseudo console, wait 2 s, end the job. `beforeReap` runs before the process handle is closed, because the handle keeps the PID from being reused. |
| `tcgetpgrp` tells whether the shell is in front | `T/TerminalSession+Input.swift:97-101` | No equivalent. Approximation: the job holds no process other than the shell and console hosts. A background job makes the answer "busy". The Cockpit depends on it (`CockpitAgentAttempt.swift:242`). |
| `proc_pidinfo` gives the working folder | `T/TerminalLink.swift:64-75` | PowerShell does not move its process folder on `cd`. Add shell integration: a prompt that emits `ESC ] 9 ; 9 ; "<path>" ESC \`, read from the output stream; for `cmd` through `PROMPT`. Fall back to the start folder. |
| The PTY is duplicated and given to a helper as stderr | `MarkView/Models/Cockpit/CockpitChild.swift:68` | Capture the helper's stderr and call `Session.InjectOutput` |
| `open` wrapper, `BROWSER`, zsh startup files, spool folder | `T/TerminalBrowserBridge.swift:37-54, 199-271` | Set `BROWSER` to a small `markview-open.exe` (no spaces in the path) that sends to `openreq`. Programs that call `ShellExecute` cannot be intercepted and open the default browser. Clicked links still open in MarkView. |
| `metaKey` for link clicks, "⌘click" | `MarkView/Resources/Editor/js/markview-terminal.js:9-13, 35-45` | Ctrl on Windows. This page needs a real edit; a shim cannot do it cleanly. Also set xterm's `windowsPty` option and add Ctrl+C copy with a selection. |

### 5.8 Other frameworks

| macOS | Evidence | Replacement |
|---|---|---|
| `bsdtar`, `zip` | `S/ArchiveSupport.swift:82, 145, 188, 215` | Pure Go: `archive/zip`, `archive/tar` with gzip and bzip2, `bodgit/sevenzip`, `nwaples/rardecode/v2`. For `.tar.xz` choose a pure Go decoder in the unit: the version lookup for `ulikunze/xz` failed here. |
| `NSAttributedString` for docx | `S/ProjectSearch.swift:114-120` | Read `word/document.xml` in the zip and join paragraphs |
| PDFKit text | `S/ProjectSearch.swift:122-135` | `klippa-app/go-pdfium` v1.22.0 in its WebAssembly mode (no cgo). Assumption: text quality is close enough. |
| ImageIO, `NSImage` | `C/FileInfo.swift:62-68`, `S/ImageAttachments.swift:92-110` | `image` and `golang.org/x/image`; HEIC is decoded only where the system can. Paste and drop come from the page as bytes. |
| `UTType` | `S/FileType.swift:65-69`, `C/FileInfo.swift:26` | An explicit extension table. Freeze it from the types macOS calls images. |
| `applyingTransform(.toLatin)` | `S/ProjectNaming.swift:8-9` | A Cyrillic and Greek table plus Unicode decomposition. "Планировщик рецептов" must give `planirovsik-receptov`. |
| `NSAlert`, `NSOpenPanel` | `V/Shared/AlertPrompts.swift` | Slice 04 dialogs, with an asynchronous answer |
| `WKWebView` factory | `C/WebHost.swift` | Not ported. Its rules stay: popups off by default, scripts off for previews, no debugging tools in Release. |

### 5.9 Command policy for PowerShell and cmd

The Swift rules describe a POSIX shell and Unix programs. Under PowerShell they are wrong and unsafe: `cat`, `ls`, `ps`, `sort` and in 5.1 `curl` are aliases, the escape sign is a backtick, `( )` runs code anywhere, and in `cmd` a bare `date` waits to set the clock. Rules:
- **posix**: the port, unchanged, for SSH targets and for Git Bash.
- **PowerShell**: split at `|` only. Ask for any of: `;`, `&`, `&&`, `||`, `>`, `<`, backtick, `$` (except `$null`, `$true`, `$false`), `(`, `{`, `@`, `[`, `=` in the first word, `--%`, a leading dot, a newline, or a non-ASCII quote or dash, because PowerShell reads typographic quotes and dashes as syntax. Compare names without case and expand aliases first.
- PowerShell reads: `Get-Process`, `Get-Service`, `Get-ChildItem`, `Get-Item`, `Get-Content` (not `-Wait`), `Get-Volume`, `Get-PSDrive`, `Get-Disk`, `Get-NetTCPConnection`, `Get-NetIPAddress`, `Get-CimInstance` (not `-ComputerName`), `Get-WinEvent`, `Get-Date`, `Get-ComputerInfo`, `Select-Object`, `Sort-Object`, `Measure-Object`, `Format-Table`, `Format-List`, `Select-String`, `Out-String`; programs `hostname`, `whoami`, `systeminfo`, `tasklist`, `netstat`, `ipconfig` alone or `/all`, `sc.exe query`. `docker`, `kubectl`, `git` and the cloud CLIs reuse the posix rules.
- **cmd**: always ask, except the refused patterns. MarkView does not generate `cmd` lines.
- Refused in every dialect: `Format-Volume`, `Clear-Disk`, `Initialize-Disk`, `diskpart`, `format X:`, `Stop-Computer`, `Restart-Computer`, `shutdown`, `Remove-Item`/`rm`/`rd`/`del` with recursion on a drive root, the home folder or `*`, a download piped into `iex`, `vssadmin delete`, `bcdedit`, `reg delete HKLM`, `cipher /w`.

## 6. Behaviour that is easy to break

1. **Limits.** Default timeout 30 s, 4 MiB per stream, grace 0.5 s (`C/Subprocess.swift:24, 33-34`); collector floor 1,024 bytes (line 287). `terminate` signals on every call, but only the first sets the kill timer (`C/SubprocessChild.swift:131-142`). Quit waits 1 s and polls each 50 ms (`C/AgentProcesses.swift`).
2. **Launch results.** Not found gives exit 127 with text; cancelled before start gives -1 and "Cancelled"; neither is an error value (`C/Subprocess.swift:202-208`).
3. **Overflow race.** `terminateOnOverflow` can fire before the child is attached and then does nothing until the next chunk (lines 211-234). Go must remember the request.
4. **Strict decoding.** Swift's `Codable` fails on a missing key, a wrong type and an unknown enum case; Go's `encoding/json` accepts all three. The rule "a damaged file is backed up, never read as empty" (`S/SchemaVersionedStore.swift:161-170`) depends on failure. `swiftjson.Unmarshal` must be strict; unknown keys stay allowed.
5. **Null slices.** Go writes `null` for a nil slice, and the Swift app then rejects the whole file. Write `[]`.
6. **JSON layout.** Stores use pretty and sorted output (line 205). `docs/prototypes/markview/prototype.json`, written by the app, shows `"key" : value`, `\/` for a slash, an empty array as `[`, an empty line, `]`, and no newline at the end. Go also escapes `<`, `>` and `&` by default: switch that off. 25 lines in the sources ask for unescaped slashes, so it is an option per store.
7. **Dates.** ISO dates have whole seconds and end in `Z`; Go's RFC 3339 output adds fractions, which Swift's decoder refuses. Backup names use `yyyyMMddHHmmss` for JSON (`C/StoredJSON.swift:83`) but `yyyyMMdd-HHmmss` and a `-2` counter for databases (`C/SQLiteSchema.swift:307-315`).
8. **Characters.** Swift counts grapheme clusters: question text 2,000, progress note 200, picked HTML 8,000, topics 80. Use `rivo/uniseg`. `\r\n` is ONE Swift character, so `split(separator: "\n")` does not split CRLF text and `FileInfo` counts a CRLF file as one line (`C/FileInfo.swift:75`). On Windows accept both endings; this is a wanted difference.
9. **Front matter.** CRLF is turned into LF on reading, and writing always uses LF and one empty line after the block (`S/FrontMatter.swift:82-100`). Keep LF on Windows. The parser drops comments and marks the file lossy, and callers then refuse to write. Inline lists hold at most 8 items below 40 characters each (line 318). Do not replace it by a YAML library.
10. **Paths.** Store and send `/` only: `documentId`, `@linked/<name>/...`, search results, `!/` for archive entries (`S/ProjectSearch.swift:106`). Compare through `paths.Key`. `hasPrefix(root + "/")` appears in `LinkedFolders`, `ProjectSearch` and `ProjectPaths`: use `paths.Contains` instead. Per-project settings names contain the path or its hash, so a project has different local settings on each system. That is acceptable, because settings are not in the project.
11. **File names.** `isValidName` and `folderNameProblem` refuse `/` and `:` (`C/FileTransfer.swift:72-74`, `S/ProjectNaming.swift:17-25`). On Windows also refuse `< > " | ? * \`, control characters, a final dot or space, and `CON`, `PRN`, `AUX`, `NUL`, `COM1`-`COM9`, `LPT1`-`LPT9` with any extension.
12. **Hidden files.** A leading dot does not hide a file on Windows. Skip dot names and the hidden attribute, or `.dde` appears in lists.
13. **Sorting.** `localizedStandardCompare` (2 before 10, case ignored) orders search results, sibling images and wiki links. `textcmp.Standard` uses `x/text/collate` with `Numeric`; equality of odd cases needs a golden list. Tie breaks matter: note folder, then depth, then name (`S/WikiLinkResolver.swift:10-20`).
14. **Search limits.** 400 MiB of text in memory, 2 MiB per file held, 64 MiB read on demand, 20 MiB and 500 pages for documents, 5,000 entries per archive, 75 file and 150 content results (`S/ProjectSearch.swift:66, 102-112, 287-290`). Snippet: 80 characters before the hit, 240 in total.
15. **SQLite open.** Check the 16-byte header before opening, since SQLite replays a stale `-wal`; move the database aside with `-wal` and `-shm`; three attempts; read `user_version` again inside `BEGIN IMMEDIATE`; a newer file stays byte for byte untouched, and not even the journal mode changes (`C/SQLiteSchema.swift:65-113, 210-216, 259-283`). Set pragmas after the version check, never in the DSN except `busy_timeout`. Hold one `sql.Conn`, or `foreign_keys` is lost on a new connection. A database open in another process cannot be renamed on Windows.
16. **Settings types.** A number under a `Bool` key and text under an `Int` key read as the default (`CT/SettingsTests.swift:64-73`). An observer is silent when the same value is written again. Window state: a window takes its start values once, at creation (`MarkView/Models/Workspace/WindowUIState.swift:57-80`).
17. **Poller.** Hiding cancels a run in progress, and that run counts as not run (`C/PollingScheduler.swift:139-143`). Goroutines run at the same time where the main actor did not: a job body must lock what it touches.
18. **Terminal timing.** Startup command 0.4 s after the first output; Enter 0.25 s after a paste; ready after 2 s of quiet, at the latest after 45 s; batch pastes 0.6 s apart; output in chunks of 32,768 bytes per 16 ms; operation output above 16,000,000 bytes is cut to 8,000,000 (`T/TerminalSession+Output.swift:12-59`, `+Input.swift:77-146`). The exit line comes only after the page has taken all output: the page host must acknowledge each `mvWrite`. PowerShell prints its banner long before it reads input. Assumption: the shell integration mark is a better trigger than 0.4 s.
19. **Terminal environment.** Remove `CLAUDECODE`, `CLAUDE_CODE_*`, `NO_COLOR`, `FORCE_COLOR`; set the variables of `T/TerminalSession+Process.swift:55-62`.
20. **Links.** Test for a drive letter before parsing a URL: `C:\a` has scheme `c`. The order is: literal file name, then `:line[:col]`, then `#L<line>` (`T/TerminalLink.swift:32-50`). Dropped paths are escaped with backslashes today (`T/TerminalSession+Input.swift:47-54`); on Windows quote them for the running shell.
21. **Policy expressions.** Run them case insensitive. Go's `\s` misses U+00A0 and U+000B, which ICU matches: tested, `rm`+U+00A0+`-rf /` is NOT caught by the plain pattern in Go. Replace `\s` by `[\s\v\x{85}\p{Z}]`.
22. **Existing gaps in the policy (found by reading).** These run without asking today: `curl -XDELETE <url>` and `curl -sX POST <url>` (only the exact flag or `flag=` is tested, `C/CommandRules+System.swift:50-57`), `sort -o file`, `date -s`, `hostname <new>` (all on the always-read list, `C/CommandPolicy.swift:68-74`), `git branch <new>`, `find -fprint0`. Fix them in Go, and tell the owner, since the Swift app has them too.
23. **Archives.** Refuse the whole archive when one path is absolute or holds `..`; limits 200,000 entries, 100 MiB for one entry, 4 GiB in all (`S/ArchiveSupport.swift:49-53, 73-76, 177-183`). On Windows also refuse drive letters, backslashes, reserved names and links that point outside. Count bytes while unpacking and do not trust the header.

## 7. Persistent formats and protocols touched

| Item | Location | Version and fields |
|---|---|---|
| JSON store envelope | `.dde/**`, `<support>/*.json` | `schema` (int), `updatedAt` (ISO), `data`; a bare payload is schema 0 |
| Plain JSON files | committed project files | own field `version` or `schemaVersion`, or none |
| JSON lines | `.dde/lifecycle/transitions.jsonl`, `sessions.jsonl` | one object per line; damaged lines are skipped and kept |
| Front matter | `docs/**` | `schema: 1` |
| Semantic database | `.dde/state.db`, or `<support>/Projects/<cache id>/state.db` when the folder is read-only | `user_version` 4; migrations 1 to 4; FTS5 `fts_documents(document_id, title, content)`, `porter unicode61`; WAL |
| Settings | names in `C/SettingsKeys.swift` | names never change; the container is new on Windows |
| Socket protocol | control socket, Cockpit, Remote | one JSON line each way with `token`; replies up to 32,000,000 bytes (`MarkView/Models/AgentTools/BrowserAgentTools+Client.swift`) |
| Terminal page | channel `terminal` of `bridge-contract.json` | page to app: `ready`, `input`, `resize`, `pasteFiles`, `link`, `resolveLinks`; app to page: `mvWrite`, `mvSetTheme`, `mvSetFontScale`, `mvReset`, `mvRefit`, `mvFocus`, `mvExited`, `mvDropped`, `mvResolvedLinks`, `mvTail` |
| Presentations | `.dde/presentations/` | `SlideVisual`, `PresentationSlide`, `PresentationDeck`, `Presentation`, `ReaderStep` field names |

FTS5 with `porter unicode61`, `snippet`, `rank`, WAL, `BEGIN IMMEDIATE` and `user_version` were run successfully with `modernc.org/sqlite` v1.64.0 (SQLite 3.54.1) on Linux.

## 8. Test plan

- **Port 1 to 1:** all CORE-10 tests, `CommandPolicyTests`, `SQLiteSchemaTests`, `StoredJSONTests`, `SettingsTests`, the settings key table (it pins every name), scheduler tests with a hand-driven clock, `SideBySideTests`, `OrderedWorkTests`, `+ProjectPaths`.
- **Need a helper program:** every process and terminal test uses `/bin/sh`, `sleep`, `cat`, `yes` or `python3`. Build one Go test binary `testchild` with modes: `echo`, `sleep`, `cat`, `spew N`, `grandchild`, `ignore-break`, `exit N`, `env`, `args-json`, `hold-stdout`. The same test then runs on three systems. The 13 group tests keep their meaning, with "alive" tested by an open process handle.
- **Need a fake:** `proctest.Fake` for `Runner`, a `PTY` fake, an `ipc` pair in memory, a scripted `UserPrompts`.
- **Golden files made by the Swift app (one macOS session):** ten stores in every option set of `swiftjson`; 60 front matter files with their rewritten form; a `state.db` of versions 0 to 4 (the 6.26 schema is in `tools/tests/fixtures/semantic-database/release-6.26-schema.sql`); `localizedStandardCompare` order of 300 names; transliteration of 100 titles; `UTType` image results for 200 extensions; grapheme counts. Also open files written by Go in the Swift app.
- **New, Windows only:** a round trip of 500 hostile arguments through `.exe`, npm `.cmd` and plain `.cmd`; a grandchild that starts within 1 ms is in the job; no console window appears; 1,000 saves against a looping reader, and against a process that holds the file without delete sharing; a save keeps the access list and `Zone.Identifier`; paths above 260 characters, junctions, case differences, reserved names; pipe refused for a second Windows account; squatted pipe name; watcher overflow with 50,000 changes; ConPTY close on Windows 10 and on 11 24H2; the 20 KB paste of `CT/PTYWriterTests.swift` with Enter last.
- **Security table for PowerShell:** at least 150 rows, including typographic quotes, aliases, `$( )`, backticks and script blocks. Fuzz `Classify`: it never panics, and a line with a refused character is never read-only.
- **CI:** Windows 10 LTSC, Windows 11, macOS, Ubuntu; the race detector where a C compiler is available.

## 9. Risks and open questions

1. **Graceful stop on Windows.** Do Claude Code, Codex and Node helpers save their state on `CTRL_BREAK`, and does the helper reach a child made with `CREATE_NO_WINDOW`? Experiment: stop each CLI in the middle of an answer by break, by closed input and by job kill; compare the session files. If break fails, use closed input plus kill.
2. **Saving under OneDrive, antivirus and the indexer.** Projects inside a synced folder are a real case: the reference checkout itself lies in one. Experiment: 10,000 saves of 20 files in a synced folder with Defender on; count retries and conflict copies. A second danger is `.dde/state.db` in WAL mode in a synced folder. Decision needed: keep it there (D12) or use the existing read-only fallback path when the folder is synced.
3. **Strict JSON in Go.** Every slice will be tempted to use `encoding/json`. One missing check turns a damaged file into an empty one that the next save writes over the real content. Settle by a lint against `json.Unmarshal` outside `swiftjson`, plus the golden files.
4. **Which shell runs project commands** (5.2). The coordinator or owner should confirm Git Bash, then `cmd`. Experiment: run the commands of ten real projects under Git Bash, `cmd` and `pwsh`, and count failures.
5. **Shell in the foreground** (5.7) steers the Cockpit's decision that an agent has ended. Experiment: run each assistant, exit it, and compare the job's process list. Fallback: the shell integration prompt mark.
6. **npm shims.** Three generations of `.cmd` layouts exist, and pnpm, Volta and Scoop write others. Experiment: collect the shims of each tool and test the recognizer; the `cmd.exe` path remains as fallback.
7. **PDF text by WebAssembly.** Speed and start time for 500 pages are unknown. Experiment: index 200 PDFs and compare the search hits with macOS.
8. **Both apps on one project at once.** There is no lock between them, as between two windows today: the last writer wins. SQLite over a network share in WAL mode is not safe. State this in the user documentation.
9. **Key order.** Assumption: `.sortedKeys` sorts by bytes. The one app-written file examined has 11 objects in that order, but it cannot tell byte order from case-insensitive order. The golden files settle it.
10. **Double claim** of `V/Shared` with slice 04 (section 3, note 1).

## 10. Objections to D1-D13

- **D7:** agreed, with one correction. `os/exec` is not enough on Windows: it cannot put a child in a job at creation, limit inherited handles together with that, or attach a pseudo console. One own launcher is needed for D6 and D7.
- **D12:** "byte compatible" can be promised for SQLite content, names and front matter. For JSON it holds only with `swiftjson` and golden files. The settings container cannot be compatible on Windows, because `UserDefaults` does not exist there; the names are.
- **D4:** `markview-terminal.js` cannot stay unchanged on Windows, because link clicks need the Command key (5.7).
- **D8, D5, D6, D13:** no objection. For D13, note that the main actor also gave mutual exclusion between callbacks; each store needs one owner goroutine or a lock, not only snapshots.
