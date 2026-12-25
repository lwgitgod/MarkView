# MarkView in Go: specification

Status: draft for the owner's review, 2026-12-24. Reference: commit `70f9f3be` of the Swift app (version 7.78.0).

## 1. Goal

Rewrite MarkView in Go so that it runs on Windows 10 and Windows 11 first, and on macOS and Linux later. The Windows app must do what the Swift app does, open the same projects, and prove it with tests.

The work is finished when all of these are true:

1. Every Swift test function has a passing Go or TypeScript counterpart, or a written waiver that the owner approved.
2. A project written by the Swift app opens in the Go app, can be changed and saved, and opens again in the Swift app.
3. A signed installer works on a clean Windows 10 computer and a clean Windows 11 computer without administrator rights.
4. No row of the parity ledger is marked `todo` or `deferred`, except for the three units in milestone D (section 9).

## 2. What the project really is

The request described this as nearly a 1 to 1 translation. The measurements show that this holds for about one third of the code.

| Part | Swift lines | Files |
|---|---:|---:|
| `Packages/MarkViewCore/Sources` (logic and infrastructure) | 36,679 | 260 |
| `MarkView/Models` (application logic) | 169,099 | 991 |
| `MarkView/Views` (SwiftUI screens) | 55,421 | 289 |
| `MarkView/Bridge` and `MarkView/App` | 2,787 | 13 |
| **Code to replace** | **263,986** | **1,553** |
| Swift tests (package tests and tests hosted in the app) | 122,220 | 750 |

The project also has about 57,000 lines of its own page JavaScript, which is kept.

Every unit of work has one class. Lines are Swift lines of code to replace, without tests.

| Class | Meaning | Swift lines | Share |
|---|---|---:|---:|
| MECHANICAL | Pure logic, close to 1 to 1 | 80,836 | 31% |
| ADAPT | Same logic, but files, processes, Git or library behaviour differ on Windows | 113,353 | 43% |
| REDESIGN | SwiftUI or a macOS framework: a new design is needed | 65,217 | 25% |
| DEFER | Not in the first full Windows release | 4,079 | 2% |
| REUSE, NEW | Page scripts, test suites that are kept, and new work without a Swift source | 0 | 0% |
| DROP | Dead code | 501 | under 1% |

Four facts shape the design:

- **SwiftUI does not exist on Windows.** All 289 view files become React components.
- **The editor pages are web pages already.** The Markdown editor, X-Ray, data viewers, terminal page and discussion page keep their JavaScript.
- **The Swift tests need a Mac.** Swift for macOS apps does not build on Windows. The owner works on Windows, so GitHub's macOS runners produce the reference answers.
- **macOS and Linux are not free.** Embedded browser tabs use WebView2 on Windows. The other systems need their own browser driver later.

## 3. Documents and precedence

| File | Content |
|---|---|
| `SPEC.md` | This file: decisions, shared rules, corrections |
| `PLAN.md` | Phases, agent roles, gates, test proof |
| `COORDINATOR.md` | The prompt that starts the execution |
| `units.json` | 158 units with dependencies, milestone, size, status and source document. The coordinator schedules from it |
| `ownership.csv` | Every Swift source file, its line count and the one unit that owns it |
| `slices/01` to `slices/10` | Detailed specification per area, with file and line evidence |

When two documents disagree, the order is: `SPEC.md`, `units.json`, `ownership.csv`, `PLAN.md`, then the slice. The slices were written in parallel, so section 6 of this file corrects them.

## 4. Architecture

```mermaid
flowchart TB
  subgraph App["markview.exe (one Go process)"]
    UI["React shell<br/>Next.js static export"]
    PAGES["Existing editor pages<br/>in frames on a separate origin"]
    WIN["One window loop per window<br/>tabs, layout, session"]
    FEAT["Feature packages<br/>X-Ray, lifecycle, QA, Cockpit..."]
    AI["Assistant package<br/>5 command-line assistants"]
    CORE["Core packages<br/>proc, fsx, swiftjson, ipc, ptyx, semdb, secrets"]
    BD["BrowserDriver<br/>private WebView2 instances"]
  end
  CLI["markview-cli.exe<br/>MCP relay for the assistants"]
  UI <-->|"snapshots, signals, commands"| WIN
  PAGES <-->|"MessagePort envelope"| UI
  WIN --> FEAT --> AI --> CORE
  FEAT --> BD
  CLI <-->|"named pipe"| AI
```

