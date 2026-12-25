# 10 Tests, quality gates, CI and Windows release

Measured on MarkView 7.78.0 (`MARKETING_VERSION` in `MarkView.xcodeproj/project.pbxproj`). Paths that begin with `go/` or `web/`, and workflow names that begin with `go-`, are NEW files that this plan creates. All other paths exist today.
Outside facts were read on 2026-12-24 from page summaries, not from the full pages. Section 9 names the experiment that confirms the important ones.

## 1. What it does

- The person sees none of the tests. The person sees that a new version works, installs without trouble and does not break an old project.
- The Swift app is protected by 447 package test functions, 635 app-hosted XCTest methods, 37 manifest suites, 29 structural lint rules and 5 GitHub workflows.
- The Swift release is a signed and notarized DMG made by `release.sh --publish`, under the GitHub tag `v<version>`, marked Latest.
- The Go release must be a signed Windows installer that needs no administrator rights, installs WebView2 when it is missing, registers file types and updates itself.
- The question of this slice is: "Does the Go app do everything that the Swift app does?" The answer is a file (the parity ledger) that a machine checks, not the opinion of an agent.
- The hosted tests are not many small tests. 635 methods hold 16,975 check sites (6,331 XCTest calls and 10,644 calls of check helpers). One method, `testScenarioAndRunnerRules`, reaches 582 check sites. A count of ported methods therefore proves very little: parity is counted per named check.

## 2. Size

| Part | Files | Lines | What it is |
|---|---:|---:|---|
| `MarkViewHostedTests` | 644 | 105,228 | 635 XCTest methods in 70 classes; 279 methods are in the one class `EditorHostTests`, spread by extensions |
| `Packages/MarkViewCore/Tests` | 106 | 16,992 | 447 test functions, 3,020 XCTest calls |
| `tools/tests` | 136 | 17,232 | 37 suites in `manifest.json`: 11 pure, 17 gui, 9 live |
| `tools/lint` | 36 | 2,305 | 29 rules, 18 allow-lists (15 are empty) |
| `tools/ci` | 9 | 401 | shards, timings, build cache, prebuilt adapter |
| `Tests/Fixtures` | 70 | 3,948 | sample projects, fake assistants, demo servers, pictures |
| `tools/organism` / `tools/science` | 5 / 1 | 580 / 169 | recording packager for the user / generator of one data table |
| `.github/workflows` | 5 | 768 | `ci`, `build-release`, `publish-release`, `copilot-cockpit`, `remote-workspace` |
| `release.sh` | 1 | 128 | signed DMG (`bump-version.sh` beside it changes the version) |
| `tools/cockpit-temporal` tests (slice 09 owns them) | - | 2,480 | 55 Go test functions that already exist |

### Hosted tests per domain

PURE = values, stores on a temporary folder and scripted objects only. FAKE = needs a fake child process, socket, HTTP server or git repository. WEB = loads a real web page. WINDOW = needs a real window or SwiftUI view. MANUAL = switched on by an environment variable, needs a real assistant. "Named" counts calls of `check`, `expect`, `expectTrue`, `expectEqual`, `require`, `ensure`, `verify`.

| Domain | Files | Lines | Methods | XCTest calls | Named | PURE | FAKE | WEB | WINDOW | MANUAL |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| UIStudio | 79 | 15,920 | 44 | 23 | 1,067 | 31 | 5 | 2 | 3 | 1 |
| Architecture (X-Ray, organism, process, PR impact) | 53 | 10,500 | 52 | 735 | 779 | 31 | 8 | 9 | 4 | 0 |
| Lifecycle | 67 | 10,091 | 54 | 393 | 1,867 | 50 | 2 | 0 | 2 | 0 |
| QA | 80 | 9,828 | 37 | 339 | 1,308 | 23 | 4 | 7 | 2 | 1 |
| Workspace (with Development and FeatureFlow) | 40 | 9,117 | 69 | 915 | 882 | 43 | 8 | 15 | 3 | 0 |
| Cockpit | 62 | 8,730 | 109 | 1,444 | 400 | 97 | 12 | 0 | 0 | 0 |
| Prototype | 43 | 5,835 | 28 | 216 | 770 | 21 | 1 | 3 | 1 | 2 |
| Research | 41 | 5,294 | 10 | 9 | 1,183 | 8 | 1 | 1 | 0 | 0 |
| Appearance | 34 | 4,000 | 13 | 41 | 622 | 6 | 1 | 1 | 5 | 0 |
| AI | 15 | 3,932 | 42 | 480 | 310 | 28 | 8 | 0 | 1 | 5 |
| Editor and Bridge | 26 | 3,278 | 26 | 93 | 150 | 13 | 0 | 11 | 2 | 0 |
| Deployments | 14 | 2,608 | 19 | 111 | 299 | 13 | 6 | 0 | 0 | 0 |
| Book and PDF | 18 | 2,349 | 14 | 214 | 106 | 4 | 0 | 3 | 7 | 0 |
| AgentTools | 11 | 2,201 | 18 | 228 | 205 | 8 | 3 | 3 | 4 | 0 |
| Shared | 10 | 2,045 | 10 | 5 | 326 | 9 | 1 | 0 | 0 | 0 |
| Remote | 8 | 1,567 | 7 | 87 | 0 | 3 | 3 | 0 | 0 | 1 |
| Audit | 5 | 1,449 | 16 | 351 | 1 | 1 | 13 | 0 | 2 | 0 |
| Presentation | 7 | 1,402 | 23 | 293 | 0 | 0 | 14 | 2 | 7 | 0 |
| Insight | 13 | 1,227 | 7 | 44 | 64 | 6 | 0 | 1 | 0 | 0 |
| Browser | 4 | 1,094 | 13 | 140 | 74 | 6 | 4 | 3 | 0 | 0 |
| Terminal | 3 | 848 | 10 | 58 | 43 | 5 | 2 | 3 | 0 | 0 |
| ProjectOps | 3 | 753 | 4 | 15 | 83 | 3 | 0 | 0 | 1 | 0 |
| Git | 3 | 738 | 10 | 88 | 24 | 1 | 2 | 7 | 0 | 0 |
| Dictation / Discussion | 2 | 369 | 2 | 3 | 80 | 1 | 1 | 0 | 0 | 0 |
| Test support | 3 | 53 | 0 | 6 | 1 | - | - | - | - | - |
| **Total** | **644** | **105,228** | **637** | **6,331** | **10,644** | **411** | **99** | **71** | **44** | **10** |

