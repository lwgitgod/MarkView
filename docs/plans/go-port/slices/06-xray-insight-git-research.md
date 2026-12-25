# 06 Architecture X-Ray, Insight, Git and GitHub, Research

All paths are relative to the repository root. `A/` stands for `MarkView/Models/Architecture/`, `I/` for `MarkView/Models/Insight/`, `G/` for `MarkView/Models/Git/`, `R/` for `MarkView/Models/Research/`, `H/` for `MarkViewHostedTests/`. Line numbers were read from the scratch copy `/tmp/mv`. That copy disappeared near the end of the work, so the final check of paths and cited lines was made by reading the mounted original.

## 1. What it does (max 15 lines, behaviour visible to the person)
- X-Ray tab: a map of the project without AI (folders, files, imports, documents, tests, complexity, bug history), drawn by the existing page. "Analyze" asks the assistant to name groups, describe the deployment and annotate the Book.
- Automatic analysis: after 60 seconds without a file change the project is scanned again; the assistant runs at most once every 15 minutes and only up to 5,000 source files.
- Code view with traced scenarios, process maps with cited source, "I need to understand" answers, AI filters and importance ratings.
- Folder X-Rays (one tab per folder), a Development view (what changed since a baseline), and the Code Organism view.
- PR X-Ray: this checkout against its base, a branch comparison in both directions, a comparison with a commit chosen by calendar day, or a GitHub pull request; with links added and removed, workflow impact, AI review, findings, chat and GitHub actions.
- Code viewer: AI margin notes, freshness from blame, go to definition, find usages, questions about a selection.
- Recursive Insight: AI pages about a folder of Markdown, with deep dives, breadcrumbs and a standalone ZIP export.
- Git tab: status, stage, commit, push, pull, branches, worktrees, history, diffs. GitHub (opt-in): pull requests, issues, Actions with logs, publishing a project to GitHub.
- Research: a mind map stored as a Markdown file that grows while the assistant works; expand, correct, investigate, draw, translate and report; follow-ups and comments on research documents.

## 2. Size (files, lines, per sub-folder; measured by command)
Measured with `find ... -name '*.swift' | xargs wc -l`.

| Folder | Files | Lines |
|---|---|---|
| MarkView/Models/Architecture | 129 | 20,320 |
| MarkView/Views/Architecture | 4 | 662 |
| MarkView/Models/Insight | 27 | 4,372 |
| MarkView/Models/Git | 26 | 3,484 |
| MarkView/Views/Git | 14 | 3,379 |
| MarkView/Models/Research | 45 | 7,985 |
| MarkView/Views/Research | 1 | 256 |
| Total | 246 | 40,458 |

Reused page code that this slice feeds, under `MarkView/Resources/Editor/js/` (measured with `wc -l` per name prefix): `markview-architecture*` 28 files, 5,833 lines; `markview-organism*` 104 files, 30,829 lines; `markview-process*` 5 files, 1,133 lines; `markview-insight*` 5 files, 1,533 lines; `markview-research-map*` 12 files, 3,728 lines. Class REUSE, owned by the editor slice.

Findings that shrink the work (grep over the slice): there is no use of JavaScriptCore and no use of NaturalLanguage. The only embedding code is an unused OpenAI HTTP client.

## 3. Port units
Exclusive ownership; the 18 rows add up to all 246 files and 40,458 lines. Go module root is `go/`; packages below are under `go/internal/`.

