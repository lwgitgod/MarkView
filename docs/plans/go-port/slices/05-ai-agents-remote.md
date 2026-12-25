# 05 AI assistants, agent tools, remote, dictation, discussion

Evidence base: the Swift copy in `/tmp/mv`, read on 2026-12-24. Paths without a prefix are under `MarkView/`. `P/` means `MarkView/Models/AI/Providers/`. Nothing was executed on Windows; statements about Windows behaviour come from vendor documentation (listed in section 9) or are marked "Assumption:".

## 1. What it does (max 15 lines, behaviour visible to the person)
- The person picks one of five assistants (Claude Code, Codex, Cline, Copilot, Antigravity), a model and an X-Ray model, per project or as a default.
- Every AI feature of the app runs that assistant's CLI once in the background, read-only, with streaming progress, a time limit and a Cancel button. MarkView never calls a model API for these.
- A background run can ask the person a question or post a note; the time limit stands still while a question waits.
- Agents in MarkView terminals drive the app through MCP: 44 project tools, 13 browser tools, 18 control tools.
- "Connect Agents" writes MarkView's servers into each CLI's own configuration and installs a skill file.
- Per-assistant switches turn single MCP services on and off, including third-party ones.
- Usage chips show each vendor's quota, or local log usage against a limit the person sets.
- Terminal tabs show what the agent is doing, its task list and the model it really runs.
- Remote Assistants: a CLI on a home computer works on a project of a work computer through an encrypted HTTPS relay.
- Dictation records up to 10 minutes and inserts text (OpenAI with a key, Apple Speech without one).
- Discussions: a stored conversation about the project with decisions, open questions and rejected options.
- AI diagrams are validated against the project and repaired up to two times.

## 2. Size (files, lines, per sub-folder; measured by command)
Measured with `find -maxdepth 1 -type f | xargs wc -l`.

| Folder | Files | Lines |
|---|---|---|
| Models/AI (top level) | 23 | 4,572 |
| Models/AI/Providers | 29 | 4,855 |
| Models/AI/Questions | 6 | 549 |
| Views/AI | 9 | 1,381 |
| Models/AgentTools | 30 | 4,855 |
| Models/Remote | 16 | 2,279 |
| Views/Remote | 1 | 230 |
| Models/Dictation | 7 | 1,039 |
| Views/Dictation | 1 | 229 |
| Models/Discussion | 3 | 532 |
| Views/Discussion | 2 | 411 |
| tools/remote-relay (JavaScript, config, README) | 19 | 1,259 |
| Total | 146 | 22,191 |

Tools per MCP server, counted from the declarations. The number 44 is also asserted in `MarkViewHostedTests/ProjectAgentCatalogHostTests.swift`.

| Server name | Flag of the binary | Tools | Declared in |
|---|---|---|---|
| `markview` | `--mcp-project` | 44 (34 project, 6 deployments, 4 discussions) | `ProjectAgentTools.swift`, `DeploymentAgentTools.swift`, `DiscussionAgentTools.swift` |
| `markview-browser` | `--mcp-browser` | 13 | `BrowserAgentTools.swift:102-132` |
| `markview-control` | `--mcp-control` | 18 (5 windows, 6 agents, 7 flow) | `ControlAgentTools.swift:70-133` |
| `markview_call` (one background run) | `--mcp-call` | 2 (`markview_ask`, `markview_note`) | `AssistantToolRunner.swift:19-39` |
| `markview_remote_workspace` | `--remote-workspace-mcp` | 20 (7 file and command tools plus the 13 browser tools) | `RemoteWorkspaceTools.swift:7-9,52-73` |

The first three servers hold 75 tools. `markview_ask` is the only name in two servers.

## 3. Port units
Every file of the slice is in exactly one unit. The line sums add up to 22,191.