Notes on the measurement.
- A text search for `func test` finds 637 names; the classes sum to 635. Two names are not XCTest methods: `testUserRole` (a helper in `UIStudioEnvironmentMapTests.swift`) and `testLifetime` (a free function in `UIStudioLifetimeHostTests.swift`). The ledger parser must reject both.
- A method got its class from everything it reaches: a script split each file into declarations and followed the names. It reads text, not types, so some classes are wrong. The agent that ports a test corrects its class in the ledger.
- 411 + 99 = 510 of 635 methods (80 percent) need no page and no window. These are the 1-to-1 ports.
- 27 methods touch PDFKit, AVFoundation or NSImage (11 of them in Book). They need a new library, not only a new syntax.
- 30 lines in both test trees name `XCTSkip`. Most switch on live or profiling runs; a few depend on the machine (a private sshd, Docker with psql, Google Chrome).

### Domain of a file (match the start of the file name, first rule wins, in this order)
QA `ManualNativeQA|QA|EditorQASession|BrowserQAWindow`; UIStudio `UIStudio|ManualUIStudio|WebPreview`; Cockpit `Cockpit`; Research `ResearchMap|ResearchDocument`; Prototype `Prototype|ManualPrototype|HandoffHost|EditorPrototype`; Architecture `CodeArchitecture|CodeOrganism|XRay|ProcessGraph|PRWorkflow|GraphP|DevelopmentOrganism`; Lifecycle `Lifecycle|FeaturePreview|FeatureStore|BugBasket|BugValidity|BugDiscussion|CycleTime|Issue|ProjectWorkflow|Workflow`; Workspace `FeatureFlow`; Appearance `Theme|Welcome|Backdrop|WorkspaceAppearance|WindowTheme`; Book `PDF`; Insight `Insight|SessionModel`; Deployments `Deployment|DatabaseExplorer|ExecutorAnd`; Presentation `Presentation`; Audit `Audit`; AgentTools `AgentMCP|AgentSocket|BrowserAgent|Control|ProjectAgent`; AI `ACP|CLI|AITerminals|AgentActivity|AgentUsage|Assistant|ProjectAIChoice|DiagramAI|ManualProvider`; Browser `Browser`; Remote `Remote|ManualRemote`; ProjectOps `ProjectOperation`; Git `GitHub|GitTask|DevelopmentGit`; Terminal `Terminal|EditorTerminal`; Discussion `Discussion`; Dictation `Transcription`; Editor and Bridge `Bridge|JSCall|Editor`; Shared `Semantic|StorageSecurity|ImageAttachment|ProjectIndex|ProjectChange|TextDiff|DocumentTranslator`; Test support `HostTest|NamedChecks`; Workspace: all others.

### `tools/tests`: what is reusable
| Group | Count | On Windows |
|---|---:|---|
| JavaScript suites (`*.js`, `*.mjs`, `code-organism-web/`, Node parts of `qa-playwright-export/`) with their extractor scripts | 31 files, 5,936 lines | Reusable with Node 22. They test page scripts that decision D4 keeps. Four were run on Linux for this report and passed: `research-map-layout.test.js`, `document-files.test.js`, `code-organism-web-tests.mjs` (299 checks), `process-graph-layout-tests.mjs` (130 checks). None was run on Windows yet. One known exception: `persistent-remote-relay.mjs` line 7 insists on `/tmp` |
| Shell files that only start Node | 5 | Call `node` directly. No bash |
| Shell files built around `xcodebuild` | 29 | Useless without a Mac. They select Swift tests; `go test -run` replaces them |
| Shell files that name `swiftc` or `swift test` | 5 | Useless, except the Node half of `qa-playwright-export-tests.sh` |
| Shell files that start Python, or plain shell | 5 | They check Swift or Xcode structure. Replaced by `go/tools/archlint` |
| Python | 24 files | Architecture lint (retired with Swift), `cockpit-e2e` (needs an Objective-C probe), the export extractor. A Windows machine often has no command `python3`, so no Go or Playwright test may start one |
| Data (`tools/tests/fixtures`: avro, parquet, sqlite, xlsx, sql and code) | 22 files | Reusable as they are |

Conclusion: after the port no suite needs bash on Windows. Git Bash stays optional.

## 3. Port units

These units build infrastructure only. The hosted tests are ported by the domain units of slices 01 to 09, which own the test files by the rule in section 2. Lines count all source lines, not only Swift.