### 4.1 Final decisions

| # | Decision | Notes |
|---|---|---|
| D1 | Go module at `go/` in this repository. One exact Go version, 1.26.10 to start | The Swift tree is the read-only reference |
| D2 | Wails v3 for windows, menus and dialogs. Pin 3.2.0 | Version 3.0.0 became stable on 2026-10-26. Wails is a Go framework that shows a web interface in a native window |
| D3 | React and TypeScript, Next.js static export, no server | The house stack. If the export does not work with several Wails windows in SPK-1, use Vite with the same React code |
| D4 | The existing pages run in frames on a **separate origin** and talk through a `MessagePort` only | Changed from "same origin". A script inside a document could otherwise call every Go function, including terminals. `book.html` is not a frame: it runs in a private browser instance, because printing needs the top document |
| D5 | SQLite through `modernc.org/sqlite`, no C compiler in the product build | Only one test job on Windows needs a C compiler: the race detector, which finds code that touches the same data at the same time |
| D6 | Terminals use ConPTY on Windows (the Windows pseudo console) through our own launcher | `os/exec` cannot attach a pseudo console or start a child inside a job |
| D7 | One `proc` package starts every child process, inside a Windows Job Object (a group of processes that Windows can end together) | Stop order: Ctrl+Break where the program has a console, close its input, wait, then end the job |
| D8 | Named pipes that only the current user can open | A second console program, `markview-cli.exe`, is the relay for the assistants. It speaks MCP, the protocol that lets an assistant use the tools of another program |
| D9 | `secrets` package: Credential Manager for small values, a file encrypted with DPAPI for larger ones | Credential Manager stores at most 2,560 bytes per entry. DPAPI is the Windows per-user encryption service |
| D10 | PDF files are printed by a private WebView2 instance. `pdfcpu` objects add links and bookmarks. Reading uses pdf.js | |
| D11 | `BrowserDriver` interface over the Chrome DevTools Protocol, with our own WebView2 child window | Used by browser tabs, QA, Prototype Studio, UI Studio and PDF |
| D12 | Files on disk are **equal in content**, not in bytes | Each app must read what the other wrote. Exact bytes are required only for front matter (the block of settings at the top of a Markdown file), `audit-rules.json`, cache key inputs, the Insight page and its policy, and research Markdown |
| D13 | One serial loop per window. Services for a whole project (journal, operations, evidence) exist once per project folder | Large page payloads travel by fetch, not by event |
| D14 | The Cockpit engine runs inside the Go process. It replaces Temporal, a separate workflow server that the Swift app starts, and the PostgreSQL database bundled with it | Needs the owner's yes, see section 10. The fallback is Temporal with SQLite |

### 4.2 Repository layout

```
go/
  cmd/markview/  cmd/markview-cli/
  internal/                 one package folder per unit, names in the slices
    contract/               shared types from CTR-01
    testkit/
  ui/                       React shell: app/, src/kit, src/lib, src/features/<name>
    tests/{pages,app,visual}
  web/{editor,overlay,shim} generated copy of the Swift app's pages plus patches
  oracle/                   Swift exporters and input cases
  testdata/golden/          reference answers, written only by the oracle workflow
  parity/<unit>.jsonl       one row per Swift test function
  tools/                    parity, testguard, archlint, shard, release, testrun
  build/windows/
```

## 5. Rules for all code