| Unit ID | Swift source | Swift lines | Go package or UI folder it creates | Depends on | Class | Difficulty | Tests to port (test functions) |
|---|---|---|---|---|---|---|---|
| AI-01 | `P/{CLITool,AssistantProvider,AssistantProviderList,AssistantProviderRegistry,AssistantCompletion,AssistantACP,AssistantRemote,AssistantLiveModelSwitch,AssistantModelList,AssistantMCP,CodexTOMLMCPHelper}.swift`; `Models/AI/{AIAssistants,AgentCapabilities,AgentMCPServices,AgentToolsSetting,OutputLanguage,ProviderHints}.swift` | 2,261 | `go/internal/assist` (contracts, registry, choices), `assist/locate` (discovery, shims, probe), `assist/mcpconfig` | core `proc`, `settings`, `atomicfile` | ADAPT | L | `ProjectAIChoiceHostTests` (1), `AssistantExtensionHostTests` (1), `AgentMCPServicesHostTests` (2), `AgentMCPServicesLaunchHostTests` (4) |
| AI-02 | `Models/AI/{CLICompletion,AIOperation,AICallLog,KeptSessions}.swift`; `P/{ClaudeProvider,CodexProvider,AntigravityProvider}.swift` | 2,365 | `go/internal/assist/run`, `assist/op`, `assist/claude`, `assist/codex`, `assist/antigravity` | AI-01, core `proc`, `deadline`; at link time AI-04 (session-log helpers, activity and usage facets) | ADAPT | L | `AssistantProviderHostTests` (6), `AssistantPipelineHostTests` (1), `CLICompletionTimeoutHostTests` (2), `TranscriptionAndCallLogHostTests` (1 of 2) |
| AI-03 | `Models/AI/{ACPAssistant,ACPAssistant+JSON,ACPAssistant+Turns,ACPConnection,ACPRunState}.swift`; `P/{ClineProvider,CopilotProvider}.swift`; `Models/AI/Questions/*.swift` | 1,636 | `go/internal/assist/acp`, `assist/cline`, `assist/copilot`, `assist/ask` | AI-01, core `proc`, `deadline`, `inbox`; at link time AI-04 (activity and usage facets) | ADAPT | M | `ACPContinuationHostTests` (1), `AssistantQuestionsHostTests` (12) |
| AI-04 | `P/{AgentActivity,AgentActivity+Text,AgentActivityLog,AssistantActivitySupport,AssistantSessionLog,ClaudeSessionModel,ProcessTree,SQLiteRead,AgentUsage,AgentUsageLogs,AssistantUsageSupport,ClaudeUsage,CodexUsage,CopilotUsage}.swift`; `Models/AI/{AgentUsageTracker,OfficialUsageClient}.swift` | 2,724 | `go/internal/assist/activity`, `assist/usage`, `go/internal/proctree` | AI-01, core `poll`, `watch`, terminal slice (job handle per tab) | ADAPT | L | `AgentActivityHostTests` (2), `SessionModelHostTests` (2), `AgentUsageParsingHostTests` (1) |
| AI-05 | `Models/AI/{DiagramAI,DiagramAI+Mermaid,DiagramAI+Prompts,DiagramAI+Validation,AIPrompts,AIToolRuns}.swift`; `Models/Discussion/*.swift` | 1,522 | `go/internal/diagram`, `go/internal/termprompts`, `go/internal/jobs`, `go/internal/discussion` | AI-02, core `schemastore`, `projectpaths` | MECHANICAL | M | `DiagramAIHostTests` (2), `DiscussionStoreChecks.swift` (four checks called by one test of `FeatureStoreLifecycleHostTests`) |
| AI-06 | `Models/AgentTools/{AgentToolRelay,AgentToolServer,AgentToolWindow,AssistantToolRunner,BrowserAgentTools,BrowserAgentTools+Client,ProjectAgentTools,ProjectAgentTools+Arguments,ProjectAgentTools+CommandLine,ProjectAgentTools+Documents,ProjectAgentTools+Guides,DeploymentAgentTools,DiscussionAgentTools,ControlAgentTools,ControlAgentTools+Guides}.swift` | 2,158 | `go/internal/mcp` (protocol), `mcp/server` (app side), `mcp/catalog` (declarations, guides), `go/cmd/markview-cli` | AI-01, AI-03, core `privatesocket`, `go/internal/proctree` (AI-04) | ADAPT | L | `BrowserAgentToolsHostTests` (1), `ControlAgentToolsHostTests` (1), `ProjectAgentToolsHostTests` (1, with `ProjectAgentCatalogHostTests.swift`) |
| AI-07 | `Models/AgentTools/{ProjectToolRunner*,ProjectToolEdits,DeploymentToolRunner,DiscussionToolRunner,ControlToolRunner*}.swift` | 2,697 | `go/internal/mcp/tools/{project,control,deploy,discussion}` | AI-05, AI-06, slices Lifecycle, Prototype, Cockpit, Deployments, Terminal, Workspace | ADAPT | M | `ControlToolRunnerTests` (5), with `ControlAgentChoiceHostTests.swift` checks |
| AI-08 | `Models/Remote/{RemoteProtocol,RemoteFraming,RemoteChannel,RemoteToolRequests,RemoteCommand,RemoteWorkspace,RemoteWorkspaceTools,RemoteToolBridge,RemoteBrowserRelay,RemoteTerminalConnection}.swift` | 1,386 | `go/internal/remote/wire`, `remote/channel`, `remote/work` | AI-06, core `proc`, `privatesocket` | ADAPT | L | `RemoteChannelHostTests` (1), `RemoteWorkspaceHostTests` (1 of 2, with `RemoteWorkspaceEndpointChecks.swift`) |
| AI-09 | `Models/Remote/{RemoteAssistantHost,RemoteHostController,RemoteProviderConfiguration,RemoteCodexContext,RemoteConnectionsStore,RemoteRelaySettings}.swift`; `Views/Remote/RemoteConnectionsView.swift` | 1,123 | `go/internal/remote/home`, `remote/store`, `ui/src/features/remote` | AI-08, core `secrets`, Terminal slice | ADAPT | M | `RemoteRelaySettingsHostTests` (2), `RemoteCodexContextHostTests` (1), `RemoteWorkspaceHostTests` (1 of 2) |
| AI-10 | `Models/Dictation/*.swift`; `Views/Dictation/DictationViews.swift` | 1,268 | `go/internal/dictation`, `ui/src/features/dictation` | core `secrets`, `settings`, shell (WebView2 microphone permission) | REDESIGN | M | `TranscriptionAndCallLogHostTests` (1 of 2), core `DictationLanguageTests` (1), `DictationInsertionTests` (1) |
| AI-11 | `Views/AI/*.swift`; `Views/Discussion/*.swift` | 1,792 | `ui/src/features/assistants`, `ui/src/features/discussion` | AI-01, AI-04, AI-05, UI shell | REDESIGN | M | none exist; new component tests |
| AI-12 | `tools/remote-relay/*` | 1,259 | nothing new in the relay; adds `go/tools/contract` (golden exporter reader and drift check, section 8) | none | REUSE | M | 19 Node tests in `tools/remote-relay/*.test.mjs`, run by `tools/tests/remote-relay-tests.sh` |

Notes on the split:
- AI-08 and AI-09 are below 1,500 lines on purpose. They face each other over one wire format, so two agents can work at once, and AI-09 can move to a later release without holding AI-08.
- Order: AI-01 first (contracts in one short session), with AI-12 beside it. Then AI-02, AI-03, AI-04, AI-10 in parallel. Then AI-05, AI-06, AI-08. Then AI-07, AI-09, AI-11.
- Parts inside units that are DEFER for the first Windows release: assistants installed only inside WSL (detect and explain, see 5.2), on-device speech (5.7).
- Parts that are DROP: the macOS `codesign` hints and the SIGKILL message of Cline (`P/ClineProvider.swift:33-45`), and `brew` commands as Windows advice (`ProviderHints.swift:17-34`; replace with winget or npm).

## 4. Public contracts to freeze (Go interface/type sketches for what other slices call; protocols in Swift -> Go interfaces; names of events)
AI-01 writes these files first; all other units and slices compile against them.