| Unit ID | Swift source | Swift lines | Creates | Depends on | Class | Difficulty | Tests to port |
|---|---|---|---|---|---|---|---|
| XRAY-01 | `A/ArchitectureModel.swift`, `A/ArchitectureScanner*.swift`, `A/ImportResolver.swift`, `A/ModulesViewBuilder.swift`, `A/CodePathTags.swift`, `A/ProjectChangeWatcher.swift`, `A/XRayCluster.swift`, `A/XRayDigest.swift`, `A/StructuralIndexer*.swift` | 2,814 | `xray/arch` (types, freeze first), `xray/scan`, `xray/cluster`, `xray/digest`, `index/structural` | `proc`, `textx`, `filetype`, `fswatch`, `semdb`, XRAY-02 (Book builder call) | ADAPT | L | No direct XCTest. `H/XRayLogicalViewHostTests.swift` (1), `H/EditorProjectHostTests.swift` (4, one runs the scanner), `H/SemanticDatabaseIndexerChecks.swift` (named checks), `H/GraphPerformanceProbe.swift` (6). Golden files needed, see section 8 |
| XRAY-02 | `A/BookBuilder*.swift`, `A/BookAnnotator*.swift`, `A/XRayContent*.swift` | 1,888 | `xray/book`, `xray/outline` | `xray/arch`, `textx`, `atomicfile` | MECHANICAL | M | `H/XRayBookStructureHostTests.swift` (1), `H/XRayBookAnnotatorHostTests.swift` (named checks), `H/XRayContentHostTests.swift` (1) |
| XRAY-03 | `A/CodeArchitecture*.swift`, `A/CodeSequence.swift`, `A/LogicalView.swift`, `A/ProcessGraph*.swift`, `A/ProcessDiscovery.swift`, `A/ProcessTranslation.swift` | 2,260 | `xray/codemodel`, `xray/logical`, `xray/process` | `xray/arch`, XRAY-02, `ai`, core `processgraph` | MECHANICAL | M | `H/CodeArchitectureHostTests.swift` (3), `H/ProcessGraphHostTests.swift` (11), `H/XRayLogicalLayoutHostTests.swift` (1) |
| XRAY-04 | `A/ArchitectureStore*.swift`, `A/ArchitectureHost.swift`, `A/StreamedRefresh.swift`, `A/SemanticDatabase+Architecture.swift` | 2,705 | `xray/store` | XRAY-01, 02, 03, `ai`, `semdb`, core `autoanalysis` | ADAPT | L | `H/XRayOwnershipHostTests.swift` (4), `H/XRayEdgeCancellationHostTests.swift` (1), `H/XRayProjectSwitchHostTests.swift` (2), `H/SemanticDatabaseHostTests.swift` (1, architecture part) |
| XRAY-05 | `A/Change*.swift`, `A/HistoricalBaseline.swift`, `A/PRWorkflowImpactRunner*.swift`, `A/WorkflowQALinkStore.swift`, `A/TextDiff.swift`, `A/ProjectChangeReview*.swift` | 3,473 | `xray/change`, `xray/changescan`, `textdiff` | XRAY-09, XRAY-10, `xray/arch`, core `prworkflow`, `qa` (scenario list), `ai` | ADAPT | L | `H/XRayChangeDiffHostTests.swift` (1), `H/XRayChangeSourceHostTests.swift` (1), `H/XRayHistoricalBaselineHostTests.swift` (1), `H/XRayComparisonHostTests.swift` (1), `H/XRayComparisonHistoryHostTests.swift` (named checks), `H/XRayReviewOwnershipHostTests.swift` (1), `H/PRWorkflowImpactHostTests.swift` (3), `H/TextDiffHostTests.swift` (1), `H/ProjectChangeScannerHostTests.swift` (1), `H/EditorChangeReviewHostTests.swift` (1) |
| XRAY-06 | `A/XRayFilterStore*.swift`, `A/XRaySearch.swift`, `A/UnderstandingAnswer.swift`, `A/ImportanceRater.swift`, `A/FilterSearch.swift`, `A/CodeExplainer.swift` | 2,569 | `xray/filters`, `xray/explain` | XRAY-02, 04, 09, `ai`, `settings` | ADAPT | M | `H/XRayFilterOwnershipHostTests.swift` (1), `H/XRayUnderstandingHostTests.swift` (1), `H/XRayCodeOwnershipHostTests.swift` (3) |
| XRAY-07 | `A/CodeOrganismStore*.swift`, `A/Organism*.swift`, `A/Development*.swift` | 2,293 | `xray/organism`, `xray/development` | core `organism`, XRAY-01, XRAY-05 (`changescan`), `fswatch` | ADAPT | M | `H/CodeOrganism*.swift` and `H/Development*.swift`: 24 files, 5,260 lines, 29 functions |
| XRAY-08 | `A/CodeAndXRayCoordinator*.swift`, `A/XRayCommand*.swift`, `A/XRayScope.swift`, `A/CodeXRayHost.swift`, `A/CodeNavigation*.swift` | 2,318 | `xray/coordinator`, `xray/command`, `codenav` | XRAY-04 to 07, window composition, `projectops` | ADAPT | M | `H/XRayCommandHostTests.swift` (1), navigation part of `H/XRayCodeOwnershipHostTests.swift` |
| XRAY-09 | `G/GitClient*.swift`, `G/GitStatusModel.swift`, `G/SSHHostAliases.swift`, `G/GitHubProfile.swift`, `G/GitHubClient.swift` | 1,475 | `gitx` (runner, status, branches), `github/runner`, `sshalias` | `proc`, `settings`, `atomicfile`, `toolpath` | ADAPT | L | `H/XRayGitStatusHostTests.swift` (1), `H/GitHubRemoteProfileHostTests.swift` (2), `H/GitTaskOwnershipHostTests.swift` (1) |
| XRAY-10 | `G/GitHubClient+*.swift`, `G/GitHubConnection.swift`, `G/GitHubIssueModel.swift`, `G/GitHubItem.swift`, `G/GitHubModels.swift`, `G/GitHubPublisher*.swift`, `G/GitHubPullRequestModel.swift`, `G/GitHubRunModel.swift`, `G/GitHubStore*.swift`, `G/GHJobLog.swift`, `G/GHWorkflowFile.swift` | 2,009 | `github` | XRAY-09, core `polling`, `notify`, `ai` | ADAPT | M | GitHub part of `H/FeatureFlowGitHubCheckoutHostTests.swift` (1). `GHJobLog` and `GHWorkflowFile` have no test of their own: add table tests |
| XRAY-11 | `I/InsightCache.swift`, `I/InsightArchiveExport.swift`, `I/InsightArchiveExporter.swift`, `I/InsightHTMLTemplate*.swift`, `I/InsightTreeSnapshot.swift`, `I/InsightModels.swift` | 1,568 | `insight/model`, `insight/cache`, `insight/page`, `insight/export` | `atomicfile`, embedded assets | ADAPT | M | `H/InsightTemplateHostTests.swift` (1), `H/InsightPageHostTests.swift` (1), archive checks of `H/InsightCoordinatorArchiveChecks.swift` |
| XRAY-12 | `I/GraphRAG*.swift`, `I/InsightSession*.swift`, `I/InsightCoordinator.swift`, `I/SemanticUsage.swift` | 2,667 | `insight` | XRAY-11, `ai`, `semdb`, window composition | ADAPT | M | `H/InsightCoordinatorHostTests.swift` (1), `H/InsightExploreHostTests.swift` (2) |
| XRAY-13 | `R/ResearchDocument*.swift`, `R/ResearchMapDocument.swift`, `R/ResearchMapRules.swift`, `R/ResearchMapParsing.swift`, `R/ResearchMapWriting.swift`, `R/ResearchMapOperations.swift`, `R/ResearchMapSnapshot.swift`, `R/ResearchMapImages.swift`, `R/ResearchMapExport.swift`, `R/ResearchMapApply.swift`, `R/ResearchMapRun.swift`, `R/ResearchMapClaims.swift`, `R/ResearchClaimVerifier.swift` | 2,839 | `research/doc`, `research/rmap`, `research/verify` | `frontmatter`, `textx`, `atomicfile` | MECHANICAL | M | `H/ResearchDocumentHostTests.swift` (1), `H/ResearchMapDocumentRulesHostTests.swift` (1), `H/ResearchMapExportHostTests.swift` (1), `H/ResearchMapImagesHostTests.swift` (1), `H/ResearchMapStreamHostTests.swift` (1) |
| XRAY-14 | `R/ResearchJob*.swift`, `R/ResearchMapController*.swift`, `R/ResearchMapDeepResearch.swift`, `R/ResearchMapDrawJobs.swift`, `R/ResearchMapInquiryPrompts.swift`, `R/ResearchMapJobs.swift`, `R/ResearchMapOutputJobs.swift`, `R/ResearchMapPrompt.swift`, `R/ResearchMapRunDriver.swift`, `R/ResearchPrompt*.swift`, `R/ResearchScope.swift`, `R/ResearchSettings.swift` | 3,469 | `research` | XRAY-13, 15, `xray/scan` (list files), `ai`, `diagramai`, window composition | ADAPT | M | `H/ResearchMapControllerHostTests.swift` (1), `H/ResearchMapDeepResearchHostTests.swift` (1), `H/ResearchMapWebHostTests.swift` (1, page checks) |
| XRAY-15 | `R/ResearchMapReport*.swift`, `R/ResearchMapTranslation*.swift` | 1,677 | `research/report`, `research/translate` | XRAY-13 | MECHANICAL | S | `H/ResearchMapReportRulesHostTests.swift` (1), `H/ResearchMapTranslationHostTests.swift` (1) |
| XRAY-16 | `MarkView/Views/Git/*.swift` | 3,379 | UI `ui/src/features/git`, `ui/src/features/github` | XRAY-09, 10, UI kit | REDESIGN | L | None in Swift. New component tests plus Playwright over a fake backend |
| XRAY-17 | `MarkView/Views/Architecture/*.swift`, `MarkView/Views/Research/ResearchViews.swift` | 918 | UI `ui/src/features/changes`, `graph-creator`, `research` | XRAY-05, 14, `diagramai`, UI kit | REDESIGN | S | `H/EditorChangeReviewHostTests.swift` (view behaviour) |
| XRAY-18 | `I/EmbeddingClient.swift` | 137 | nothing | none | DROP | S | none |