| Unit ID | Source | Lines | Creates | Depends on | Class | Difficulty | Tests to port |
|---|---|---:|---|---|---|---|---|
| TST-01 Toolchain gates and CI base | `tools/ci/*` (9), `.github/workflows/ci.yml` | 711 | `go/go.mod` tool pins, `go/.golangci.yml`, `.gitattributes`, `.github/workflows/go-ci.yml`, `go/tools/shard` | none; FIRST unit of the whole project | ADAPT | M | none; self-tests of the shard tool |
| TST-02 Test kit and fakes | `HostTestChecks.swift`, `HostTestExpectations.swift`, `NamedChecks.swift`; `tools/tests/{IssueChecksSupport,IssueLogSupport,ProcessGraphWebFixture,ProjectProvidingTestSupport,ScriptedPrompts,StoreTestSupport}.swift`; `Tests/Fixtures/assistant-*`, `saved-remote-relay.py`, `sse-anthropic-sample.txt`, `qa-demo/`, `qa-api-demo/` | 1,856 | `go/internal/testkit` with `fakecli`, `fakehttp`, `gitrepo`, `clock`, `prompts` | TST-01 | ADAPT | M | none; the kit has its own tests |
| TST-03 Parity ledger and anti-cheating | none (new); reads both Swift test trees | 0 | `go/tools/parity`, `go/parity/*.jsonl`, `go/tools/testguard`, mutation job | TST-01, TST-02 | REDESIGN | M | none; checked against the counts in section 2 |
| TST-04 Golden oracle | `Tests/Fixtures/` except the TST-02 and TST-06 parts; `tools/tests/fixtures/` | 2,888 | `go/oracle/swift/*.swift`, `go/oracle/cases/`, `go/testdata/golden/`, `go/internal/testkit/golden`, `.github/workflows/go-oracle.yml` | TST-01; macOS runners in the owner's repository | REDESIGN | L | none |
| TST-05 Page tests | `tools/tests/*.js`, the page `*.mjs`, `code-organism-web/`, `run.sh`, `run-sh-tests.sh`, `manifest.json`, 12 wrappers of page and session suites; `EditorPageHarness.swift` | 7,728 | `web/tests/pages` (Playwright on Chromium), `go/tools/testrun`, `go/tests/manifest.json` | TST-01; the bridge shim of the editor slice | REUSE | M | the JavaScript suites; harness for the 71 WEB methods |
| TST-06 App tests through WebView2 | `tools/tests/cockpit-e2e/`, `app-probe/`, `QANativeBehaviorChecks.swift`, `qa-native-tests.sh`, `welcome-screen-tests.sh`, `workflow-editor-layout-tests.sh`, `terminal-host-tests.sh`, `theme-web-tests.sh`, `backdrop-registry-tests.sh`, `Tests/Fixtures/qa-native-demo/`; `GraphProbeSupport.swift` | 4,026 | `web/tests/app`, `web/tests/visual`, `go/tests/perf`, `.github/workflows/go-app.yml` | TST-02, TST-05; the first runnable Wails shell | REDESIGN | L | harness for the 44 WINDOW methods; the Cockpit scenarios |
| TST-07 Architecture lint | `tools/lint/architecture*`, `domain-dependencies.py`, `task-ownership.sh`, 15 allow-lists, `tools/tests/architecture-lint*`, `no-process-outside-subprocess-lint.sh` | 3,163 | `go/tools/archlint` (go/analysis passes and package rules) with fixtures | TST-01 | REDESIGN | M | the 7 Python files in `tools/tests/architecture-lint/` |
| TST-08 Windows packaging and release | `release.sh`, `publish-release.yml`, `build-release.yml`, `bump-version.sh` (not in the line count) | 398 | `go/build/windows/`, `go/tools/release`, `go/internal/update`, `.github/workflows/go-release.yml` | TST-01; Wails shell; Cockpit runtime unit | REDESIGN | L | new installer and update tests |
| TST-09 Live, relay, export and recording suites | `tools/organism/`, `tools/tests/qa-playwright-export*`, all `remote-*`, `saved-remote-*`, `persistent-remote-*`, `cli-completion-*`, `acp-*`, `cockpit-*.sh`, `cockpit-watchdog-tests.py`, the live scripts, `RemoteWorkspaceModes.swift`, `copilot-cockpit.yml`, `remote-workspace.yml` | 4,193 | `go/cmd/organism-capture`, `go/tests/live`, `.github/workflows/go-integration.yml` | TST-02; remote, AI, Cockpit and QA slices | ADAPT | L | `OrganismTraceCaptureScriptTests.swift` drives the recorder; Node parts of the export suite |
| TST-10 macOS and Linux packages | none | 0 | `go/build/darwin`, `go/build/linux` | TST-08 | DEFER | M | none |
| (no unit) | `tools/science/`, SwiftLint and build-warning files, `tools/tests/studio-python/` | 845 | nothing; the convection table already exists as generated Swift data | - | DROP | - | - |

Order: TST-01 first and alone. Then TST-02, TST-04 and TST-07 in parallel, and TST-03 as soon as the names in section 4 exist. Domain units start when TST-02 and TST-03 are merged. TST-06 and TST-08 need a window that opens, so build a one-page Wails skeleton early.

## 4. Public contracts to freeze

### Test kit
```go
package testkit
// Check reports under the SAME English name as the Swift check. The name is the parity key.
func Check(t testing.TB, name string, ok bool, detail ...any)
func Equal[T any](t testing.TB, name string, got, want T)   // got before want, as expectEqual
func Swift(t testing.TB, id string)  // "EditorHostTests/testIssueLifecyclePolicy"; a Go test may name several
func Scratch(t testing.TB) string    // temporary folder with a space and a non-ASCII letter in its path
func SkipUnless(t testing.TB, need Need) // the only allowed skip; Need is a closed list: LiveAssistant, Docker, Unix
type ScriptedPrompts struct{ /* rules of tools/tests/ScriptedPrompts.swift: no answer left means refused */ }
```
Time: use `testing/synctest` for pure timers and an injected clock where a real process or socket takes part.
`Check` appends one JSON line `{test, swift, name, ok}` to the file in `MV_CHECK_LOG`. The TypeScript twin in `web/tests/kit.ts` writes the same lines.

Fake programs: 12 hosted files contain `#!/` scripts and 22 name `python3`. The kit offers ONE Go program, `fakecli`, built once by `TestMain`. A JSON scenario file, named in the environment, tells it which lines to print, delays, exit code, "ignore the stop request", "start a grandchild", "read a line, then answer". Copies called `claude.exe`, `codex.exe` and so on are placed on a private `PATH`.