```go
package assist

type ToolID string // "claude","codex","cline","copilot","antigravity": persisted, never renamed (P/CLITool.swift)

// Port of AssistantProvider. Optional facets return nil. Order of List() is the menu order (P/AssistantProviderList.swift:5-11).
type Provider interface {
    ID() ToolID
    Info() Info // DisplayName, CompactName, BinaryName, Icon, VersionArgs, AuthStatusArgs, LoginArgs, InstructionFiles, SkillPath
    LoginState(stdout, stderr string) *bool
    Models() []Model            // reads disk: never on the UI goroutine
    ConfiguredModel() string
    Capabilities() Capabilities
    Interactive() Interactive   // FullAccessArgs, ContinueArgs, UpdateArgs, ModelFlag, AddFolderArgs, GoalPrompt, ParallelWork
    HasSession(dir string) bool
    Completion() Completion     // nil: the assistant is driven over ACP
    ACP() ACPSupport
    MCP() MCPRegistration
    MCPConfig() MCPConfigAdapter
    Usage() UsageSource
    Activity() ActivitySource
    Remote() RemoteSupport
    LiveModel() LiveModelSwitch
}

type Command struct {           // the ONLY way a CLI is started; never a shell string
    Exe     string
    Args    []string
    Files   []TempFile          // written before the start, removed after
    Env     map[string]string
}
type Interpreter int            // Posix, PowerShell, Cmd
func (c Command) ShellLine(i Interpreter) string // only for text typed into a terminal

package run
type Request struct {           // CLICompletion.Request
    Project, Prompt, System string
    Schema json.RawMessage
    ReadableFolder string; ExtraFolders []string; ReadsLinkedFolders, Subagents bool // default true
    Timeout time.Duration       // default 180 s; 0 = none
    Tool ToolID; Model, Effort, Label string
    AllowWeb bool; Images []string; ReadsAnswerText bool
}
type Result struct { Text string; Structured json.RawMessage; InputTokens, OutputTokens int; CostUSD *float64; Refused []Refusal; Assumptions []string }
type Activity struct { Kind ActivityKind; Text string; Count int } // read, search, run, webSearch, webFetch, thinking, writing, answerDelta
func Run(ctx context.Context, r Request, onDelta func(string), onActivity func(Activity)) (Result, error)
// Errors: ErrToolNotFound, ErrFailed, ErrTimedOut, ErrInvalidOutput as typed errors; context.Canceled for a cancel.

package op                      // AIOperation: the only package allowed to call run.Run
type Operation[In, Out any] struct { Name string; MaxRepairs int; Build func(In) run.Request
    Parse func(context.Context, In, run.Result, Attempt) (Out, error); Validate func(context.Context, In, Out, Attempt) error
    Repair func(RepairContext[In]) run.Request; OnResult func(run.Result); Runner run.Func }

package mcp
type Window interface {         // AgentToolWindow plus AgentControlWindow; the Workspace slice implements it
    ID() uuid.UUID; Root() string; Title() string; IsBlank() bool
    Features() FeatureTools; Deployments() DeploymentTools; Discussions() DiscussionTools
    Browser(ctx context.Context, tool string, args map[string]any) Reply
    Terminals() []Terminal; OpenTerminal(ToolID, resume bool) (Terminal, error); OpenFolder(path string) error; Focus() error
}
type Reply struct { Text string `json:"text"`; PNG string `json:"png,omitempty"`; IsError bool `json:"isError"` }
func (s *Server) Register(w Window); func (s *Server) Unregister(id uuid.UUID)
func (s *Server) ServersFor(window uuid.UUID, browser bool) []assist.MCPServer

package ask
func (q *Questions) Ask(ctx context.Context, d Draft, by Asker) (*Answer, error) // Cockpit and Terminal call it
func (q *Questions) Answer(id uuid.UUID, text string, place Place) bool
```

Events to the UI (typed, versioned snapshots, D13): `assist.choice.changed` (project key; replaces `ProjectAIChoiceDidChange`), `assist.models.changed`, `assist.probe.changed`, `assist.mcpServices.changed`, `assist.usage.changed`, `assist.activity.changed`, `ask.inbox.changed`, `jobs.changed`, `discussion.changed`, `discussion.live`, `remote.connections.changed`, `dictation.changed`.

Contract with the Terminal slice:
- Terminal calls `assist.InteractiveCommand(tool, model, continuing, windowID)`, which returns an update command (or none) and a run command. It decides itself how to run them in ConPTY.
- Terminal gives AI-04 and AI-06 a `TabProcess` for each tab: `Contains(pid uint32) bool`. On Windows this is membership in the tab's Job Object; on macOS and Linux it is ancestry.

## 5. macOS dependencies and the Windows replacement (each with file:line evidence)

### 5.1 How each assistant is started today (exact flags; all of these stay)
Background run, `P/ClaudeProvider.swift:195-227`, prompt on stdin, newline-delimited JSON on stdout:
```
claude -p --setting-sources "" --settings {"autoMemoryEnabled":false} --strict-mcp-config --disable-slash-commands
  --no-session-persistence --output-format stream-json --verbose --include-partial-messages
  --tools "Read,Grep,Glob,Agent[,WebSearch,WebFetch]"        (empty string when no folder and no web; no Agent when Subagents=false)
  [--mcp-config <json>] [--allowedTools WebSearch,WebFetch,mcp__markview_call__markview_ask,mcp__markview_call__markview_note]
  [--add-dir <folder>]... [--model m] [--effort e] [--system-prompt s] [--json-schema <json>]
```
`P/CodexProvider.swift:262-297`, prompt on stdin after a final `-`; the system prompt leads the prompt in `<instructions>`:
```
codex (--search | -c web_search="disabled") [-c agents.enabled=false] [-c mcp_servers.markview_call.{command,args,tool_timeout_sec,default_tools_approval_mode}=...]
  exec [-i image]... --sandbox read-only --skip-git-repo-check [--ephemeral] --json --color never -C <dir>
  [-m m] [-c model_reasoning_effort=e] [--output-schema <file>] -
```
The run keeps its session (no `--ephemeral`) only when it reads a folder and may use subagents. MarkView then deletes it with `codex delete --force <id>` (`CodexProvider.swift:266,303`).

`P/AntigravityProvider.swift:88-123`: `agy --input-format stream-json --output-format stream-json --sandbox --disable-slash-commands -p= [--add-dir <call folder>] --settings {"permissions":{"allow":[..],"deny":[..]}} [--model m] [--effort e] [--json-schema j] [--add-dir f]...`. The prompt is one line `{"event":"user","message":{"content":...}}`. The call server is passed as a temporary folder with `.agents/mcp_config.json`.

ACP, JSON-RPC 2.0, one JSON object per line on stdio (`ACPConnection.swift:154-174`):
- Cline: `cline --acp [--thinking e]`, then `session/set_mode` with `plan` (`P/ClineProvider.swift:26-30`).
- Copilot: `copilot --acp --no-auto-update --no-ask-user --disable-builtin-mcps --no-custom-instructions [--reasoning-effort e] [--additional-mcp-config <json>] --available-tools view grep glob [markview_call-markview_ask markview_call-markview_note]` (`P/CopilotProvider.swift:36-46`).
- Sequence: `initialize` (protocolVersion 1, no fs, no terminal), `session/new` (cwd, mcpServers), optional `session/set_mode`, optional `session/set_model` after a check against `models.availableModels`, `session/prompt`. Cancel sends `session/cancel` and ends the process 1 second later.
- MarkView answers only `session/request_permission`. Every other server request gets error -32601. Reads inside the readable folders, searches and MarkView's own call tools are allowed; everything else is refused (`ACPAssistant.swift:62-91`).

Interactive terminal (`Models/Workspace/AITerminalsController.swift:92-120`): `<exe> [continue args] [model] <full access args> [--add-dir ...] [MCP args]`; for Claude `<exe> update && ` goes in front.

| Assistant | Full access | Continue | MCP servers for the tab |
|---|---|---|---|
| claude | `--dangerously-skip-permissions` | `--continue` (only when a log exists for the folder) | `--mcp-config <json>` |
| codex | `--dangerously-bypass-approvals-and-sandbox` | `resume --last` | `-c mcp_servers.<toml name>.command/args/tool_timeout_sec` |
| cline | `--auto-approve true` | none | written to its settings file before the start |
| copilot | `--allow-all` | `--continue` | `--additional-mcp-config <json>` |
| agy | `--dangerously-skip-permissions` | `--continue` | written to its settings file before the start |

### 5.2 Finding and starting the CLIs on Windows
Today: an override from Settings, then `extraPATH` (split on `:`), `~/.local/bin`, Homebrew, `/usr/local/bin`, `~/.claude/local`, `~/bin`, `/usr/bin`, every nvm version, then `/bin/zsh -lc "command -v x"` (`AIAssistants.swift:194-263`). A file counts when it has the executable bit.