1. **Layers.** core, then `assist`, then features, then `workspace`. A lower layer never imports a higher one. `archlint` checks this. When a core package needs an assistant or a feature, such as the terminal in CORE-08, it declares the interface itself and the higher layer implements it.
2. **JSON that MarkView stores goes through `swiftjson`.** Go's own decoder accepts damaged files that Swift refuses, and the next save would then overwrite real data. `encoding/json` is forbidden for project files.
3. **Files are written only through `fsx`.** It replaces files atomically and retries when OneDrive or an antivirus program holds the file.
4. **Text rules live in `swiftcompat`.** It holds line splitting, character counts, UTF-16 offsets, natural sorting and the regular expression differences. No unit writes its own version.
5. **Line endings.** Every reader accepts Windows line endings. Every editor of an existing file keeps the line endings it found. Text sources are compared by the hash of the text with `\n` line endings.
6. **Paths.** Stored relative paths always use `/`. Comparison goes through `paths.Key`, which ignores case on Windows.
7. **Processes.** Never pass user text or JSON through `cmd.exe`. Find the real program behind an npm `.cmd` file and start that.
8. **Untrusted content** (web pages, prototypes, presentations, Insight pages) never shares an origin with the shell. Every Go method that the interface can call checks which window and page called it.
9. **Command policy.** The read-only list understands POSIX commands only. Anything that needs `cmd.exe` or PowerShell always asks the person until its own tested dialect says it is read-only.
10. **Prompts to the person do not stop the app.** After an answer, code finds its tab, file or run again by its identifier.
11. **Logs never contain** keys, request headers or document text.
12. One Swift file becomes one Go file with the same name in snake case, for MECHANICAL and ADAPT units. This keeps the review simple.

## 6. Corrections to the slices

### 6.1 Names used twice

| In a slice | Use this |
|---|---|
| `atomicfile` | `internal/fsx` |
| `projectpaths`, `project paths` | `internal/paths` |
| `schemastore`, `versioned store` | `internal/jsonstore` |
| `privatesocket`, `pipe` | `internal/ipc` |
| `fswatch` | `internal/watch` |
| `textx`, `ENG swiftcompat` | `internal/swiftcompat` |
| `poll`, `polling`, `deadline` | `internal/sched`, and `proc.Deadline` |
| `ai`, `AI operation slice` | `internal/assist/op` |
| `toolpath` | `internal/assist/locate` |
| `pty` | `internal/ptyx` |
| `ui/...`, `ui/src/...`, `web/tests/...` | `go/ui/src/features/...`, `go/ui/tests/...` |
| `internal/presentation` in CORE-10 | `internal/presentation/model`. BRG-08 owns `internal/presentation` |
| `internal/dictation` in CORE-10 | `internal/dictation/text`. AI-10 owns `internal/dictation` |
| `go/build/windows` in SHELL-16 and TST-08 | TST-08 owns the folder. SHELL-16 delivers the file type list and the app manifest as Go data |
| `go/web/tests` in BRG-03 and `web/tests/pages` in TST-05 | `go/ui/tests/pages`. TST-05 owns the harness, BRG-03 owns the subfolder `editor` |
| `go/ui/src/contract` in SHELL-01 | CTR-01 creates it. SHELL-01 owns it after the freeze |
| `go/ui` scaffold in SHELL-03 | TST-01 creates the empty project, so that `tsc` can run before the freeze |
| `go/tools/testrun` in TST-05 | TST-01 creates it. TST-05 and TST-06 add their commands |
| `internal/pagehost` in CORE-09 | BRG-02 owns it. CORE-09 only registers the terminal page |

### 6.2 Ownership