### Golden file
```json
{"schema":1,"case":"lifecycle/transition-log/basic","swiftCommit":"<sha>","macos":"<version>","xcode":"<version>",
 "symbol":"<Swift function>","compare":"bytes|json|text","tolerance":{"$.x":1e-9},"input":{},"output":"..."}
```
- `go/oracle/cases/<area>/*.json` holds inputs only. People and agents may edit it.
- `go/testdata/golden/<area>/*.json` holds outputs. Only the workflow `go-oracle.yml` writes it. `go/testdata/golden/MANIFEST.json` lists the SHA-256 of every golden, its case file and the Swift commit.
- `golden.Compare(t, "area/case", got)` is the only reader. There is no update flag.

### Parity ledger: `go/parity/<unit>.jsonl`, one row for each Swift test function
```json
{"swift":"EditorHostTests/testIssueLifecyclePolicy","file":"MarkViewHostedTests/IssueLifecyclePolicyHostTests.swift",
 "sha":"<hash of the declarations it reaches>","class":"PURE","unit":"<unit ID>","checks":["same status is no change"],
 "xct":0,"status":"todo|ported|waived","go":["internal/lifecycle.TestPolicy"],"web":[],
 "waivers":[{"check":"*","reason":"macos-only|replaced|dropped-feature|deferred","why":"...","by":"<owner>","ref":"<PR>"}]}
```
One file per unit means that parallel agents never edit the same file. TST-03 generates all 1,082 rows (447 + 635) with status `todo`; an agent only fills its own rows.

### Commands that every agent runs (the same on a laptop and in CI)
`go run ./tools/testrun quick` (vet, lint, archlint, changed packages), then `unit`, `race`, `pages`, `app`, `parity --unit <unit ID>`.

## 5. macOS dependencies and the Windows replacement

| Today | Evidence | Replacement |
|---|---|---|
| `xcodebuild test` in a hosted app, five runner lanes, one app at a time because preferences are shared | `tools/ci/run-hosted-lane.sh:2-4` | `go test` without shared state: each test gets its own settings folder, so packages run in parallel. App tests get one user data folder and one port per worker |
| Test shards by recorded seconds | `tools/ci/hosted-test-shards.py`, `hosted-test-seconds.json` (88 timings) | `go/tools/shard`: the same longest-first rule over `go test -list` |
| WKWebView pages | `MarkViewHostedTests/EditorPageHarness.swift` | Playwright on Chromium with a fake bridge, plus a short set in the real WebView2 |
| `NSWindow`, SwiftUI hosting, accessibility tree | 44 WINDOW methods; `GraphProbeSupport.swift` | Playwright connected to the running app; ARIA snapshots for accessibility |
| Objective-C probes loaded into the app | `tools/tests/app-probe/mvprobe.m`, `tools/tests/cockpit-e2e/e2eprobe.m` | A control server compiled only with the build tag `e2e` |
| `plutil` and the Xcode target check | `tools/lint/architecture/layout_rules.py:43` | Not needed: the Go tool knows which files are compiled |
| SwiftLint and the compiler-warning ratchet | `tools/lint/swiftlint-ratchet.py`, `build-warnings.sh` | `go vet`, `golangci-lint`, `tsc --strict`, ESLint, all at zero from the first day, without allow-lists |
| Developer ID, notarization, `hdiutil` | `release.sh` | Authenticode signature, NSIS |
| Sidecars for macOS arm64 only; PostgreSQL 16 from Postgres.app | `tools/cockpit-temporal/scripts/build-runtime.sh` | Build the 4 commands and the supervisor for Windows; take PostgreSQL 16 for Windows by checksum |
| File types and the Folder entry | `MarkView/Info.plist`, `CFBundleDocumentTypes` from line 33 | Registry entries written by the installer, section 7 |
| Rights for microphone and camera | `MarkView/MarkView.entitlements` | WebView2 permission events; Windows privacy settings |

### Windows runners
- `windows-latest` is Windows Server 2025 (`github.com/actions/runner-images`, README). It is NOT Windows 10 or 11. Before each release the smoke list runs once on a real Windows 11 and once on Windows 10. `windows-11-arm` exists for a nightly run.
- The published image list showed Go 1.26.8, Node 22 and 24, Edge, PostgreSQL 17 and Docker. It did not show Mingw-w64, NSIS or a WebView2 runtime. CI installs these at pinned versions and fails when WebView2 is absent.

### Race detector
- `-race` needs cgo and a C compiler. On Windows it exists only for amd64 and needs the mingw-w64 runtime 8 or later (`go.dev/doc/articles/race_detector`).
- The shipped program is built with `CGO_ENABLED=0`. Only the job `race-windows` sets `CGO_ENABLED=1`, installs GCC through the action `msys2/setup-msys2` at a pinned commit, and first proves the compiler: `gcc --print-file-name libsynchronization.a` must print a full path.
- The full race run is on Linux for every pull request. On Windows the race run covers `proc`, `pty`, `pipe`, `update`, the file watcher and the stores for every pull request, and everything at night. The Go page states 2 to 20 times the time and 5 to 10 times the memory, so race jobs do not check time budgets.
- Developer machines do not need GCC.

## 6. Behaviour that is easy to break