Replacement, in this order:
1. Override. `extraPATH` splits on `;` and newline on Windows, never on `:` (drive letters).
2. `%USERPROFILE%\.local\bin`, `%APPDATA%\npm`, `%LOCALAPPDATA%\Microsoft\WinGet\Links`, `%NVM_SYMLINK%`, Volta, fnm, pnpm and Scoop folders, then `%PATH%`. Per folder try `.exe` first, then `.cmd`. Never pick the extensionless npm script or the `.ps1`.
3. The user and machine PATH values in the registry. This replaces the login shell: it catches an install made after MarkView started.
4. Check `wsl.exe` only when nothing was found. Its list output is UTF-16LE. A hit is shown as "installed only inside WSL; install the Windows version", because config folders, paths and MCP commands would all cross the boundary. Running WSL installs is DEFER.

Shim rule: a `.cmd` file is never executed for a CLI. `locate.ResolveShim` parses the npm shim and returns its target: a native `.exe`, or `node.exe` plus the script. Reasons:
- `cmd.exe` limits a command line to 8,191 characters, while `CreateProcess` allows 32,767.
- Go's `os/exec` quotes arguments by the C runtime rules, not by the `cmd.exe` rules (golang/go issue 69939 is open). JSON arguments with `"`, `%`, `&`, `^` would break or become an injection.
- Killing `cmd.exe` can leave the real CLI running outside the caller's view.
An unknown shim format is an error with the path and the advice to set the path by hand; there is no fallback to `cmd /c`.