Order that gives the most parallel work: freeze `xray/arch`, `gitx`, `github/runner` and the AI request type on day one. Then XRAY-01, 02, 09, 11, 13, 15 run at the same time; then 03, 10, 12, 14, 07; then 04, 05, 06; last 08, 16, 17. The two UI units can start against recorded snapshots as soon as section 4 is frozen.

## 4. Public contracts to freeze
Who calls into this slice (grep of type names outside the four folders): `GitHubClient` is used by 12 files of `MarkView/Models/Lifecycle`, 2 of `Cockpit`, 1 of `Deployments`, 2 of `Workspace` and 3 view files; `GitHubStore` by 3 files; `GitClient` by 9 files; `ChangeSource` by 1 file of `Audit`; `ArchitectureScanner` by 1 file of `Models/Workspace`; `ResearchJobs` by 2; `InsightSession` by 7.

```go
// xray/arch: JSON names equal the Swift property names. No omitempty on required fields (see section 6.3).
type Node struct { ID string `json:"id"`; Parent *string `json:"parent,omitempty"`; Kind, Name string; Path, Language *string; LOC int `json:"loc"`; Files int `json:"files"`; /* ... */ }
type Edge struct { Source, Target, Kind string; Weight int; Label, Evidence *string }
type View struct { ID string; Nodes []Node; Edges []Edge }
type Snapshot struct { Views []View; Coverage map[string]CoverageEntry; Metrics map[string]FileMetrics; /* 20+ fields */ }

// xray/scan
type Progress func(phase string, done, total int)
func Run(ctx context.Context, root string, p Progress) (Result, error)
func ListFiles(ctx context.Context, root string) ([]string, error)   // used by research, codenav, book
func LooksLikeCodeProject(root string) bool

// gitx: the only package that builds a git command line
type Runner interface {
    Run(ctx context.Context, dir string, o Options, args ...string) (Result, error) // argv, never a shell
}
type Options struct { Interactive bool; Stdin []byte; Timeout time.Duration; MaxBytes int64; KillOnOverflow bool }

// github/runner: gh for one folder, with its profile
type Output struct { Status int; Stdout, Stderr string }
func Execute(ctx context.Context, root string, git bool, timeout time.Duration, args ...string) Output

// xray/store: ArchitectureHost becomes this interface for the parts (review, filters, processes, organism)
type Host interface {
    Snapshot() *arch.Snapshot; Project() string; ProjectRoot() string; RootPath() string
    Busy() bool; ProcessView(ctx context.Context, view string) *arch.View; Outline(path string) *outline.Outline
    Commit(next arch.Snapshot); Show(next arch.Snapshot); AnswerCache(root string) string
    Bump(); SetError(msg *string); SetStatus(text *string); BeginRun() int; EndRun(token int)
    AssistantCall(ctx context.Context, r ai.Request, call int, fresh bool) (map[string]any, error)
}
```
Swift protocols that become Go interfaces, one to one: `ArchitectureHost` (`A/ArchitectureHost.swift:7`), `CodeXRayHost` (`A/CodeXRayHost.swift:7`), `ResearchHost` (`R/ResearchMapController.swift:25`), `InsightHost` (`I/InsightCoordinator.swift:12`). The window slice implements the last three.

Messages from the pages stay as they are in `MarkView/Resources/Editor/js/bridge-contract.json`, channel `bridge`: `arch` (the action enum is the list of XRayCommand names), `code`, `researchMap`, `insightIframeReady`, `insightDeepDiveClicked`, `insightBreadcrumbClicked`, `insightRequestSave`, `insightRequestUp`, `insightRequestRegenerate`, `insightRequestCustomDeepDive`, `insightRequestExploreAll`, `insightRequestRetrySection`. `mainFrameOnly` must be enforced by the shim, because `researchMap` changes files and starts jobs.

Calls from the app into the pages, with the coalescing that must be kept (`MarkView/Bridge/WebViewBridge+Commands.swift`, `MarkView/Views/Workspace/EditorCoordinator+Architecture.swift`):

| Page function | Payload | Coalescing |
|---|---|---|
| `window.showArchitecture(obj)` | `ArchitecturePayload` (`A/ArchitectureStore+Payload.swift:74`) | debounce 30 ms, and a newer one cancels the one being prepared |
| `window.setArchitectureProgress(obj)` | progress only | throttle 250 ms, latest |
| `window.setProcessState(root, obj)` | `ProcessGraphStore.State` | debounce 8 ms |
| `window.setOrganismState(root, obj)` | `CodeOrganismStore.State` | debounce 16 ms |
| `window.setOrganismContentSearch(root, obj)` | content search | none |
| `window.setDevelopmentState(root, obj)` | `DevelopmentSession.State` | debounce 60 ms |
| `window.setCodeNotes(obj)`, `window.onCodeNavEvent(obj)` | viewer notes, navigation | AI answer text at most every 150 ms (`A/CodeNavigationStore.swift:262`) |
| `window.mvResearchMapSet(documentID, obj)` | map snapshot | run batches at most every 0.4 s (`R/ResearchMapRunDriver.swift:45`) |
| `window.loadInsightSkeleton`, `updateInsightSection`, `setInsightError`, `setInsightStatus`, `releaseInsightBlobs` | Insight | per delta |