### Things in the test system itself
1. `EditorHostTests` has 279 methods in many files as extensions. A parser that takes one class per file loses most of them.
2. Many checks sit in helper types (`struct LifecyclePolicyChecks: NamedChecks`) and not in the method. The ledger must follow calls. Three signatures exist: `check(name, condition)` (`NamedChecks.swift`), `check(condition, message, detail)` (`HostTestChecks.swift`) and `expectEqual(name, got, want)` (`HostTestExpectations.swift`), plus about 120 local copies. Of 10,638 helper calls outside comments, 10,434 carry a literal name and 658 of these names contain an interpolation, which the ledger turns into a pattern with `*`.
3. Suites check that the expected NUMBER of tests ran (`tools/tests/qa-web-fault-tests.sh`, `check_count`). Without this, a wrong name selects nothing and passes. The Go runner keeps the rule: zero tests selected is a failure, and the count must equal `go test -list`.
4. `run.sh --changed` exits 3 when files changed and no suite covers them. `testrun quick` keeps this.
5. The runner ends the whole process group of a suite on a timeout: pure 180 s, gui 600 s, live 1,800 s (`tools/tests/run.sh`, header). On Windows the runner puts each suite in a Job Object.
6. Fixtures are found from the source path (`#filePath`). In Go use `runtime.Caller` or paths relative to the package folder; do not build tests with `-trimpath`.
7. The repository has an `.editorconfig` with `end_of_line = lf` but no `.gitattributes`. Git for Windows may then write CRLF, which changes hashes, UTF-16 offsets, golden files and shell scripts. TST-01 adds, before any other work: `* text=auto eol=lf`, `*.png *.parquet *.avro *.sqlite *.xlsx *.ods *.feather binary`, `go/testdata/golden/** -text`, `Tests/Fixtures/** -text`.
8. The existing `ci.yml` starts on every change that is not documentation. A pull request that only changes `go/` would start 9 macOS jobs. TST-01 adds `go/**` and `web/**` to `paths-ignore` in `ci.yml` and `build-release.yml`. This is the only change to the Swift side and needs the owner's yes, because required checks that do not start can block a merge.

### Output that differs between Swift and Go (this is why goldens are needed)
Sites counted in `MarkView` and the Core sources:

| Swift source of difference | Sites | Trap in Go |
|---|---:|---|
| `JSONEncoder()` | 84 in 66 files | `prettyPrinted` puts a space before the colon and formats empty arrays differently; `/` is escaped as `\/` unless `withoutEscapingSlashes` (25 sites) is set; Go escapes `<`, `>` and `&`. Assumption until the first golden shows it |
| `sortedKeys` | 49 | key order for non-ASCII and mixed-case keys |
| `JSONSerialization` | 222 in 120 files | number text (`1` or `1.0`), Boolean against number |
| `ISO8601DateFormatter`, `DateFormatter()` | 63 and 60 | fractions of a second, local zone, locale |
| `String(format:` | 96 | rounding, `%@` |
| `.formatted(` | 177 | depends on the language of the computer. Must be frozen to one language or moved to the UI |
| `localizedStandardCompare`, `localizedCaseInsensitiveCompare` | 13 and 15 | "file2" before "file10"; needs its own port with goldens |
| `NSRegularExpression` | 177 in 60 files | ICU has look-around and back references; Go RE2 has neither. UTF-16 ranges |

`SchemaVersionedStore` writes pretty-printed JSON with sorted keys and the current time in `updatedAt` (`MarkView/Models/Shared/SchemaVersionedStore.swift:203-207`). Its goldens replace only that value.

### Time limits found in the Swift tests (keep each as a test)
History of 148 work items under 1.5 s (`LifecycleTransitionStorageChecks.swift:93`); a PTY write returns in under 0.1 s (`PTYWriterTests.swift:67`); a document with 150 diagrams never blocks the page for 5 s (`EditorLargeDiagramHostTests.swift:107`); PDF with 120 diagrams in under 120 s (`PDFExportLanguageChecks.swift:74`); page evidence under 3,000 bytes and 5 s (`QAPageEvidenceChecks+Requests.swift:67`).

## 7. Persistent formats and protocols touched

- New: ledger rows, golden files, `MANIFEST.json`, `go/tests/manifest.json` (same fields as today: `name`, `tier`, `sources`, `timeoutSeconds`; `script` becomes `run`).
- Version: one file `go/VERSION`. `go/tools/release bump patch|minor|major` replaces `bump-version.sh` for the Go app. The numbers of the two apps stay independent.
- GitHub releases: the Swift app owns the tags `v<version>` and the "Latest" mark. The Go app uses `win-v<version>` and never takes "Latest" while both ship, because the permanent link `releases/latest/download/MarkView.dmg` depends on it (`release.sh`, publish step). The updater therefore must not ask GitHub for "latest": it reads a signed manifest.

### Installer (TST-08)
Decision: NSIS, per user, no administrator rights, folder `%LOCALAPPDATA%\Programs\MarkView`.

| Option | For | Against |
|---|---|---|
| NSIS per user (chosen) | Wails builds it (`wails3 package`), scope `user` or `machine`, includes the WebView2 bootstrapper, normal file access | needs a certificate; Windows SmartScreen warns until the file is known |
| MSIX in the Microsoft Store (later) | Microsoft signs it, no SmartScreen warning | file and registry virtualisation. The app starts `git`, assistants and terminals and shares settings with them, so this needs its own experiment |
| MSI | administrators know it | more work, no gain for one user |

- WebView2: the bootstrapper downloads the runtime when it is missing. A second installer with the offline runtime is made only on request.
- Contents: the signed exe; the Cockpit runtime (`server`, `worker`, `control`, `terminal-watchdog`, `postgres-supervisor`, PostgreSQL 16) in a folder named by its version; third-party licences.
- Uninstall removes the program and the registry entries and never touches project folders or settings.
- File types (from `Info.plist`): default handler `md`, `markdown`, `mdown`, `mkd`, `canvas`; "Open with" only: `pdf`, `json`, `xml`, `plist`, `xsd`, `svg`, `yaml`, `yml`; an entry "Open with MarkView" for folders. Windows does not let an installer take a default silently: it registers the app under `HKCU\Software\Classes` and in `OpenWithProgids`, and the person chooses. A second start passes the paths to the running app (single instance), which replaces the Finder open handoff.
- Paths: MarkView opens files with long paths and spaces, and the manifest of the exe sets `longPathAware`.

### Signing
| Option | Cost and limits (Microsoft Learn, "code signing options") |
|---|---|
| Azure Artifact Signing (first choice) | about 9.99 USD a month. Organisations in the USA, Canada, EU and UK; single developers only in the USA and Canada. Identity check takes some business days |
| OV certificate | about 150 to 300 USD a year, worldwide; key on a hardware token or cloud HSM |
| EV certificate | from 400 USD a year; no longer gives instant trust, so not worth it |