Command-line length: today system prompts, schemas and MCP JSON are arguments. Rules for Go on Windows:
- Claude: `--system-prompt-file`, `--settings <file>`, `--mcp-config <file>` (all documented). `--json-schema` has no documented file form, so it stays inline.
- Copilot: Assumption: `--additional-mcp-config` accepts `@<file>`; confirm with `copilot help`.
- Codex: `-c` values use TOML literal strings (`'C:\Program Files\...'`), so no double quotes or doubled backslashes are needed. Fall back to a basic string when the value holds `'`.
- `run` computes the UTF-16 length of the escaped command line and returns a clear error above 32,000.
- Temporary files live in a per-run folder below `%LOCALAPPDATA%\MarkView\run\`, removed on every exit path and swept at the next launch.

Terminal line on Windows: PowerShell 5.1 has no `&&`, and it damages embedded double quotes in native arguments. So no inline JSON is ever typed there. The update step is a separate command, or `; if ($?) { ... }`.

### 5.3 Process control
| macOS | Evidence | Windows |
|---|---|---|
| SIGTERM to the group, SIGKILL after 2 s | `CLICompletion.swift:425-433`, `ACPConnection.swift:54-61` | Close stdin, wait up to 2 s, then terminate the Job Object. There is no SIGTERM. Do not invent CTRL_BREAK handling before an experiment shows that a CLI reacts to it. |
| Exit by SIGKILL recognised | `ACPConnection.swift:82-86` | not applicable |
| Exit codes -1 (not started) and -2 (timeout) as sentinels | `AIAssistants.swift:374-388` | typed result fields; Windows exit codes can be any 32-bit value |
| `kill(pid,0)` liveness | `KeptSessions.swift:75-77`, `BrowserAgentTools+Client.swift:34-39` | `OpenProcess` plus the creation time, because Windows reuses process ids quickly |
| Parent chain through `sysctl` | `BrowserAgentTools+Client.swift:134-146`, `P/ProcessTree.swift:4-10` | Toolhelp snapshot, accepting a parent only when it was created before the child; prefer Job Object membership |
| Open files of a process (`proc_pidfdinfo`) to match a tab with its Codex rollout or Antigravity conversation | `P/ProcessTree.swift:31-56`, `P/AgentActivityLog.swift:111-137` | Restart Manager (`RmRegisterResources`, `RmGetList`) on the few newest candidate files gives the holding pids; test them with `TabProcess.Contains`. Fallback: newest log of the folder, without the model name (the Swift code already withholds the model in that case) |
| Working folder of a peer process | `BrowserAgentTools.swift:48-59` | see 5.4 |

### 5.4 Local MCP servers
Today the app binary itself is the MCP server: `App/DDEAppEntry.swift:35-83` checks the flags before any UI starts. The relay process speaks MCP on stdio and forwards each `tools/call` as one JSON line over a Unix socket; the app answers with one JSON line (`AgentToolServer.swift:124-161`). Request: `{"window","tool","arguments","token"}`. Reply: `{"text","isError","png"?}`.

Windows design:
- Ship a second, small console program `markview-cli.exe` (`go/cmd/markview-cli`). It serves every flag of section 2 plus `--remote-workspace-guard`, `--project-call` and `--diagnose`. The main program is a GUI-subsystem executable: typed in a console it prints nothing and the shell does not wait for it. The small program also starts faster and does not load WebView2. On macOS and Linux use the same second binary, so there is one code path.
- Named pipe `\\.\pipe\markview-browser-<pid>-<random>`; the owner-only DACL, remote clients rejected, first instance required. Clients discover it through `%LOCALAPPDATA%\MarkView\run\mv-browser-<pid>.json` (pipe name, token, process creation time), which replaces the listing of `mv-browser-*.sock`.
- Keep the 256-bit token and the constant-time compare from `PrivateSocket.swift`. The client also checks the user of the server process before it sends the token, because a pipe name can be claimed by another program.
- `GetNamedPipeClientProcessId` replaces `LOCAL_PEERPID`.
- Choosing the window. Swift trusts only the kernel: ancestors and working folder come from the peer, "never from request fields" (`AgentToolServer.swift:144`). On Windows: first ask every tab `Contains(peerPID)`; then the explicit window id; then, for an agent started outside MarkView, the working folder. Windows has no supported call for another process's working folder. The relay therefore sends its own. That value may choose among open windows of the same user, but it must never count as proof of a terminal identity (Cockpit gate, `markview_ask` asker, "an agent does not prompt itself").
- Waiting tools: `markview_ask` and `markview_cockpit_ask` have no time limit; all others get 120 s (`BrowserAgentTools+Client.swift:44`). `notifications/cancelled` closes the connection of that call, and the app withdraws the question (`AgentToolRelay.swift:27-34`).
- Path equality for "already registered" (`isCurrent`) must ignore case on Windows. An update of MarkView must cope with running relays that lock `markview-cli.exe`: rename the old file, write the new one.

Skill file: `--project-call <tool> '<json>'` (`ProjectAgentTools+CommandLine.swift:35-97`) does not survive PowerShell 5.1 quoting. Add `--project-call <tool> --stdin` and write the Windows skill text with that form.

### 5.5 Files written into the CLIs' own configuration
| CLI | File (under the home folder; the same relative path on Windows) | Written by | Switching off |
|---|---|---|---|
| claude | `~/.claude.json` `mcpServers` | `claude mcp remove/add --scope user <name> -- <exe> <flag>` | entry moved to `<support>/mcp-disabled-servers.json`, since Claude has no disabled flag (`P/ClaudeProvider.swift:128-182`) |
| codex | `~/.codex/config.toml` `[mcp_servers.<name>]` | `codex mcp remove/add`; browser server under `markview_browser` | `enabled = false`, line-preserving edit (`P/CodexTOMLMCPHelper.swift`) |
| cline | `~/.cline/data/settings/cline_mcp_settings.json` | direct JSON, checked at every start | `"disabled": true` |
| copilot | `~/.copilot/mcp-config.json` | direct JSON on Connect Agents | name in `disabledMcpServers` of `~/.copilot/settings.json` |
| agy | `~/.gemini/config/mcp_config.json` | direct JSON, checked at every start | `"disabled": true` |

Skills go to `.claude/skills/markview/SKILL.md`, `.codex/skills/markview/SKILL.md` and `.copilot/skills/markview/SKILL.md`. The registration itself is `Models/Browser/AgentBrowserRegistration.swift` (225 lines, Browser slice); it should move beside AI-01 in Go because it uses only AI-01 contracts.

`CLAUDE_CONFIG_DIR`, `CODEX_HOME` and `COPILOT_HOME` move these folders. Swift ignores them when it reads. Go resolves the home of each CLI through one function `ConfigHome(tool)` that honours them, on all systems.

### 5.6 Secrets
| Secret | Swift storage | Size | Windows |
|---|---|---|---|
| OpenAI key | Keychain service `com.markview.dde.openai`, account `apikey` (`WhisperClient+APIKey.swift:9-10`) | small | Credential Manager, generic, same names joined |
| Relay access key | service `MarkView remote relay access key`, account = normalised relay URL (`RemoteRelaySettings.swift:13-30`) | at most 1,024 bytes | Credential Manager |
| Saved remote connections | service `MarkView saved remote connections.<bundle id>`, account `saved-connections-v1`, one JSON array (`RemoteConnectionsStore.swift:37,51`) | up to 1,048,576 bytes | does not fit: Credential Manager holds 2,560 bytes per credential. Use a DPAPI-encrypted file (see section 10) |
| Claude sign-in (read only) | `~/.claude/.credentials.json`, else `/usr/bin/security find-generic-password -s "Claude Code-credentials" -w` (`P/ClaudeUsage.swift:33-45`) | | On Windows Claude Code documents `%USERPROFILE%\.claude\.credentials.json`; the file path alone is enough |
| Codex sign-in (read only) | `~/.codex/auth.json` | | same file. Assumption: Codex can also keep it in the system keyring; then the chip shows "signed out" |
| Copilot, Antigravity | MarkView asks the CLI and reads no token | | unchanged |

### 5.7 Dictation
| macOS | Evidence | Windows |
|---|---|---|
| `AVAudioRecorder`, 16 kHz mono 16-bit WAV, 600 s cap | `WhisperClient.swift:49,133-150` | The UI records with `getUserMedia` and an AudioWorklet, sends PCM chunks to Go, and Go writes the WAV. No cgo and no audio library is needed. The shell must handle WebView2's `PermissionRequested` for the app origin |
| `SFSpeechRecognizer` on device, used when no key is set | `OnDeviceSpeech.swift` | DEFER. Interface `dictation.Engine { Name(); Languages(); Transcribe(ctx, wavPath, lang) }`. First release: OpenAI engine only; without a key the button explains how to add one. Second step: a `whisper.cpp` command-line program as a separately downloaded engine, started through `proc`, after the person agrees to the model download |
| One recorder in the whole app (`WhisperClient.active`) | `WhisperClient.swift:45,129-130` | one owner goroutine; a new start cancels the old recording |
| System Settings hints in messages | `TranscriptionFailure.swift` | Windows wording (`ms-settings:privacy-microphone`) |

`WhisperClient.loadAPIKey()` is also used by Insight, Lifecycle and Presentation. The Go home for the key is `secrets.OpenAIKey()`, not the dictation package.

### 5.8 Other edges
- FSEvents on the log folders (`AgentUsageTracker.swift:276-298`): `ReadDirectoryChangesW` through the shared watcher, 5 s batching kept, and a 30 s fallback scan.
- `NSApplication` active and inactive notifications pause polling (`AgentUsageTracker.swift:97-106`): shell focus events.
- `NLLanguageRecognizer` with a 0.6 threshold decides the language of map diagrams (`DiagramAI+Prompts.swift:130-141`). Use a pure Go detector limited to the languages of `ActionOutputLanguage.options`; below the threshold return none, as today.
- Login opens a `.command` file in Terminal (`AIAssistants.swift:396-415`): open a MarkView terminal tab with the login command on every system. No external console is needed.
- `/dev/null` as an argument: `agy --log-file /dev/null` (`P/AntigravityProvider.swift:245,279`) and `copilot --log-dir /dev/null` (`P/CopilotUsage.swift:20`). Use `NUL` for the file and an empty per-run folder for the directory.
- `RemoteCommand` runs `/bin/zsh -l -c` (`RemoteCommand.swift:25`): on Windows run PowerShell with `-NoProfile -NonInteractive -EncodedCommand`, report `shell: powershell` in `describe()`, and force UTF-8 output. Offer Git Bash later as a setting.

## 6. Behaviour that is easy to break (exact limits, timeouts, orders, formats, regex, Unicode/UTF-16 offsets, sorting, date formats, path separators, line endings, file locking, race rules; file:line evidence)

Streams and parsing
- Line splitting must work on bytes. `CLICompletion.swift:475-479` decodes each chunk as UTF-8 before it joins them, so a character split across two chunks is damaged, and Swift treats `\r\n` as one character, so a CRLF stream would never split. Go: read bytes, split at `\n`, drop a trailing `\r`, flush the last line without a newline. Do not port the defect. Use no fixed scanner buffer: single lines can be many megabytes.
- A line that is not a JSON object is skipped silently. Codex `error` events are warnings and matter only when no answer came (`P/CodexProvider.swift:380-383`).
- Order of the outcome checks: cancelled, timed out, error message from the stream, non-zero exit, empty answer (`CLICompletion.swift:485-504`). stderr keeps the last 4,000 characters and the message shows the last 600. ACP keeps 3,000 and shows 400.
- "Characters written" counts Swift grapheme clusters. Use one helper `graphemes.Count` where a limit or a shown number depends on it (120, 600, 200, 24 and 400 in `ACPAssistant+Turns.swift:16-30`; 20,000 per argument; 40,000 per tool reply). Assumption: rune counting is good enough for progress numbers.

Limits and times
| What | Value | Evidence |
|---|---|---|
| Default run limit, discussion, diagram | 180 s, 900 s, 600 s | `CLICompletion.swift:79`, `DiscussionsHost.swift:68`, `DiagramAI.swift:213` |
| Independent runs side by side per action | 3 | `CLICompletion.swift:20` |
| ACP continuation turns, declines allowed, JSON restart candidates | 10, 2, 40 | `ACPAssistant+Turns.swift:16,30`, `ACPAssistant+JSON.swift:6` |
| MCP tool timeout given to the CLIs | 2,000,000 s (times 1,000 for Copilot, still below 2^31) | `P/AssistantMCP.swift:18` |
| Question wait | setting `assistants.questionWaitMinutes`, default 10, at least 1; none for `owner_only`, terminals and Cockpit steps | `AssistantQuestions.swift:52`, core `AssistantInbox.swift:73-75` |
| Question text, options, note | 2,000 characters, 8, 200 characters | core `AssistantQuestion.swift:33-34`, `AssistantInbox.swift:51` |
| Usage: tick, official poll, manual cooldown, backoff, log debounce, stale | 15 s, 5 min, 60 s, 5 to 30 min doubling, 30 s, 15 min | `AgentUsageTracker.swift:43-49` |
| Antigravity retry while signed out | 30 min | `P/AntigravityProvider.swift:273` |
| Usage colours, pace tolerance | 80 and 95 percent, 5 points | `P/AgentUsage.swift:58-59,77` |
| Activity counts as stopped; tail read from a log | 15 min; 256 KB; newest 6 files looked at | `P/AgentActivity.swift` (`staleAfter`), `P/AgentActivityLog.swift:156,160` |
| Control waits | default 30 s, at most 90 s; poll 150 ms | `ControlAgentTools.swift:248-249`, `ControlToolRunner.swift:273-279` |
| Local socket line | 32,000,000 bytes (browser server), 4 MiB (remote bridge) | `BrowserAgentTools+Client.swift:197`, `RemoteToolBridge.swift:92` |
| Remote: message, fragment, parts, queue, tool answer | 4 MiB, 1 MiB, 2 to 4 parts, 256 messages, 90 s | `RemoteProtocol.swift:133`, `RemoteFraming.swift:6-7,35`, `RemoteChannel.swift:81`, `RemoteToolRequests.swift:19` |
| Remote: heartbeat, dead peer, reconnect | 15 s, 75 s, 3 s (0.1 s after a session change) | `RemoteHostController.swift:84,111-113` |

`ACPAssistant.listModels` has no time limit (`ACPAssistant.swift:214-237`). Go adds 60 s and logs it as a deliberate difference.

Rules that protect the person
- A background run can never write. Keep every isolation flag, and keep a test that fails when one is missing from the argument list.
- Assistant children do not inherit `CLAUDECODE` and `CLAUDE_CODE_*` in terminals and remote commands (`RemoteCommand.swift:23`). `NO_COLOR` and `FORCE_COLOR` are removed only in terminals. Windows environment names ignore case.
- Changing the assistant for a run needs an explicit yes; button 0 stays with the chosen one (`AgentCapabilities.swift:92-121`).
- `by_user` gates in the project and control tools, the Cockpit gate before any tool family (`AgentToolServer.swift:216-223`), and "an agent does not prompt itself" (`ControlToolRunner+Agents.swift:60-62`).
- The usage reader sends a token only to its vendor, refuses redirects, stores nothing and never refreshes a token (`OfficialUsageClient.swift:7-43`, `P/ClaudeUsage.swift:47`). In Go set `CheckRedirect` to `http.ErrUseLastResponse` and no cookie jar.
- After a denied Keychain request there is no automatic retry (`AgentUsageTracker.swift:248-253`).
- A session noted in `KeptSessions` is deleted also after a cancel: the delete must not use the cancelled context (`KeptSessions.swift:97-102`). An id must match 1 to 64 ASCII letters, digits or `-`.

Paths
- Claude's project folder name exists in two versions. `P/ClaudeProvider.swift:100` replaces everything except ASCII letters and digits; `P/AgentActivityLog.swift:7` keeps all Unicode letters, so a Cyrillic folder finds no activity log through that second path. Use one function with the ASCII rule. Assumption: the CLI works per UTF-16 unit, and `C:\Users\a` becomes `C--Users-a`; confirm with a real run. Compare the result without case, because the drive letter can differ.
- `isInside` treats only a leading `/` as absolute (`ACPAssistant.swift:88`), and so does `RemoteWorkspace.resolve` (`RemoteWorkspace.swift:221`). Go: `filepath.IsAbs`, both separators, no case difference on Windows, symlinks and junctions resolved. Refuse `\\?\`, device names (`CON`, `NUL`), alternate data streams (`file:stream`) and drive-relative paths (`C:x`).
- A citation such as `path/File.swift:42` is split at the first `:` (`DiagramAI+Validation.swift`, `checkSource`). A Windows absolute path would break this; the prompt asks for project-relative paths with `/`, so normalise before the split.
- Antigravity finds a folder by a `file://` URI inside `workspace_uris` with a SQL `LIKE` (`P/AgentActivityLog.swift:76-87`). The form on Windows is unknown (`file:///C:/`, `file:///c%3A/`).