Proposed Wails events to the React shell, each a versioned snapshot `{rev, data}`: `git.state`, `github.lists`, `github.run.<id>`, `github.issue.<id>`, `github.pr.<id>`, `github.publish`, `changes.review`, `research.jobs`, `insight.tab`. Large page payloads (`showArchitecture`, `setOrganismState`) should not travel inside an event: Go stores the encoded bytes under a one-time id, the shim fetches `/__mv/payload/<id>` from the same origin and calls the same page function. This keeps the page unchanged and avoids a second quoting pass, which the Swift comment names as the reason for `callAsyncJavaScript`.

## 5. macOS dependencies and the Windows replacement

| Swift dependency (evidence) | Windows and cross-platform replacement |
|---|---|
| `/usr/bin/env git ...` (`A/ArchitectureScanner+Files.swift:14`, `G/GitClient+Process.swift:23`), `/usr/bin/env GIT_TERMINAL_PROMPT=0 git` (`A/ChangeSource.swift:15`), `/usr/bin/git` (`G/GitHubClient.swift:73`) | `gitx` resolves `git.exe` once: setting, PATH, then `%ProgramFiles%\Git\cmd\git.exe` and `%LocalAppData%\Programs\Git\cmd\git.exe`. Environment assignments move into the process environment. A missing git is a visible state, not an empty answer. Two different git binaries are used today on macOS; the port uses one |
| `gh` search on a `:` separated PATH, file name `gh` (`G/GitHubClient.swift:35`) | Split with `filepath.SplitList`, look for `gh.exe` with PATHEXT rules. Replace the text "Install it with `brew install gh`" (3 places in `G/` and `MarkView/Views/Git/`) by an install hint per system (`winget install GitHub.cli`) |
| `/usr/bin/zip` in the staging folder (`I/InsightArchiveExporter.swift:79`) | Go `archive/zip`, written to `<dest>.tmp` and renamed. Entry names always with `/` and the UTF-8 flag. The timeout formula (120 s plus 1 s per 2 MiB) is no longer needed; cancellation is a context check per file |
| FSEvents (`A/ProjectChangeWatcher.swift:44`, latency 3 s; `MarkView/Models/Shared/ProjectChangeMonitor.swift`, latency 1.0 s) | Shared `fswatch` package: `ReadDirectoryChangesW` on the root with subtree on Windows. A buffer overflow counts as "something changed". Reproduce the 3 s coalescing in Go. Prefix match must ignore case and accept both separators |
| `fileResourceIdentifier` as part of the unchanged test (`A/ProjectChangeReview.swift:126`) | Size and modification time first; volume serial and file index only for binary or over 8 MiB files, because asking for the index opens every file on Windows |
| `NSRegularExpression` (105 pattern sites counted in the four model folders) | See 6.1 |
| CryptoKit SHA-256 | `crypto/sha256` |
| `SQLite3` C API (`A/SemanticDatabase+Architecture.swift`) | `semdb` over modernc.org/sqlite |
| `applyingTransform(.toLatin)` for file names (`R/ResearchDocument.swift:28`) | No Go standard equivalent. Ship a small table for Cyrillic and Greek that matches ICU output, use NFD plus mark removal for Latin, and accept a different slug for other scripts. The slug only names a new file, so a difference does no harm |
| `localizedStandardCompare` (`A/ProjectChangeReview.swift:60`), `compare(.caseInsensitive, .numeric)` (`A/BookBuilder+Book.swift:29`) | One `textx.NaturalLess`: case-insensitive, digit runs by value, byte order as the last rule |
| `UNUserNotificationCenter` (`G/GitHubStore+Polling.swift:57`) | `notify` package with a Windows toast. Identifier `run-<databaseId>` stays the deduplication key |
| `NSWorkspace.open`, reveal in Finder, `NSPasteboard`, `NSSavePanel`, `NSOpenPanel` (`A/CodeAndXRayCoordinator+Documents.swift:46`, `I/InsightCoordinator.swift:249`, `MarkView/Views/Git/GitView+Status.swift:395`) | `shell` package: open URL only for http, https and mailto; `explorer.exe /select,<path>`; Wails clipboard and dialogs |
| `gh auth login` through a `.command` file with zsh (`MarkView/Views/Git/GitHubSettingsSection.swift:193`) | Open the app's own terminal tab running `gh.exe auth login --web --git-protocol https --scopes repo,workflow,read:org`, with `GH_CONFIG_DIR` set and `GITHUB_TOKEN` removed in its environment. No script file |
| `~/Library/Caches/MarkView/pull-requests`, `.../organism` (`A/ChangeSource.swift:182`, `A/OrganismSourceResolver.swift:93`) | `os.UserCacheDir()`, that is `%LocalAppData%\MarkView\...`. Names inside are the same |
| `WKWebView` without JavaScript for GitHub HTML (`MarkView/Views/Git/GitHubIssueDocument.swift:119`) | An `iframe` with `srcdoc`, `sandbox="allow-same-origin"` and without `allow-scripts`, a `<base href="https://github.com/">`; the parent listens for clicks and opens links outside |
| `Bundle.main` copy of vendor files (`I/InsightCache.swift:357`) | `embed.FS` copy to `_assets/`; same flat layout with `fonts/` below |
| `DispatchQueue.concurrentPerform`, `OSAllocatedUnfairLock` (`A/ArchitectureScanner+Metrics.swift:82`) | Worker pool with `runtime.GOMAXPROCS(0)` workers and results by index |
| `Calendar`, `DateFormatter` (`A/HistoricalBaseline.swift:52`) | `time.Date(y, m, d, 0,0,0,0, time.Local)` and the next calendar day, never plus 24 hours. Import `time/tzdata` |
| Keychain for the OpenAI key (`I/EmbeddingClient.swift:121`) | `secrets` package. The only callers are `MarkView/Views/Workspace/DDESettingsView.swift:100` and `:171` (load and save key); point them to `secrets` and drop the file |