Start the identity check in the first week: it is the only step that no agent can speed up. Until it is done, builds are published as pre-releases named "unsigned", as `publish-release.yml` does today. Sign the exe, every sidecar and the installer, with a time stamp. The signing job runs in a protected GitHub environment that asks the owner, and gets no secrets on pull requests.

### Updater
The updater of Wails v3 replaces ONE exe or zip. MarkView also ships sidecars, so an exe swap alone would leave an old Cockpit runtime. Decision: `go/internal/update` reads a manifest signed with Ed25519 (`version`, `url`, `sha256`, `minWindows`, `notes`), checks the signature with a key inside the exe, checks the hash and the Authenticode publisher, refuses a lower version, and starts the new installer silently after the person agrees and all terminals and assistants are closed. If Wails can use a custom provider with an installer, use it; otherwise use only its window. A failed download or a bad signature leaves the old version untouched.

## 8. Test plan

### Which tests go where
| Class | Methods | Port |
|---|---:|---|
| Core package | 447 | Go unit tests, 1 to 1 |
| PURE | 411 | Go unit tests, 1 to 1, table style allowed when every check name stays |
| FAKE | 99 | Go tests with `testkit` fakes. Those that start processes run on Windows AND Linux |
| WEB | 71 | Playwright page tests on Chromium. All expected values stay; only the driver changes |
| WINDOW | 44 | Playwright app tests, or a component test when the rule is not about the window. Expected waivers: `testWindowDelegateForwardsOnlyOnMainThread`, and the profiling probes of `GraphPerformanceProbe.swift`, which become budgets |
| MANUAL | 10 | `go/tests/live`, started by hand or at night, never a merge gate |

WEB methods are in: BridgeContractHostTests, BrowserAgentBackgroundHostTests (2), BrowserFrameHostTests, BrowserHostHostTests, BrowserQAWindowHostTests, BrowserUploadHostTests, CodeArchitectureHostTests, CodeOrganismViewTests, ControlToolRunnerTests, DevelopmentGitHostTests (7), DevelopmentOrganismHostTests (3), DevelopmentPageHostTests (4), DevelopmentRulesHostTests (5), DevelopmentTabsHostTests, DevelopmentWindowHostTests, DocumentFilesHostTests, EditorCSP/Host/LargeDiagram/Mermaid/MessageIdentity/Security/UntrustedValueHostTests, InsightPageHostTests, JSCallHostTests, PDFBookRewriteHostTests, PDFCitationIntegrationHostTests, PDFExportHostTests, PRWorkflowImpactHostTests, PresentationMarkupIsolationHostTests, PresentationSlideViewHostTests, ProcessGraphHostTests, PrototypeRuntimeHostTests, PrototypeWebHostTests (Scheme, Tailwind), QARegressionExportHostTests+Locators, QAWebFaultTests (with SchemeTasks), ResearchMapWebHostTests, TerminalLayoutHostTests, TerminalLinkHostTests, ThemeWebHostTests, UIStudioWebHostTests, WebPreviewHostTests, WorkspaceEditorHostTests, WorkspaceStateHostTests, XRayComparisonHostTests, XRayLogicalLayoutHostTests.

The Swift expectations are the first oracle: most tests already hold the expected value as text. Goldens are only for output that no Swift test pins to the byte.

### Golden oracle (TST-04)
1. Reference: one Swift commit is frozen in `go/oracle/SWIFT_COMMIT`. A new Swift feature moves it by a pull request that also lists the changed ledger rows.
2. The Swift tree stays untouched. In a throwaway checkout on `macos-latest`, `go-oracle.yml` copies `go/oracle/swift/core/*.swift` into `Packages/MarkViewCore/Tests/MarkViewCoreTests/` (Swift Package Manager finds new files by itself). It appends `go/oracle/swift/app/*.swift` to `MarkViewHostedTests/HostTestChecks.swift`, because a new file there would need an entry in the Xcode project. All names in these files start with `Oracle`.
3. It runs `swift test --filter Oracle` and `xcodebuild ... -configuration HostedTests -only-testing:MarkViewHostedTests/OracleExportTests test`. The output folder is passed as `TEST_RUNNER_MARKVIEW_ORACLE_OUT`; the prefix is already used by `tools/tests/qa-web-fault-tests.sh`.
4. Each export runs three times: twice with time zone UTC, once with another zone and language. A value that differs between the first two is a defect of the case. A value that differs in the third is listed as locale-dependent, and the owner of the unit decides what is frozen.
5. The workflow opens a pull request with the new goldens, the manifest and a readable difference. It never pushes to `main`.
6. Normalising happens in the exporter, by name, and is visible in the file: the scratch folder becomes `${ROOT}`, the home folder `${HOME}`, injected dates stay, generated UUIDs become `${UUID1}`. Floats are compared exactly unless the case declares a tolerance. File bytes are never normalised in `bytes` mode.
7. Owners of units write cases and a thin Swift adapter. They cannot compile Swift on Windows, so adapters only call one function and encode the result. Collect cases for a day and run once: a macOS runner queue is slow, and in a private repository macOS minutes cost more than Linux minutes.
8. First case list: each `SchemaVersionedStore` file, front matter round trip, SQLite schema dump after every migration, settings names, prompts of every assistant operation, CLI arguments per provider, Mermaid and organism models of the `Tests/Fixtures/Organism*` projects, code-audit findings, search ranking, file sorting, diff hunks, PDF outline titles, the exported Playwright project (byte exact), all bridge payload samples.
9. Also store one complete project folder written by the Swift app. The Go app must open it, change one thing and save it; the Swift app in the next oracle run must open the result. This is the only real proof of decision D12.