Files of other programs
- JSON written into CLI configuration has sorted keys and unescaped slashes. Go must keep numbers exact (`json.Decoder.UseNumber`), turn HTML escaping off, keep unknown keys, accept a UTF-8 byte order mark, and refuse a file that is not an object (`P/AssistantMCP.swift:212-226`).
- The Codex TOML helper turns CRLF into LF for the whole file (`P/CodexTOMLMCPHelper.swift`, `splitLines`). On Windows keep the line ending that the file has.
- These files are read and replaced without a lock, so a CLI that writes at the same moment can lose a change. In Go re-read just before the replace and retry when the content changed. On Windows a replace can also fail while the CLI has the file open: retry for up to 2 s, then show the error.
- Foreign SQLite databases: open with `mode=ro`, then `immutable=1`, busy timeout 300 ms (`P/SQLiteRead.swift:6-19`). Build a correct `file:` URI for a Windows path.
- Log files are read while the CLI appends. Go's `os.Open` on Windows shares reading and writing; check that it also permits the CLI to rename or delete.

Remote cryptography (must match byte for byte)
- Key: 32 random bytes. Endpoint token: HKDF-SHA256, salt = lower-case room UUID, info = `auth:home` or `auth:work`, 32 bytes, base64url without padding (43 characters) (`RemoteProtocol.swift:99-103`).
- Body: AES-256-GCM, `nonce(12) || ciphertext || tag(16)`, standard base64, additional data `MarkView/remote/v1/<lower-case room>/<sender role>` (`RemoteProtocol.swift:104-114`).
- UUIDs in JSON are upper case as Swift writes them; compare as values, never as text.
- A message is acknowledged (the cursor moves) only after its handler finished. A repeated tool call returns the cached result and never runs twice (`RemoteWorkspace.swift:71-94`; 32 MiB cache, 100,000 ids).