Git and gh on Windows, rules for `gitx` and `github/runner`:
1. Every read-only call runs with `-c core.quotepath=off -c color.ui=false`, `--no-optional-locks` and `GIT_PAGER=cat`. Add `-c core.longpaths=true` to all calls.
2. `GIT_TERMINAL_PROMPT=0` does not stop Git Credential Manager from opening a window. Background calls (`A/ChangeSource.swift:166`, all of `github/runner`) also set `GCM_INTERACTIVE=never`, empty `GIT_ASKPASS` and `SSH_ASKPASS`, and, when no command is set, `GIT_SSH_COMMAND=ssh -o BatchMode=yes`. Push and pull that the person starts (`G/GitClient+Operations.swift:61`) must allow the credential window; this is better than on macOS, where standard input is closed and the call fails.
3. Never change `core.autocrlf`. Working copy text may have CRLF while `git show` and `git diff` return LF, so a byte comparison between disk and blob is wrong on Windows. See 6.4.
4. Command line limit is 32,767 characters on Windows. `git add -- <all files>` in `G/GitClient+Operations.swift:147` and `G/GitHubPublisher+Publish.swift:75` must use `--pathspec-from-file=- --pathspec-file-nul` (git 2.25 or later). Issue, pull request and review bodies (`G/GitHubClient+Issues.swift:34`, `G/GitHubClient+PullRequests.swift:53`) must use `--body-file -`; commit messages `-F -`.
5. The credential helper line `!"<gh>" auth git-credential` (`G/GitHubPublisher.swift:128`) is run by the `sh` of Git for Windows: write the path with forward slashes inside the quotes.
6. `GIT_SSH_COMMAND` from a profile is `ssh -i <key> -o IdentitiesOnly=yes` without quotes (`G/GitHubProfile.swift:50`). Quote the path and use forward slashes.
7. Git may refuse a folder owned by another user ("dubious ownership"). Show git's own words and never write `safe.directory`.
8. Text of git and gh is parsed in English: "nothing to commit" (`G/GitClient+Operations.swift:55`), "HTTP 404" and "HTTP 409" (`G/GitHubPublisher+Check.swift:117`, `:156`). Set `LC_ALL=C.UTF-8` for parsed git calls, and use `git diff --cached --quiet` for the first case.
9. Start processes without a console window (`CREATE_NO_WINDOW`), and never resolve `git` from the current folder.
10. SSH aliases: read `%USERPROFILE%\.ssh\config` and `%ProgramData%\ssh\ssh_config`; the Swift code reads `~/.ssh/config` and `/etc/ssh/ssh_config` (`G/SSHHostAliases.swift:20`). `Include` with a drive letter is absolute. Limits stay: 64 files, depth 8. Write a small matcher for `*`, `?` and `[]`, because Go `path.Match` treats `/` differently from `fnmatch` with flag 0.
11. `gh` keeps its default configuration in `%AppData%\GitHub CLI` on Windows. Profiles stay at `~/.config/gh-profiles/<name>/`, marker file `.ghprofile`, file `profile.env` with `GHP_TOKEN` and `GHP_SSH_KEY`.

## 6. Behaviour that is easy to break

### 6.1 Text model: Swift Character, UTF-16, ICU
- Swift treats CR LF as one Character, so `text.split(separator: "\n")` does not split CRLF text. The source says so itself (`A/CodeExplainer.swift:7`). The slice has 37 such calls. For program output with LF this is harmless; for files it is a defect that becomes common on Windows: `requirements.txt`, `go.mod`, `Cargo.toml` (`A/ArchitectureScanner+Dependencies.swift:43`), `lcov.info` (`A/ArchitectureScanner+Metrics.swift:121`), the SSH configuration (`G/SSHHostAliases.swift:93`), `profile.env` (`G/GitHubProfile.swift:101`), and every line of a diff of a CRLF file (`A/ChangeDiff.swift:28`, `:46`, `:117`). Decision: Go splits on LF and drops one trailing CR. Golden files with CRLF input will differ from Swift on purpose; list them as accepted differences.
- `editorLines` (CRLF, CR and LF each end a line, empty lines kept) is the line count of every node, note and citation. Put it in `textx.EditorLines` and use nothing else for line numbers.
- Offsets are UTF-16: function ranges (`A/ArchitectureScanner+Complexity.swift:99`), `Location.column` (`A/CodeNavigation.swift:101`). The JavaScript pages also count UTF-16. Convert at the boundary with one helper.
- Limits counted with `.count` are grapheme clusters: map titles 120, evidence 600, descriptions 4,000 or 8,000 in a run, anchors 60, commit subjects 60. Use a grapheme library such as `rivo/uniseg`, or titles with emoji and combining marks will be cut differently and the map file will change between the two apps. An icon must be exactly one grapheme with emoji presentation (`R/ResearchMapRules.swift:93`).
- Swift compares strings by canonical equivalence: a decomposed and a composed "é" are equal, also as dictionary keys. Go compares bytes. Normalise to NFC when a name from a document link is looked up in the file list; keep the original spelling for opening the file.
- ICU `\w`, `\b`, `\d` and `\s` are Unicode; Go RE2 is ASCII. Translate `\w` to `[\p{L}\p{M}\p{N}_]`, `\s` to an explicit class. ICU multi-line `^` and `$` also stop at CR, U+2028 and U+0085; normalise line ends first.
- Seven pattern sites use lookahead or lookbehind, which RE2 cannot compile: `A/ArchitectureScanner+Documents.swift:66`, `A/CodeNavigation.swift:180`, `:198`, `:199`, `:218`, `:232`, `R/ResearchMapReport+Checks.swift:65`. Prefer a hand check of the neighbour rune; use `dlclark/regexp2` with a match timeout only for the definition pattern of `CodeNavigation`.

### 6.2 Scanner limits and order
- File list: `git ls-files -co --exclude-standard -z`; a path is dropped when a folder of it is in `skippedDirectories` (20 names, `A/ArchitectureScanner.swift:48`). An empty git answer falls back to a walk, where hidden folders except `.github` are skipped (`A/ArchitectureScanner+Files.swift:28`). Read at most 512 KiB per file; larger code files are reported as `tooLarge`. `.min.`, `.bundle.` and `.bundled.` names are `generatedBundle`.
- History: `git log -n 20000 --format=>%ct US %s --name-only --no-renames --relative`; co-change uses the last 3,000 commits, ignores commits with more than 25 files and weighs a pair `1/(folders-1)`.
- Defect to fix, not to port: these two `git log` calls and `git ls-files --others` in `A/ChangeSource.swift:197` have no `-z` and no `core.quotepath=off`. I ran the same commands on a small test repository with git 2.43: a file named in Cyrillic letters is printed as an octal escape in double quotes. Such files therefore get no history, no co-change weight and are missing from the untracked part of a comparison.
- Defect to fix: `ChangeDiff.headerPath` (`A/ChangeDiff.swift:7`) neither decodes quoted names nor removes the tab that git adds after a name with a space (seen in the same test). `UnifiedDiffPaths.swift` in the core package handles both. Use the core parser for all of `xray/change`.
- Complexity: 1 plus decision points of the innermost function; nested functions keep their own points; `complexFunctions` counts values above 10; the opening brace may be at most 6 line breaks away (`A/ArchitectureScanner+Complexity.swift:164`). `maxFunctionName` is the first function with the highest value: Swift `max(by:)` replaces its result only when a later value is strictly greater.
- Documents mention a folder only when it holds at most 25 source files (`A/ArchitectureScanner+Documents.swift:125`).
- Random order in Swift that Go must make fixed: `ImportResolver.file(in:)` takes the first element of a Set (`A/ImportResolver.swift:73`), so a Go package import points at a different file in every launch; choose the smallest path. The same holds for `sourcePath(reported:)` (`A/ArchitectureScanner+Metrics.swift:115`) and for the order of `edges` (`A/ModulesViewBuilder.swift:23`); sort edges by source, target, kind.