### Parity gate (`go run ./tools/parity check`, required on every pull request)
It fails when:
- a Swift test function has no row, a row names a function that is gone, or `sha` no longer matches the Swift source;
- a `ported` row names a Go or Playwright test that does not exist, did not run, was skipped or failed in this run (read from `go test -json` and the Playwright JSON report, not from the source);
- a Swift check name of a `ported` row does not appear in the check log, or appears with `ok:false`. For functions with plain XCTest calls and no names, the Go test must report at least as many checks;
- a waiver has no reason from the closed list, or a new waiver has no approval by the owner. `deferred` waivers block the final release;
- the number of `todo` rows rises.
It prints one table per unit: functions, checks, ported, waived, todo. The coordinator plans from this table and not from agent reports.

### Rules against cheating
1. Tests first. The unit's first commit holds the ported tests and they fail. The agent that implements does not edit them. A later edit of a ported test needs the line `Test-Change: <reason>` in the commit and a review by another agent.
2. `testguard` compares the pull request with its base and fails on: a removed test or check, a new skip, a new retry or `continue-on-error`, a larger tolerance or timeout, a changed golden or manifest outside the oracle workflow, an assertion that compares a value with itself, `Check(..., true)`.
3. Code owners: `go/parity/`, `go/testdata/golden/`, `go/tools/{parity,testguard,archlint}`, `.github/workflows/go-*` need the owner or the coordinator.
4. Product code may not know that it is tested: `testing.Testing()`, `MV_CHECK_LOG`, golden paths and case names are forbidden outside test packages (archlint).
5. Mutation check. For each unit, a tool changes conditions, limits and return values in the changed packages, and the tests must notice. Start value: 70 percent of the mutants found in PURE packages; a survivor is answered with a test or a written reason. Tool: `gremlins`, limited to changed packages because its authors say that large modules take hours. Assumption: it works with our Go version on Linux.
6. The coordinator picks one ported function per pull request at random and compares it with the Swift source by hand.
7. "Done" is a CI link. The text of an agent is not evidence.
8. A flaky test is a defect. New tests of FAKE class run 20 times (`-count=20`) before the merge.

### Go and TypeScript gates
| Gate | Rule |
|---|---|
| Build | `CGO_ENABLED=0 go build ./...` for windows/amd64, windows/arm64, darwin/arm64, linux/amd64 |
| `go vet`, `staticcheck`, `golangci-lint` | zero findings; linters at least: errcheck, errorlint, bodyclose, contextcheck, gosec, exhaustive, forbidigo, depguard, sqlclosecheck |
| `govulncheck`, `npm audit` | no reachable high finding |
| Race | Linux on every pull request; Windows subset as in section 5 |
| Fuzz | native Go fuzz targets: front matter, SSE and NDJSON readers, bridge messages, diff parser, path containment, HTTP request parser of UI Studio, OTLP import, terminal link finder. 30 s each per pull request, 30 min each at night; every crash file is committed |
| Coverage | at least 80 percent of statements per PURE package and never lower than the base branch. It is a warning light; the parity ledger is the real gate |
| Leaks | goroutine check at the end of each package; child processes left behind fail the run, as in `run.sh` |
| UI | `tsc --strict`, ESLint, Vitest, no `any` in generated bridge types |

### Page tests, app tests, visual tests
- Page tests (`web/tests/pages`): the shipping pages in Playwright Chromium with a fake bridge that validates against `bridge-contract.json`. They are fast and run on Linux and Windows.
- App tests (`web/tests/app`): Playwright starts `markview.exe`, built with the tag `e2e`, and calls `chromium.connectOverCDP`. The Wails option `AdditionalBrowserArgs` passes `--remote-debugging-port`. Each worker gets its own port, user data folder and settings folder. Each app window and each isolated browser tab is a separate page: the test finds it by its address. The release build must not contain the switch; a release test starts the program and checks that no debugging port is open.
- CDP cannot reach native menus, file dialogs, the tray and focus between windows. Native dialogs go through the `UserPrompts` interface, scripted in `e2e` builds. Ten checks of true native behaviour use Windows UI Automation from Go.
- Visual tests: pictures of the Go app are compared with approved pictures of the Go app, on one pinned runner image, fixed size, scale 100 and 150 percent, light and dark, animations off, clock frozen, bundled fonts. Allow 0.2 percent different pixels to start. Pictures of the Swift app cannot be a pixel reference, because fonts and controls differ. The oracle job stores about 40 of them as guidance, and a person compares side by side once per screen. `Tests/Fixtures/themes/classic-computed.json` stays an exact test of colours.
- Performance budgets on `windows-latest`, median of 5 runs, fail at the limit and warn at 80 percent. Assumption: all start values; TST-06 measures first and then fixes them. Cold start to first window 2.5 s; open a 1 MB Markdown file 1.0 s; typing to paint 50 ms at the 95th percentile; terminal output 20 MB/s; index 10,000 files 20 s; memory with one window 350 MB including WebView2; installer without PostgreSQL under 60 MB. The five limits in section 6 stay as they are.

### Architecture lint in Go (`go/tools/archlint`)
| Today | In Go |
|---|---|
| `process`, `no-process-outside-subprocess-lint.sh` | `os/exec`, `os.StartProcess` and `syscall` process calls only in `proc` and `pty` |
| `domain-cycles` | Go forbids import cycles; archlint adds the layers: appearance < shared < ai < features < workspace |
| `atomic-write`, `project-paths`, `app-log` | `os.WriteFile`, `os.Create`, `os.Rename` only in `atomicfile`; literals `.dde` and `.markview-` only in `projectpaths`; `log` and `fmt.Print` forbidden |
| `settings-literal`, `settings-observer` | settings only through the typed registry |
| `clicompletion`, `assistant-switch` | assistant calls only through the operation package; provider names only in `providers` |
| `silent-decode` | a decode error must be returned or logged; no `_ =` on errors |
| `unowned-task`, `studio-part-tasks`, `unchecked-sendable` | `go` statement only through the task owner; the race detector covers the rest |
| `semantic-database-actor` | only one package imports the SQLite driver |
| `bridge-no-bypass`, `no-private-escape`, `js-interpolation` | kept for the page scripts; no `ExecJS` with a built string |
| `cockpit-tool-classes`, `window-shutdown-order`, `workflow-test-paths` | unit tests on real tables instead of text search |
| `file-size` | 2,000 lines today; 800 for Go |
| `nsalert-in-models`, `window-wiring`, `workspace-manager`, `tabs-direct` | domain packages may not import Wails or the UI bindings |
| `target-membership`, `no-loose-swift`, `no-vendor-markview`, `webview-configuration` | no counterpart; new rule: windows and web views are created in one package |
New rules for Windows: no `"/tmp"`, `/bin/`, `python3`, `bash` in Go code; paths built with `filepath`; every `//go:build windows` file has a counterpart for other systems.