## 7. Persistent formats and protocols touched (paths, schema versions, field names)
`<support>` is `~/Library/Application Support` on macOS and, by the core slice's rule, one MarkView folder below `%LOCALAPPDATA%` on Windows.

| Path | Format |
|---|---|
| `<support>/MarkView/ai-calls.jsonl`, `ai-operations.jsonl` | one sorted-key object per line: `timestamp` (ISO 8601, whole seconds), `project`, `label`, `tool`, `model`, `effort`, `seconds`, `inputTokens`, `outputTokens`, `costUSD?`, `outcome`, `acceptance?`, `attempt?`, `rejectionReason?`. Never prompt or answer text |
| `<support>/MarkView/assistant-sessions/<tool>/<id>` | text: process id of the owner. Windows adds the creation time on a second line; read both forms |
| `<support>/MarkView/pending-questions.json` | `SchemaVersionedStore` schema 1, owner-only |
| `<support>/MarkView/mcp-disabled-servers.json` | `{"schema":1,"agents":{"claude":{"<name>":{...}}}}`, owner-only |
| `<support>/MarkView/RemoteWorkspaces/<24 hex>/` | `mcp.json`, `claude-settings.json`, `codex-context.json`; name = SHA-256 of device id, folder, tool and connection id joined by newlines |
| `.dde/discussions/<slug>/discussion.json`, `notes/NNN.md` | envelope `schema`, `updatedAt`, `data`; dates ISO 8601; `scope` is a project-relative path and must always use `/` |
| Settings keys | `project.ai`, `settings.cli.<tool>Model`, `settings.cli.<tool>Path`, `settings.cli.<tool>Models`, `settings.cli.extraPATH`, `settings.xray.<tool>Model`, `settings.usage.<tool>.hidden`, `settings.usage.<tool>.limit`, `mcp.services.<tool>`, `mcp.services.migrated.<tool>`, `browser.agentTools.<tool>`, `actions.outputLanguage`, `assistants.questionWaitMinutes`, `settings.whisper.model`, `settings.dictation.locale`, `remote.relayURL`, `remote.deviceID` |

- `settings.usage.<tool>.limit` is plain `JSONEncoder` output: `anchor` is a number of seconds since 2001-01-01 UTC, and `period` is Swift's enum form, for example `{"hours":{"_0":5}}` (`P/AgentUsage.swift:152-202`, `AgentUsageTracker.swift:204-206`). Go needs custom marshalling and a golden file.
- Pretty-printed Swift JSON has a space before the colon and escapes `/` as `\/` unless told otherwise. Files are equal in meaning, not in bytes. If the coordinator wants identical bytes for `.dde/`, the core slice must provide one Swift-style encoder.
- Discussion slugs keep Unicode letters and at most 6 parts (`Discussion.swift:101-108`). Go must refuse Windows reserved names (`con`, `nul`) by adding a suffix.
- MCP protocol version `2025-06-18`, or the version the client sends (`BrowserAgentTools.swift:175,204`); the remote server answers `2024-11-05` (`RemoteWorkspaceTools.swift:81`).
- Relay HTTP: `POST /v1/rooms`, `GET|POST /v1/rooms/<room>/session/<role>`, `GET|POST /v1/rooms/<room>/<role>`, `DELETE /v1/rooms/<room>`, `GET /healthz` (protocol 2), headers `Authorization`, `X-Registration-Token`, `X-MarkView-Session`. 409 means a new session, 410 means revoked, long poll 20 s. The relay stays JavaScript and serves both apps.
- Foreign files that are only read: `~/.claude/projects/**/*.jsonl`, `~/.claude/sessions/<pid>.json`, `~/.claude/settings.json`, `~/.codex/sessions/YYYY/MM/DD/*.jsonl`, `~/.codex/archived_sessions`, `~/.codex/models_cache.json`, `~/.codex/auth.json`, `~/.cline/data/db/sessions.db`, `~/.copilot/session-store.db`, `~/.gemini/antigravity-cli/conversation_summaries.db` and `brain/<id>/.system_generated/logs/transcript.jsonl`. The day folders of Codex use local time.
- Vendor addresses: `https://api.anthropic.com/api/oauth/usage` (header `anthropic-beta: oauth-2025-04-20`), `https://chatgpt.com/backend-api/wham/usage`, `https://api.openai.com/v1/audio/transcriptions`.

### Prompts and tool declarations as shared assets
Measured over all of `MarkView/Models`: 389 multi-line literals; 282 of them have 400 or more characters, 471,104 characters together, in 125 files. This count includes JavaScript and CSS, not only prompts. Folders of this slice hold 19 (AgentTools), 9 (AI), 2 (Discussion) and 1 (Remote) of the 282.

Proposal, compatible with D1 (the Swift tree stays the reference):
1. Go keeps prompt text in `go/assets/prompts/<domain>/<id>.md` with `{{name}}` places, and tool declarations in `go/assets/tools/<server>.json`. Both are embedded. No prompt text of more than one line is written inside Go code.
2. A manifest entry per asset names the Swift file, the literal's order in that file and the SHA-256 of its source text. A check in CI recomputes the hashes. A changed Swift prompt fails the build until the Go asset is reviewed.
3. A Swift test-only exporter calls the real builders with fixed inputs and writes the results as golden files; the Go tests compare exact text.
4. After parity Swift can read the same files. That step belongs to the owner.
5. Words such as "macOS", "this Mac" and `/Applications/...` become places (`{{os}}`, `{{computer}}`). At least 8 lines with such text exist in AgentTools, AI and Remote.

## 8. Test plan (which Swift tests port 1 to 1, which need a fake, which need golden files made by the Swift app, new Windows-only tests)
Many Swift test functions are long scripts with tens of checks, so a function count understates the work. Port each check as a Go subtest.

Port 1 to 1 (pure): `ProjectAIChoiceHostTests`, `AgentUsageParsingHostTests`, `SessionModelHostTests` (parsing part), `AgentActivityHostTests` (parsing part), `DiagramAIHostTests`, `AssistantQuestionsHostTests`, `DiscussionStoreChecks.swift`, `ProjectAgentCatalogHostTests.swift`, `ControlAgentToolsHostTests` (choosing windows and terminals), `TranscriptionAndCallLogHostTests`.

Need a fake CLI: `ACPContinuationHostTests`, `CLICompletionTimeoutHostTests`, `AssistantPipelineHostTests`, `AssistantProviderHostTests`, `AssistantExtensionHostTests`, `RemoteCodexContextHostTests`. The Python fixtures `Tests/Fixtures/assistant-acp-continuation.py`, `assistant-cli-timeout.py` and `assistant-provider-extension.py` start with `#!/usr/bin/python3` and use SIGTERM. Replace them with one Go test program `fakecli.exe` whose behaviour is chosen by flags; it also plays the npm shim target.