### 6.3 Louvain grouping
- The algorithm is in `A/XRayCluster.swift:153`: nodes in index order (unit paths sorted), at most 20 rounds per pass, a move needs a gain above the best one by more than 1e-12, ties keep the current or lower community, communities are renumbered by first appearance. Fine level: the first with at most 70 communities. Coarse level: the last at or after it with at least 3.
- It is called deterministic, but the sums of node degrees, of the total and of aggregated weights walk a Swift Dictionary (`:187`, `:207`, `:224`), whose order changes per launch. The weights (`1 + log2(w)`, `2/(n-1)`, 0.5) are not exact, so the last bits can differ. In Go store neighbours in slices sorted by index and add in that order.
- Do not use fused multiply-add: write `float64(x*y)` before adding, so amd64 and arm64 give the same groups.
- The ids `c1..cn` and `s1..` enter the prompt and the stored assignments. A different grouping means one new assistant run, not corrupt data.

### 6.4 JSON, dates and signatures
- Swift synthesised decoding fails when a non-optional key is missing, even when the property has a default value. `FileMetrics` needs `functions`, `maxFunctionComplexity` and `complexFunctions`; `ArchitectureSnapshot` needs `metrics`, `components`, `assignments`, `overrides`, `logicalDraft`, `ratings`, `deploymentHints` (`A/ArchitectureModel.swift:68`, `:182`). Go must always write them, must write `[]` and `{}` and never `null` for lists and maps, and must leave out absent optionals.
- Dates differ by place. In `arch_meta` the encoder has no date strategy (`A/SemanticDatabase+Architecture.swift:46`), so `codeModel.analyzedAt`, `codeSequences[].createdAt`, `codeCoverage.computedAt` and process dates are seconds since 2001-01-01 as a number, while the rows `scannedAt` and `enrichedAt` are seconds since 1970 as text. The folder X-Ray file and all page payloads use ISO 8601 with whole seconds. Provide two Go date types.
- Signatures: scan signature part is `path:size:seconds` joined with NUL into SHA-256, first 12 bytes as hex (`A/ArchitectureScanner.swift:179`). Outline signature is `size-milliseconds`, with milliseconds from a truncated Double (`A/XRayContent.swift:59`). Rounding differences only cause a cache miss.
- Process sources are hashed as raw bytes (`A/ProcessGraphSource.swift:111`) and compared with blobs (`A/PRWorkflowImpactRunner+Revisions.swift:206`). With `core.autocrlf=true` the disk hash never equals the blob hash. In Go compute a second hash after CRLF to LF conversion and accept either; keep writing the raw hash so the Swift app still reads it.
- `JSONSerialization` escapes `/` as `\/`; the cache key uses it (6.5).

### 6.5 Caches and their keys

| Cache | Key | Swift cache in Go |
|---|---|---|
| `.dde/cache/xray/<32 hex>.json` | SHA-256 of tool, model, system prompt, prompt, schema JSON (sorted keys) and context, joined with U+0001 (`A/ArchitectureStore+AssistantCall.swift:103`) | Readable when Go reproduces the schema text byte for byte, else a miss. Code analysis and traces add the scan signature, so they hit only on the same checkout |
| `.dde/cache/xray/terms-<24 hex>.json` | SHA-256 of `terms` U+0001 criterion in lower case (`A/FilterSearch.swift:22`) | Readable. An answer cache reader must skip these names |
| `.dde/cache/xray-content/<24 hex>.json` | SHA-256 of the absolute file path (`A/XRayContent.swift:66`) | Machine bound: a miss on another computer. Keep the key on macOS and Linux; on Windows use the path relative to the project with `/` |
| `.dde/xray-folders/<24 hex>.json` | SHA-256 of the folder scope (`A/CodeAndXRayCoordinator+XRayTabs.swift:15`) | Readable |
| explain cache `<24 hex>.json` | SHA-256 of the project path of the file (`A/CodeExplainer.swift:412`), content hash inside | Readable; stale when the content hash or language differs |
| `arch_reviews` table | SHA-256 of the full diff text (`A/ChangeReviewStore+Review.swift:25`) | Readable while the diff bytes are equal. Turning off path quoting changes the diff text for non-ASCII names, which costs one new review |
| User cache `pull-requests/<12 hex>/PR-<n>-<10 hex>/` | SHA-256 of the root path | Never shared |
| `.markview-insight/` | One per workspace; root node id is a UUID made from SHA-256 of the absolute folder or file path (`I/InsightCache.swift:224`) | The tree is ignored on another path (`I/InsightSession+Cache.swift:19`); pages are dropped when `pagePolicy` differs |

The rule for all of them: a file that does not decode is a miss with one log line, never an error dialog, and it is replaced only by an atomic write.

### 6.6 Runs, leases and timing
- One run flag per store: `beginRun` returns a token and `endRun` with an old token does nothing (`A/ArchitectureStore.swift:173`). After every wait the code checks cancellation and that the root is still the same. In Go: one goroutine owns the store, work returns messages carrying the token.
- Saves are chained so snapshots reach disk in commit order (`A/ArchitectureStore+Persistence.swift:14`). Stages that run side by side change only their own part (`update`, same file `:29`).
- Scheduler constants: 60 s, 900 s, 5,000 files (`Packages/MarkViewCore/Sources/MarkViewCore/AutoAnalysisScheduler.swift`). `requestRun` sets the last change to a time in the distant past; use a Boolean or the zero time with care. Setting `xray.autoAnalyze` defaults to true.
- Automatic pipeline order: stored snapshot, scan, outlines, size cap, staleness, assistant probe, code analysis, traces (`A/ArchitectureStore+Automatic.swift:87`). A cancelled run commits nothing.
- Development view: organism diff after 5 s of quiet; change review rescan 2 s after an event; Insight 5 sections at once per node, 10 MB per node, 50 MB per session, 2 MB per page; research 3 lines of inquiry at once; assistant side by side limit 3 (`MarkView/Models/AI/CLICompletion.swift:20`).
- GitHub polling: 30 s while a run is active, 300 s otherwise, paused in the background; issue search waits 350 ms; `gh` output limit 64 MiB; `gh` never starts while `settings.github.enabled` is false.