### CI jobs
| Workflow and job | Runner | When | Target time |
|---|---|---|---|
| `go-ci` static (vet, lint, archlint, testguard) | ubuntu | every pull request | 4 min |
| `go-ci` unit, 4 shards | `windows-latest` | every pull request | 8 min |
| `go-ci` unit with race | ubuntu | every pull request | 10 min |
| `go-ci` race-windows subset | `windows-latest` | every pull request | 10 min |
| `go-ci` pages | ubuntu and `windows-latest` | every pull request | 8 min |
| `go-ci` parity (collects all reports) | ubuntu | every pull request, required | 1 min |
| `go-app` app, visual, budgets | `windows-latest` | pull requests that touch UI or shell; every merge | 15 min |
| `go-ci` unit | `macos-latest` | merges only | 8 min |
| `go-integration` (Redis relay, Cockpit runtime, export project) | ubuntu, `windows-latest` | path filter and night | 20 min |
| `go-nightly` (full race, fuzz, mutation, `windows-11-arm`) | mixed | night | 90 min |
| `go-oracle` | `macos-latest` | by hand | 40 min |
| `go-release` | `windows-latest`, protected environment | by hand from a clean `main` | 30 min |
Assumption: all times are targets, not measurements. Pin every action by commit. Cache Go modules and the build. Use a merge queue, because many agents merge in parallel and each branch alone can be green while the sum is red. Pin one Go version for the app and for `tools/cockpit-temporal` (today 1.26.10).

### New Windows-only tests
CRLF and BOM files keep their line endings; paths longer than 260 characters, with drive letters in both cases, UNC paths, names such as `CON`; a file that another program holds open, during an atomic replace; a child tree that ignores the stop request; ConPTY resize and Ctrl+C; two users and one named pipe; case-insensitive rename; symbolic links without the right to create them; restart after a crash; scale 100, 150 and 200 percent with two monitors.

### Release smoke test (a clean Windows 11 and a clean Windows 10)
Install without administrator rights, with and without WebView2; first start; open the Swift-made project; edit, save, terminal, one assistant call, PDF export; double-click a `.md` file; update from the previous version; a manifest with a wrong signature is refused; uninstall leaves projects and settings. The publish step of `go/tools/release` keeps the checks of `release.sh`: clean checkout, `HEAD` equal to `origin/main`, unused version.

## 9. Risks and open questions

1. **Ported in name only.** Large methods with hundreds of checks invite shortcuts. Check names in the ledger and mutation tests answer this. Experiment: port `testIssueLifecyclePolicy` first and see that a removed check turns CI red.
2. **The oracle needs a Mac that the owner does not have.** It depends on GitHub macOS runners and a Swift tree that still builds there. Experiment, first day: run `go-oracle.yml` with one Core case and one app case. If the hosted build fails, only values inside the Swift tests remain.
3. **Playwright through WebView2 on the runner.** Several windows, isolated tabs and the absent runtime are unproved together. Experiment: a Wails skeleton with 2 windows and 1 isolated view on `windows-latest`. Fallback: drive CDP from Go.
4. **Embedded frames can call Go.** See section 10.
5. **Signing identity.** Which legal person signs, and in which country? The answer selects the certificate. Owner decision, first week.
6. **Runner is not the product system.** Windows Server 2025 can hide faults of Windows 10. Experiment: the smoke list on both, at the first installer and not at the end.
7. **Is the repository private, and which plan?** This sets the cost of macOS and Windows minutes and whether merge queues and protected environments exist. The owner knows.
8. **PostgreSQL for Windows** as a portable part of the installer: size, licence texts, and start without administrator rights. Settled in the Cockpit runtime unit.
9. **Visual tests may be unstable** after an update of the runner image or of WebView2. Pin a fixed-version runtime for that job only.
10. The behaviour of Go 1.27 `encoding/json`, which has a new engine with different error texts: tests must never compare the text of a decode error.

## 10. Objections to D1-D13, if any

- **D4 (existing pages in same-origin frames): keep it, but add a condition.** The release notes of Wails 3.0.0 say, for all platforms, that any embedded frame can reach the bound Go methods through `/wails/runtime`, and advise treating frames as having that access. MarkView shows content that it did not write: prototypes, presentations, insight pages, project previews. So: (a) such content must have another origin and a sandbox without `allow-same-origin`, or an isolated WebView2; (b) every Go method checks which page called it; (c) TST-06 owns a test in which a hostile frame tries every bound method and gets nothing. Experiment: 1 hour with the skeleton, before the bridge shim is frozen.
- **D1 (Go version): state one exact version.** The release notes of Wails 3.0.0 recommend 1.26.10, or 1.27.3 and later, because of a security fix in `crypto/x509`. The runner image showed 1.26.8, so CI must install the version itself.
- **D2 (Wails): its updater is not enough** for an app with sidecars (section 7).
- **D5 (no cgo): correct for the product.** Only the Windows race job needs cgo.
- No objection to the others.

Sources: v3.wails.io (guides `build/windows`, `updater`, window options); newreleases.io page of Wails v3.0.0; playwright.dev/docs/webview2; go.dev/doc/articles/race_detector; go.dev/doc/go1.27; learn.microsoft.com "code signing options"; github.com/actions/runner-images; github.com/go-gremlins/gremlins.