- `MarkView/Views/Shared` belongs to SHELL-03, not to CORE-09.
- `PrototypeSchemeHandler` and `PrototypeScreenshots` belong to QA-19.
- **CORE-12 is new.** Nobody owned password storage. It creates `internal/secrets` with `Get`, `Set`, `Delete` and `OpenAIKey`, the two Windows stores of D9, and a fake for tests. Values never appear in errors or logs.
- **CORE-13 is new.** It creates `internal/shellpick`, see 6.3.
- **ENG-03 is split** to remove a circular dependency. ENG-03A holds text diff, process graph and outline. ENG-03B holds the pull request workflow files and waits for ENG-05.
- **SHELL-08 is split** so that milestone A has complete terminals. SHELL-08A holds `AITerminalsController`, `AssistantNotifier` and `PDFCitationCoordinator`. SHELL-08B holds the browser host, page clips and document translation.
- **Two shared Go packages.** ENG-06 to ENG-11 write into `engine/organism`, and ENG-12 and ENG-13 into `engine/audit`. There, ownership is by file and not by folder: each Swift file of `ownership.csv` gives one Go file. CTR-01 writes one stub file for each unit, `stub_<unit>.go`, and only that unit may edit and finally delete it.
- CORE-11 and XRAY-18 are dead code. No agent works on them. Their rows in the parity ledger get waivers.
- QA-00 is replaced by SPK-2 and SPK-4.

### 6.3 Which shell runs a command on Windows

The slices gave three different answers. This is the rule:

| Kind of command | Shell |
|---|---|
| Stored project operations and deployment commands | `PlanShell` of slice 07, section 5: Windows override, script type, POSIX syntax to Git Bash, plain commands to `cmd.exe` |
| `package.json` scripts and UI Studio dev servers | `cmd.exe`, as npm does, plus support for `NAME=value command` |
| Commands for an SSH host | POSIX on the remote side |
| The interactive terminal tab | The person's setting, then PowerShell 7, Windows PowerShell, `cmd.exe` |

`System32\bash.exe` is never chosen by itself, because it starts WSL. `proc.ProjectShell` is removed. The rule is the core package `internal/shellpick`, written by the new unit CORE-13, because terminals, project operations and deployments all need it.

### 6.4 Page host

Slice 03 describes frames on the same origin. Keep its message envelope, sequence numbers, handshake, payload tokens and shim duties. Change the origin:

- SPK-1 chooses a **fixed** second origin, because browser storage belongs to an origin and must survive a restart. A random port is not acceptable for storage.
- The shell checks `event.origin` against that second origin, and `event.source` against the frame it created.
- If a second origin is impossible, the fallback is the same origin with the Wails runtime removed from frames and a caller check in every Go method. The hostile frame test must pass in both cases.

### 6.5 Installer

With D14 the installer contains no PostgreSQL and no Temporal programs. It contains `markview.exe` and `markview-cli.exe`. If the owner refuses D14, section 7 of slice 10 applies as written.

## 7. Swift behaviour to fix and not to copy

These were found by reading the code, and a second agent checked each one against the source. None was reproduced by running the app. Each fix goes into `go/KNOWN_DIFFERENCES.md` with a test.

| # | Behaviour in the Swift app | In Go |
|---|---|---|
| 1 | **Command policy treats some changing commands as read-only.** `CommandRules+System.swift:50` compares whole flags, so `curl -XDELETE <url>` does not match `-X`. `sort` is on the always-read-only list, although `sort -o` writes a file | Parse attached flag values. Ask for both, and for `date -s` and `hostname <name>` (slice 01, section 6). Fix the Swift app too |
| 2 | "Close All", "Close Others" and "Close to the Right" close tabs without asking about unsaved text (`TabsController+Closing.swift:71-95`) | Ask once for all documents, as `closeDocuments` does |
| 3 | Some Git calls lose file names with non-ASCII letters, because Git quotes them. Examples: `ArchitectureScanner+Files.swift:64`, `ChangeSource.swift:197`. The main status view is correct | Call Git with `-z` or `core.quotePath=false` |
| 4 | In the modules view, an import of a Go package may point to a different file of the package each time (`ImportResolver.swift:73-75`) | Choose the first file by name |
| 5 | Files with Windows line endings are read as one line in several scanners | Rule 5 of section 5 |
| 6 | Each window has its own lifecycle lock. A second window may write a false "aborted" record while the first window still completes its change | One journal service per project (D13) |
| 7 | PDF export of an Insight page looks broken: the probe reads values that the page never exposes (`PDFExporter.swift:162-171`) | Ask the frame for its content by message |