### 6.7 Git parsing
- Status is `--porcelain=v2 -z --branch --untracked-files=all --ignored=matching`; a rename record is followed by its old path as its own NUL field. Folder urgency order is fixed in `G/GitStatusModel.swift:127`.
- `cat-file --batch` is read 30 objects at a time with exact byte counts and a full-length check (`A/PRWorkflowImpactRunner+Revisions.swift:124`); keep stdout as bytes. Swift decodes it to a String first, so a file that is not valid UTF-8 shifts the counts and falls back to `git show` per file. Go does not need the fallback for that reason.
- Comparison by date: all commits of local branches, committer time, local time zone, half-open day interval; no `--since`. A commit id must be 40 or 64 lower-case hex digits before it reaches a command line (`A/HistoricalBaseline.swift:32`).
- The merge or rebase marker is looked up in `.git` only when it is a folder (`G/GitClient+Refresh.swift:115`), so a linked worktree shows nothing. Use `git rev-parse --git-path MERGE_HEAD` in Go.
- `.gitignore` additions read the file and append LF lines (`G/GitClient+Operations.swift:167`); keep the existing line ending style.

### 6.8 Paths from pages, models and git on Windows
`XRayCommand.file` (`A/XRayCommand.swift`), `openSource` (`R/ResearchMapController+Actions.swift:168`), `readRepoFile` (`R/ResearchClaimVerifier.swift:47`), `existsIn` (`R/ResearchJobs.swift:170`), `isSafeRelativePath` (`A/PRWorkflowImpactRunner+Revisions.swift:67`) and `materialize` (`A/ChangeSource.swift:233`) reject only a leading `/` and `..`. On Windows also reject backslashes, any `:` (drive or alternate stream), UNC prefixes, reserved device names, and parts that end in a dot or space. Use one function `safepath.Join(root, rel)` built on `filepath.IsLocal` and `os.Root`. A repository made on Linux can hold names Windows cannot create; `materialize` must then use an encoded name and still show the real one. Citations `path:line` stay relative with `/`.

### 6.9 Research map file
- Writer and parser are in `R/ResearchMapWriting.swift` and `R/ResearchMapParsing.swift`. Fixed points: section order Question, Map, Connections, Nodes, then unknown sections verbatim; two spaces per outline level; property order tags, color, icon, image, number, shape, width, height, visual, layout, position; connection arrow U+2194; evidence line `- [Label] text`, then a space, U+2014, a space and the source. The source is what follows the last such dash; in a line without source the dash is replaced by U+2013.
- Output is LF. The parser accepts CRLF. A file saved by a Windows editor therefore turns to LF on the first app write; keep this, because both apps compare whole texts.
- A front matter that is not lossless makes the file unreadable for changes (`R/ResearchMapParsing.swift:17`); nothing is overwritten.
- One writer: `ResearchMapController.update` puts the change on the tab text, or on the disk text when the tab has no unsaved edits and the disk is newer (`:128`).
- `created` and the file name use `FeatureStore.today`, an ISO formatter without a time zone, so the date is UTC, not local (`MarkView/Models/Lifecycle/FeatureStore.swift:245`).
- Run limits: research 60 nodes, depth 3, 12 children; develop 24, 2, 12; continuation 40, 3, 12; planned branch 12, 2, 5; a stream line over 60,000 characters without a break is dropped.
- Pictures: 6,000,000 bytes, type from the first bytes, names of ASCII letters, digits, `-` and `_`, at most 48 characters, `-2` and so on for a clash. Add the reserved Windows names.

## 7. Persistent formats and protocols touched

| Path | Format |
|---|---|
| `.dde/state.db` | Tables `arch_nodes`, `arch_edges`, `arch_coverage`, `arch_metrics`, `arch_meta`, `arch_reviews` (DDL in `MarkView/Models/Shared/SemanticSchema+StructureTables.swift:142`). `arch_nodes` order is `rowid` order and carries the reading order of the Book. A save deletes and rewrites five tables in one `BEGIN IMMEDIATE` transaction. `arch_edges` has the key (view, source, target, kind) and no `evidence` column, so evidence is lost on save today |
| same database | `modules`, `documents`, symbols, relations and the full-text index written by `StructuralIndexer`. Ids are 32-bit FNV-1a in hex without leading zeros (`A/StructuralIndexer.swift:267`). `documents.file_path` and `modules.path` are absolute paths of the computer that wrote them; Go must compute paths from the id and never trust these columns |
| `.dde/xray-folders/*.json` | `ArchitectureSnapshot`, ISO 8601 dates |
| `.dde/cache/xray`, `.dde/cache/xray-content`, `.dde/cache/explain` | see 6.5 |
| `.dde/organism/` | `snapshots`, `sources`, `recordings`, `boundaries`, `trace-mappings.json`; types belong to the core slice |
| `.dde/github-connection.json` | `SchemaVersionedStore`, schema 1, ISO dates. An unreadable file must block publishing, because it may stand for a repository that exists (`G/GitHubPublisher+Check.swift:16`) |
| `.markview/qa/workflow-links.json` | `SchemaVersionedStore`, schema 1, sorted by workflow and step, committed by the team |
| `.markview-insight/` | `manifest.json` (pretty, sorted keys), `snapshot.json`, `nodes/<UUID in capitals>.html`, `_assets/`. UUID text is upper case in Swift; write upper case, because names are compared on case-sensitive systems |
| `docs/research/<date>-<slug>.md`, `docs/research/assets/<id>/`, `docs/research/images/` | research documents and maps; front matter `type: research` or `type: research-map` |
| `docs/research/<id>-<slug>.md` | saved search and understanding answers |
| Settings | `xray.autoAnalyze`, `settings.xray.<tool>Model`, `research.timeoutMinutes` (20), `research.webDisabled.<token>`, `settings.github.enabled`, `.idleInterval`, `.activeInterval`, `.notifyRuns`, `.autoReview`, `.configDirectory`, and the custom filters record |
| `.ghprofile` in the project or a folder above it, `~/.config/gh-profiles/<name>/` | read only |