Need a fake service: `AgentMCPServicesHostTests` and `AgentMCPServicesLaunchHostTests` (temporary home), `BrowserAgentToolsHostTests` and `ProjectAgentToolsHostTests` (pipe server), `RemoteRelaySettingsHostTests` (fake secret store), `RemoteChannelHostTests` and `RemoteWorkspaceHostTests` (the real relay through `node tools/remote-relay/server.mjs`).

Golden files from the Swift app (exporter of AI-12, run once on the Mac by the owner, committed under `go/testdata/golden/05/`):
- the full argument list and stdin of every provider for a table of requests (folder, web, schema, effort, images, call server);
- `tools/list` and `initialize` of all five servers, and every guide topic;
- composed prompts: call instruction, ACP prompt, repair prompt, discussion prompt, diagram prompts, skill file;
- `strictSchema` results, Mermaid output, notice texts, usage formats;
- remote vectors: invitation code with a fixed secret, both tokens, one sealed body, fragment sequences;
- settings and store files listed in section 7.

New cross-language test: a Swift host with a Go work side, and the reverse, through one relay. Without a Mac runner, use recorded frames.

New Windows-only tests:
1. Shim resolver: npm `.cmd` for a script and for a native program, folders with spaces, `&`, `%`, `!`, Cyrillic names, and a path above 260 characters.
2. Argument round trip through `fakecli.exe`: empty string, quotes, trailing backslash, newline, JSON; plus the error above 32,000 characters.
3. Typed terminal lines in PowerShell 5.1, PowerShell 7 and cmd.
4. Job Object: a cancelled run leaves no grandchild; quitting the app ends all runs; a Codex session is still deleted.
5. Pipe access: a second Windows user is refused, a wrong token is refused, a pipe name claimed first by another program is detected, a stale discovery file with a reused process id is ignored.
6. `markview-cli.exe`: output when typed in a console, stdin end, UTF-8 without BOM, binary-safe stdout with no CRLF translation.
7. Configuration files with BOM, CRLF, an open handle in another process, and `CODEX_HOME` or `CLAUDE_CONFIG_DIR` set.
8. Remote guard: refuses `Bash`, `PowerShell` and every unknown tool name.

## 9. Risks and open questions (ranked; say what experiment settles each)
1. Codex background runs on Windows. The Windows sandbox has its own setup, partly with administrator approval, and this decides whether `--sandbox read-only` can read files at all without a prompt. Experiment: on clean Windows 10 and 11, run the exact command of 5.1 against a small folder, with and without sandbox setup, and read the `command_execution` items. If it fails, show a "set up the Codex sandbox" step in Settings; never fall back to a run without the sandbox.
2. Identity of an agent process. Parent chains are weak on Windows and there is no supported way to read a peer's working folder. If the Job Object test is wrong, an agent could act as another tab. Experiment: start each of the five CLIs in a ConPTY inside a job and check that the relay started by the CLI is a member of that job. Settle this before AI-06 starts.
3. The secret store limit (section 10) would lose saved remote connections. Settled by documentation; needs the coordinator's decision.
4. Quoting and length of arguments through `.cmd` shims. Experiment: Windows tests 1 to 3 on the first day of AI-01.
5. Stopping CLIs without SIGTERM. A hard stop can leave a Codex session, a lock file or a half-written log. Experiment: cancel 50 runs per CLI and look at its data folder.
6. Matching a tab with its log through the Restart Manager for Codex and Antigravity. Experiment: check that both CLIs keep the file open on Windows. If not, the tab shows no live model.
7. A sandboxed Codex command that calls `markview-cli.exe --project-call` can run as another Windows user, so the pipe refuses it. Experiment: call it from a Codex terminal with the elevated sandbox. The MCP server itself is started by Codex, not by a sandboxed command. Assumption: it therefore runs as the person.
8. The guard hook of Remote Assistants. Claude documents a hook form with `args` that starts an `.exe` without a shell, and Git Bash or PowerShell for the string form. Use the `args` form on Windows. The Codex form is unknown. If the guard cannot start, the session must not start.
9. Vendor formats change without notice (usage endpoints, log lines, ACP details). Versions named in the code: Codex 0.172, agy 1.5.18 to 1.5.20, Copilot 1.0.114, Claude Code 2.1.332. Keep parsers tolerant and record fixtures with the version in the name.
10. Quality of speech without a key. `whisper.cpp` speed on ordinary laptops is unknown. Experiment: a 60 s recording with the small and base models.
11. Open question for the owner: is Remote Assistants needed in the first Windows release? If one role is enough, the work side (AI-08) is the useful one, because the home side can stay on the Mac.
12. Open question for the owner: may the Windows app store its data below `%LOCALAPPDATA%` (not roaming)? Tokens and logs should not roam.

Sources used for Windows statements: [Claude Code setup](https://code.claude.com/docs/en/setup.md), [Claude Code credentials](https://code.claude.com/docs/en/team), [Claude Code flags](https://code.claude.com/docs/en/cli-reference), [Claude Code hooks](https://code.claude.com/docs/en/hooks), [Codex Windows sandbox](https://learn.chatgpt.com/docs/windows/windows-sandbox.md), [Go issue 69939](https://github.com/golang/go/issues/69939), [cmd.exe length limit](https://learn.microsoft.com/en-GB/troubleshoot/windows-client/shell-experience/command-line-string-limitation), [credential size limit](https://learn.microsoft.com/windows/win32/api/wincred/ns-wincred-credentialw), [Copilot CLI installation](https://docs.github.com/en/copilot/how-tos/copilot-cli/install-copilot-cli), [Antigravity installation](https://antigravity.google/docs/cli/install?authuser=6), [Cline on Windows, a third-party guide](https://www.codeagentswarm.com/en/guides/cline-cli-on-windows-and-linux). Statements about Job Objects, Restart Manager, pipe functions, PowerShell 5.1 quoting and the 32,767 limit come from general knowledge and were not looked up; the tests above cover them.

## 10. Objections to D1-D13, if any
- D9 needs an amendment. Windows Credential Manager stores at most 2,560 bytes per credential, while Swift allows 1,048,576 bytes for the saved remote connections. Decision asked for: the `secrets` interface gets two back ends on Windows, Credential Manager for small values and a DPAPI-encrypted file (current user) for larger ones, chosen by the package and invisible to callers. One credential per connection would also fit, but a list then has no atomic update.
- D8 needs three additions: a second console program (5.4), a discovery file instead of a socket folder listing, and a check of the server's user before the token is sent.
- D7 should say that a stop on Windows is "close stdin, wait, terminate the job". Code must not depend on a CLI cleaning up after itself.
- D12: files are compatible in meaning but not in bytes unless the core slice copies Swift's JSON layout (section 7). The word "byte compatible" should be limited to what is tested.
- D1: the prompt hash check needs no change in Swift. The golden exporter needs one new test-only Swift file and one run on a Mac, which the owner must allow.
- No objection to D2 to D6, D10, D11 and D13 from this slice.