## 8. Contracts

Section 4 of each slice contains the Go interfaces that other units use. The unit CTR-01 turns all of them into Go packages that compile, with functions that return "not implemented", fakes for tests, and generated TypeScript types. It applies section 6 first.

In `units.json`, `needs` means "must be merged first". `contracts` means "only the frozen interface is needed". This is what allows screens and features to be built at the same time.

After the freeze, a contract may gain fields or functions. Any other change needs the coordinator, who checks every user of the contract.

## 9. Milestones

| Milestone | What a person can do on Windows | Units | Swift lines |
|---|---|---:|---:|
| **A. Workspace** | Open files and folders, edit Markdown, view code, data and PDF files, search, use real terminals, start assistants in them, use Git and GitHub, install and update | 55 | 50,762 |
| **B. Understand and specify** | X-Ray, code audit, research, Insight, features and bugs, project operations, assistants with MCP tools, browser tabs, PDF export and books, dictation | 57 | 118,139 |
| **C. Build and prove** | Prototype Studio, UI Studio, QA with video, Cockpit, deployments, presentations, remote assistants | 43 | 90,505 |
| **D. Later** | QA of native applications, eight extra welcome scenes, macOS and Linux packages | 3 | 4,079 |

The Swift lines of the four milestones plus 501 dropped lines add up to 263,986. The milestones are release points. They are not a strict order of work: units of B and C start as soon as their own dependencies are merged. A menu entry whose feature is not merged yet is hidden, for example New Project in milestone A.

## 10. Decisions for the owner

The plan uses the default if there is no answer. Answers to the first three are needed before work starts.

| # | Question | Default |
|---|---|---|
| 1 | May agents push branches and open pull requests on GitHub? The macOS reference answers and the Windows checks run there | **No default: a yes is required** |
| 2 | Where does the work live: in a fork, or in `t-boris/MarkView` on a `go-port` branch, if Boris agrees? | A fork with `go-port` as its default branch. GitHub starts scheduled and manual workflows only from the default branch |
| 3 | May the in-process engine replace Temporal and PostgreSQL in Cockpit (D14)? | Yes |
| 4 | Who signs the Windows app: which company or person, in which country? The identity check takes business days | Unsigned test builds until this is known |
| 5 | Should Go fix the seven Swift defects of section 7? | Yes |
| 6 | Ctrl+W closes the tab and not the window? | Yes |
| 7 | Remote assistants in milestone C? | Yes, work side first |
| 8 | Support for assistants installed only inside WSL? | No. Detect them and explain |
| 9 | "Save Page as PDF" uses print layout instead of screen layout? | Yes |
| 10 | App data in `%LOCALAPPDATA%`, which Windows does not copy between computers? | Yes |

## 11. Main risks

| # | Risk | What settles it |
|---|---|---|
| 1 | A second WebView2 inside a Wails window: focus, keyboard, scaling, menus drawn behind it | SPK-2, before any browser work |
| 2 | Tests are ported in name only | Parity ledger by check name, mutation tests, tests written by another agent (PLAN section 5) |
| 3 | The Swift app cannot be built on a GitHub macOS runner for reference answers | TST-04 proves it with two cases on the first day |
| 4 | Assistants behave differently on Windows: stopping, sandbox, `.cmd` files, identity of a process | SPK-3 with all five assistants |
| 5 | Windows line endings change hashes, diffs and "stale" marks | `swiftcompat`, and every Git test runs with both settings |
| 6 | Saves fail or conflict in OneDrive folders. This checkout is in one | SPK-5 with 10,000 saves |
| 7 | One heavy document freezes the terminals, because frames share one thread | SPK-1 measures it. The page design allows moving the editor out |
| 8 | Contracts change after many agents started | CTR-01 finishes before feature work starts |

Nothing in this specification was run on Windows. Each slice marks its guesses with "Assumption:".