Change source ids are a small protocol between Go and the page: `local`, `gh:<n>`, `cmp:<ref>`, `rev:<ref>`, `at:<full sha>`. X-Ray scopes: `""`, a folder path, or `XRayScope.pullRequest`.

The page policy key is the hash of the Content-Security-Policy, which contains the hash of the bootstrap script (`I/InsightHTMLTemplate+Script.swift`). If Go produces the script text byte for byte, both apps accept each other's pages. If one byte differs, they drop each other's pages on every switch. Store the script as one embedded file and test the key against a golden value.

## 8. Test plan
Counts are XCTest functions in the listed hosted files; many of them run a long list of named checks, so the number understates the work.

1. **Port one to one as Go table tests** (pure functions): `XRayBookStructure`, `XRayBookAnnotator`, `XRayContent`, `XRayLogicalLayout`, `XRayChangeDiff`, `XRayHistoricalBaseline`, `TextDiff`, `XRayCommand`, `ResearchDocument*`, `ResearchMapDocument*`, `ResearchMapReport*`, `ResearchMapTranslation*`, `ResearchMapExport`, `ResearchMapImages`, the parser parts of `XRayGitStatus` and `GitHubRemoteProfile`.
2. **Port with a fake**: a scripted assistant (`H/ResearchMapScriptedAssistant.swift` is the model), a fake `gh` program built from Go as a test binary, temporary git repositories, a fake clock (already present as `DevelopmentClock`), and fake window hosts for the four interfaces of section 4.
3. **Page checks**: the `ResearchMapWeb*`, `CodeArchitecture*Checks`, `CodeOrganism*`, `DevelopmentPage*`, `InsightPage*` files drive a real web view. Run the same scripts with Playwright in Chromium against the reused pages with the shim. `tools/tests/code-organism-web-tests.sh` and the process layout test are Node only and can stay unchanged.
4. **Golden files made by the Swift app.** The scanner, the import resolver, the digest and the clustering have almost no direct test, so this is the main safety net for XRAY-01. Add a small command to the Swift tree or a hosted test that writes, for at least 8 sample projects (Swift, TypeScript, Python, Go, Rust, C++, a notes vault in Russian, a mixed one): `ArchitectureScanner.run()` with sorted edges, the digest plan, the cluster list, outlines, the Book nodes, `answerFile` keys for every schema of this slice, a saved `state.db`, a folder X-Ray file, an Insight folder and 10 research maps. Set file times to fixed values before the run. Also record 5 runs of the clustering in 5 processes, to see whether Swift itself is stable.
5. **Round trip**: Swift writes, Go reads and writes, Swift reads again; compare decoded values. Do it for `state.db`, folder X-Ray, research map, GitHub connection record, workflow links and Insight snapshot.
6. **New Windows only tests**: checkout with `core.autocrlf` true and false; names in Cyrillic, with spaces, longer than 260 characters, and differing only in case; a repository that holds `aux.txt` and `a:b`; a UNC root and a `subst` drive; a commit of 5,000 new files (command line limit); a fetch that would ask for a password must end without a window; SSH configuration with CRLF and `Include`; `gh.exe` in a folder with a space; antivirus holding a file during the atomic rename; a folder in OneDrive with files that are not downloaded (the scan must not download them all).
7. **Performance budget**: port `H/GraphPerformanceProbe.swift` as Go benchmarks. Measure the Swift value first and use it as the limit. I have not measured either side.

## 9. Risks and open questions (ranked)
1. **Same project, different map.** Regex, line and ordering differences change nodes, metrics and signatures, and then the assistant runs again for money. Settled by the golden comparison of section 8.4; the gate is zero unexplained differences.
2. **CRLF on Windows** changes diff parsing, line hashes and process staleness. Settled by running the PR X-Ray tests twice, with `core.autocrlf` true and false, and comparing the reports.
3. **Hidden credential windows** or endless waits during background fetches. Settled by a test on a clean Windows user with Git Credential Manager and an expired token.
4. **Payload size through WebView2.** The Organism state and the architecture snapshot are large JSON texts. I did not measure them. Experiment: send the payload of this repository through a Wails event and through the same-origin fetch, compare time and memory.
5. **Schema key order in the cache key.** Assumption: `JSONSerialization` with `.sortedKeys` on macOS orders keys with a case-insensitive, numeric rule and not by bytes. Settled by comparing the `answerFile` golden values. If it cannot be matched cheaply, accept misses; nothing breaks.
6. **Two apps on one project.** A save replaces all architecture rows, so the last writer wins and the other app keeps an old copy in memory. Assumption: this is accepted, as it is between two windows today.
7. **Insight frame rules in Chromium.** The sandboxed `srcdoc` frame, its blob URLs and the page policy were tuned for WebKit. Settled by running `H/InsightPageHostTests.swift` scenarios and `H/InsightHostilePages.swift` in WebView2 early.
8. **Transliteration of file names** for scripts other than Cyrillic, Greek and Latin will differ from ICU. Low harm.
9. **Insight keeps one snapshot per workspace.** Analysing a second folder replaces the first tree (`I/InsightCache.swift:177`). Decide whether the port keeps this. Recommendation: keep it for the first release, because the format is shared.
10. **`gh` version drift**: field names of `--json` are fixed strings in `G/GitHubModels.swift`. Show the found version in Settings and test with the oldest supported one.

## 10. Objections to D1-D13, if any
- **D12, byte compatible files.** For JSON written by Swift `JSONEncoder` without sorted keys the key order changes between launches, so byte equality is not defined even between two runs of the Swift app. Use "decodes to the same value in both apps" as the rule. Byte equality is needed only for cache key inputs, the Insight page and its policy, and research Markdown.
- **D12, defects.** Three defects in section 6 (quoted path names, random target of a package import, CRLF lines) should be fixed in Go, not copied. The result then differs from Swift for those inputs. The coordinator should accept this list explicitly.
- **D13, events.** Do not send the two large page payloads as events; use the same-origin fetch of section 4. Small versioned snapshots as events are fine.
- **D4** holds for this slice: no page of this slice needs a change that I could find, provided that the shim provides a promise-returning call for `callAsyncJavaScript` users and enforces `mainFrameOnly`.
