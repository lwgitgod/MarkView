# 02 Analysis engines

Path shorthand used below: `Core/` is `Packages/MarkViewCore/Sources/MarkViewCore/`, `CoreTests/` is `Packages/MarkViewCore/Tests/MarkViewCoreTests/`. A bare `File.swift:line` is in `Core/`. Statements about ICU, Go and Swift run-time behaviour that this repository cannot prove are marked "Assumption:" and each has an experiment in section 9.

## 1. What it does (max 15 lines, behaviour visible to the person)
- Audit tool: measures every source file (length, complexity, parameters), finds rule problems, checks layers, ranks hotspots from git history, scores AI readiness, keeps a plan, a feed, findings and a history, and exports a Markdown report.
- Audit of a change: the same numbers for the working copy, a branch or a pull request against its merge base.
- Semantic pass: an assistant reads slices of the code, a second call checks every finding, and the person records, ignores or sends findings to an assistant terminal.
- Code Organism: turns a repository revision, or the live working tree, into a 3D model with organs, channels, message buses, system sites, boundaries and a layout that is stable between revisions.
- Organism traces: imports an OTLP recording, maps spans to source, plays it back and compares two recordings.
- Workflow impact: says which saved workflows a pull request touches, directly or through static references, with coverage gaps.
- Development view: marks what differs from a session baseline.
- Structure outline: keys of JSON and YAML files for the Contents panel.

## 2. Size (files, lines, per sub-folder; measured by command)
Measured with `wc -l` over the slice.

| Part | Files | Lines |
|---|---|---|
| `Core/` files of this slice (of 260 Swift files, 36,679 lines in the folder) | 207 | 30,639 |
| `MarkView/Models/Audit/` | 16 | 2,124 |
| `MarkView/Views/Audit/` | 24 | 4,640 |
| **Total of the slice** | **247** | **37,403** |

Tests: 252 test functions in `CoreTests/` for these files (functions that start a line with `func test`: Audit and CodeAudit 83, Organism 70, PRWorkflow, ProcessGraph, PullRequestHistory, StructureOutline and LineRange 46, Development 31, Static 22). All test and fixture files of these groups together are 12,023 lines. A further 19 functions are in `MarkViewHostedTests/AuditHost*.swift` (1,449 lines).

## 3. Port units
Class totals in Swift lines: MECHANICAL 27,978, ADAPT 4,785, REDESIGN 4,640, REUSE 0, DEFER 0, DROP 0. The sum is 37,403. ENG-12 is split between two classes: `AuditSource` (195) and `AuditTools` (232) are ADAPT because they touch git, the file system and external programs, and its other 2,111 lines are MECHANICAL.

| Unit ID | Swift source | Swift lines | Go package or UI folder | Depends on | Class | Difficulty | Tests to port |
|---|---|---|---|---|---|---|---|
| ENG-01 | `OrganismRegex`, `OrganismTextScan` | 73 (plus new code that has no Swift file) | `go/internal/swiftcompat` | JSON encoder and `ProjectPaths` of the core infrastructure slice | ADAPT | M | none in Swift; write table tests for every row of section 6 |
| ENG-02 | none (new Swift package that only reads the reference tree) | 0 | `go/tools/golden-capture` (Swift) and `go/testdata/golden/eng` | macOS CI runner | ADAPT | M | none; it creates the golden files of section 8 |
| ENG-03 | `UnifiedDiff*`, `MyersLineDiff`, `LineRange*`, `PRRevisionFiles`, `ProcessGraph*`, `Workflow*`, `PRWorkflow*`, `PullRequestHistory`, `StructureOutline*` | 2,978 | `engine/textdiff`, `engine/procgraph`, `engine/prworkflow`, `engine/outline` | ENG-01; only `engine/prworkflow` needs ENG-05 | MECHANICAL | M | 46: PRWorkflow 20 in 7 files, `ProcessGraphTests` 16, `StructureOutlineTests` 4, `LineRangeMapperReliabilityTests` 4, `PullRequestHistoryTests` 2 |
| ENG-04 | `StaticBraceSymbolScanner`, `StaticCFamilyDeclarations`, `StaticDeclarationSyntax`, `StaticGoDeclarations`, `StaticKeywords`, `StaticLexer`, `StaticLexicalStripper`, `StaticLocalBindingExtractor`, `StaticPythonSymbolScanner`, `StaticRustDeclarations`, `StaticScriptDeclarations`, `StaticSwiftDeclarations`, `StaticSymbolExtractor`, `StaticSymbolModels`, `StaticSymbolTable` | 2,146 | `engine/static` (scanner files) | ENG-01, types of `engine/procgraph` | MECHANICAL | M | golden symbol tables; no direct Swift suite |
| ENG-05 | `StaticImportParser*`, `StaticChangedSymbols`, `StaticDependencyTracer`, `StaticFileContext`, `StaticIndirectHitCollector`, `StaticLineCandidates`, `StaticRevisionSearch`, `StaticSymbolIndex`, `StaticTargetResolver` | 1,676 | `engine/static` (resolver files) | ENG-04, types of `engine/textdiff` and `engine/procgraph` | MECHANICAL | M | 22: `StaticDependencyTracerChainTests` 6, `...ExclusionTests` 8, `...ResolutionTests` 8 |
| ENG-06 | `OrganismModels`, `OrganismAnatomyModels`, `OrganismLayoutModels`, `OrganismMessageBusModels`, `OrganismRevisionDiff`, `OrganismTraceModels`, `OrganismTraceSpanModels`, `OrganismTraceMappingModels`, `OrganismPlaybackModels`, `OrganismComparisonModels`, `OrganismSnapshotIdentity`, `OrganismTraceImportError`, `OrganismLanguageTable` | 2,746 | `engine/organism` (type files) | ENG-01, `engine/procgraph` | MECHANICAL | M | JSON round trips from golden files |
| ENG-07 | `OrganismModelBuilder`, `OrganismSourceReader`, `OrganismWorkingTree`, `OrganismSources`, `OrganismRenameDetector`, `OrganismStorage`, `OrganismContentSearch`, `OrganismImportResolver`, `OrganismNativeImports`, `OrganismScriptImports`, `OrganismFunctionExtractor`, `OrganismEntryPointDetector`, `OrganismProgramInventory`, `OrganismDependencyLedger`, `OrganismDependencyResolver`, `OrganismTypeReferences`, `OrganismModuleIndex`, `OrganismNoisePaths` | 2,161 | `engine/organism` (builder files) | ENG-05, ENG-06, `proc` | ADAPT | L | 5: `OrganismModelAndLayoutTests` 3, `OrganismLocalSnapshotTests` 1, `OrganismMultiLanguageModelTests` 1 |
| ENG-08 | `OrganismLayout*` (except `OrganismLayoutModels`), `OrganismGeometry`, `OrganismForceRelaxation`, `OrganismCellPacking`, `OrganismCarryForward`, `OrganismOrganPlacement`, `OrganismExchangeHalo`, `OrganismBodyShape`, `OrganismAnatomyLayout`, `OrganismAnatomyScope` | 2,634 | `engine/organism` (layout files) | ENG-06 | MECHANICAL | L | 3: `OrganismCarryForwardTests` 2, `OrganismAnatomyScopeTests` 1 |
| ENG-09 | `OrganismMessageCode*`, `OrganismMessaging*`, `OrganismSystemSites*`, `OrganismBehavior*`, `OrganismBoundarySites`, `OrganismScenario*` | 2,699 | `engine/organism` (site files) | ENG-05, ENG-06, `engine/procgraph` | MECHANICAL | L | 30: `OrganismSystemsSiteIndexTests` 11, `OrganismSystemsTransportTests` 11, `OrganismSystemsTests` 8 |
| ENG-10 | `OrganismAnatomyAnalyzer`, `OrganismArchetypeRules`, `OrganismBodyProfiler`, `OrganismBridgeVesselDetector`, `OrganismChannel*`, `OrganismCodeHints`, `OrganismEnrichment`, `OrganismExternal*`, `OrganismModuleSignals`, `OrganismOrganBuilder`, `OrganismOrganGrouping`, `OrganismOrganRoles`, `OrganismOrganTraits`, `OrganismPayloadLabel`, `OrganismSecurity*`, `OrganismSnippetReader`, `OrganismSystemClassifier`, `OrganismSystemVocabulary`, `OrganismTargetSymbols`, `OrganismVitalFlow*`, `OrganismBoundaries`, `OrganismBoundaryResolution` | 3,639 | `engine/organism` (anatomy files) | ENG-06, ENG-07, ENG-08, ENG-09 | MECHANICAL | L | 20: `OrganismAnatomyTests` 2, `...BackendTests`, `...DesktopTests`, `...RepositoryTests`, `...SecurityTests` 1 each, `OrganismSystemsOrganTests` 7, `OrganismSystemsBoundaryRuleTests` 7 |
| ENG-11 | `OrganismTraceImporter*`, `OrganismTraceJSON`, `OrganismTraceManifest`, `OrganismTraceRedaction`, `OrganismTraceSnapshotResolver`, `OrganismOTLP*`, `OrganismImportedSpanBuilder`, `OrganismSpanResolver`, `OrganismSymbolMatcher`, `OrganismMessageLinker`, `OrganismObservationGapFinder`, `OrganismPlaybackEngine`, `OrganismPlaybackTimeline`, `OrganismComparisonEngine`, `OrganismComparisonDivergences`, `OrganismComparisonMessages`, `OrganismRevisionDiffAnalyzer*`, `OrganismRevisionDiffPairing`, `OrganismRevisionDiffTally`, `Development*` | 3,600 | `engine/organism` (trace and diff files), `engine/development` | ENG-06, ENG-07, ENG-08, ENG-10 | MECHANICAL | L | 43: Development 31, Organism trace files 11, `OrganismAnatomyRevisionDiffTests` 1 |
| ENG-12 | `CodeAudit*`, `AuditScan`, `AuditTextRules`, `AuditRepeatedBlocks`, `AuditProblems`, `AuditRuleCatalogue`, `AuditProjectRules`, `AuditCheck`, `AuditRun`, `AuditSource`, `AuditTools`, `AuditTrend`, `AuditComponents`, `AuditArchitecture`, `AuditRuleCoverage` | 2,538 | `engine/audit` (measure files, and the shared types first) | ENG-05, `proc`; `AuditComponents` needs ENG-07 and ENG-10 | MECHANICAL 2,111, ADAPT 427 | L | 31: `AuditProblemsTests` 18, `CodeAuditTests` 13 |
| ENG-13 | `AuditLayer*`, `AuditReadiness*`, `AuditFindings*`, `AuditPlan`, `AuditReport*`, `AuditChange`, `AuditDiffReader` | 3,749 | `engine/audit` (layers, readiness, findings, report files) | ENG-05, type step of ENG-12 | MECHANICAL | L | 52: `AuditLayersProposalTests` 11, `AuditReportTests` 10, `AuditReadinessTests` 8, `AuditFindingsTests` 7, `AuditLayersTests` 6, `AuditChangeTests` 5, `AuditReadinessProjectTests` 5 |
| ENG-14 | `MarkView/Models/Audit/*.swift` | 2,124 | `go/internal/audithost` | ENG-12, ENG-13, slices for assistants, features, git sources, versioned store, file watcher | ADAPT | L | 19: `AuditHostLayersTests` 8, `AuditHostTests` 7, `AuditHostWatchChangeTests` 3, `AuditHostPassTests` 1 |
| ENG-15 | `MarkView/Views/Audit/`: `AuditView*`, `AuditParts`, `AuditTable`, `AuditLiveView`, `AuditArchitectureView`, `AuditComponentsView`, `AuditLayers*` | 2,405 | `ui/features/audit` (shell, live, architecture, layers) | ENG-14 contract, UI kit slice | REDESIGN | M | new component tests |
| ENG-16 | the other 13 files of `MarkView/Views/Audit/` (`AuditChange*`, `AuditFileView`, `AuditFindingsView*`, `AuditPlanView`, `AuditProblemsView`, `AuditReadiness*`, `AuditRulesView*`, `AuditToolsView`) | 2,235 | `ui/features/audit` (problems, findings, plan, rules, change) | ENG-15 shared parts | REDESIGN | M | new component tests |

### 3.1 Dependency graph and waves
The graph was computed from type declarations and references in the 207 `Core/` files. The only files outside the slice that they use are `CoreFiles` (11 users), `Subprocess` (8), `AppLog` (4), `StoredJSON` (3) and `SubprocessChild` (1).

Strongly connected groups decide the Go packages, because Go forbids import cycles:

| Cycle | Files | Lines | Consequence |
|---|---|---|---|
| Organism core | 58 | 8,275 | one package `engine/organism`; do not split it into sub-packages |
| Audit run, findings, layers, readiness, source, tools, trend, architecture | 9 | 2,130 | one package `engine/audit` |
| Static resolver (`StaticDependencyTracer`, `StaticSymbolIndex`, `StaticRevisionSearch`, `StaticTargetResolver`, `StaticFileContext`, `StaticChangedSymbols`) | 6 | 945 | one package `engine/static`, all in ENG-05 |
| Nine smaller groups of 2 to 4 files | 25 | 3,990 | each lies inside one Go package |

`static` needs the types of `prworkflow` (`WorkflowImpactTypes`) and `PRWorkflowImpactAnalyzer` needs `static`. That is why ENG-03 creates `procgraph` (ProcessGraph and Workflow types) apart from `prworkflow`.

- **Wave 0:** ENG-01 and ENG-02 start at once. ENG-06 and ENG-12 each deliver a "types first" change within their first hours. ENG-06 also writes the Go type declarations that live in logic files (`OrganismBoundaries`, `OrganismMessageCode`, `OrganismSystemSites`, `OrganismBehavior`, `OrganismScenarioSource`) and one `contract.go` with the function signatures of section 4 that return "not implemented". The logic of those files stays with ENG-09 and ENG-10. After this change every agent of the package can compile.
- **Wave 1 (parallel):** ENG-03, ENG-04, ENG-08, and the pure parts of ENG-13 (`AuditLayer*`, `AuditPlan`, `AuditFindings*`).
- **Wave 2 (parallel):** ENG-05, ENG-07, ENG-09, and ENG-15 and ENG-16 against recorded snapshots of an audit run.
- **Wave 3 (parallel):** ENG-10, ENG-11, ENG-12.
- **Wave 4:** ENG-14, then the end to end comparison.

File mapping rule: `OrganismCellPacking.swift` becomes `organism/cell_packing.go`, and so on. One Swift file gives one Go file. This keeps review simple and prevents two agents from editing one file.

## 4. Public contracts to freeze (Go interface/type sketches)
```go
package swiftcompat // ENG-01
func NormalizeNewlines(s string) string          // CRLF then CR to LF; UnifiedDiffTypes.swift:39
func Lines(s string) []string                    // NormalizeNewlines + split, keeps the last empty line
func TrimSpaces(s string) string                 // CharacterSet.whitespaces: space separators and tab, NOT newlines or CR
func PrefixChars(s string, n int) string         // extended grapheme clusters, for prefix(160), count > 140 ...
func Grouped(n int) string                       // 12500 -> "12,500", see section 6.6
func DoubleText(f float64) string                // Swift description: 1 -> "1.0"
func PathExt(p string) string                    // NSString.pathExtension: ".env" -> "", "a.b" -> "b"
func DirName(p string) string                    // NSString.deletingLastPathComponent: "a.go" -> "", never "."
func UnitFloat(key string) float64               // FNV-1a 64, mod 1e6; OrganismLayoutMath.swift:30

package textdiff
func Parse(diff string) []File                   // UnifiedDiffParser.parse
func MapRange(r Range, from, to []string) (Mapped, bool)

package procgraph
type Graph struct{ /* flat JSON of ProcessGraph.swift:5 */ }
func (g *Graph) Validate(lineCounts map[string]int) error
type Scenario struct{ /* ProcessGraph.swift:205 */ }

package prworkflow
func Analyze(in Input) Report                    // PRWorkflowImpactAnalyzer.swift:35

package static
func StripCommentsAndStrings(text string, l Language) []string
func StripCommentsOnly(text string, l Language) []string
func TraceIndirectHits(in TraceInput) []procgraph.ImpactHit

package organism
func BuildFromFiles(o Origin, files map[string]string, hints []EntryHint) *Model
func BuildLiveWorkspace(ctx context.Context, root string, all bool, hints []EntryHint) (*Model, *Layout, map[string]string, error)
func BuildGitRevision(ctx context.Context, root, rev string, all bool, hints []EntryHint) (*Model, *Layout, string, map[string]string, error)
func Enrich(m *Model, files map[string]string, excluded Excluded) *Model
func ComputeInitialLayout(m *Model) *Layout
func CarryForwardLayout(newModel, oldModel *Model, old *Layout, renames map[string]string) *Layout
func Diff(base, target DiffSnapshot) *RevisionDiff
func SaveSnapshot(root string, a *SnapshotArtifact) (string, error)
func LoadSnapshot(root, id string) (*SnapshotArtifact, error) // nil, nil when the file is absent
func ListSnapshots(root string) []SnapshotSummary
func ImportRecording(ctx context.Context, in ImportInput) (*Recording, error)
func Compare(a, b *Recording) (*TraceComparison, error)

package audit
func ReadFiles(ctx context.Context, root string) SourceFiles
func Measure(path, text string) (*FileMeasurement, bool)
func (s *CheckState) Update(ctx context.Context, texts map[string]string, set RuleSettings) (changed []string)
func (s *CheckState) Apply(run *Run, rulesFile []byte, set RuleSettings)
func Markdown(project string, run *Run, src ReportSource) string
```
Consumers outside the slice, found by a reference search: `CodeOrganismStore*`, `OrganismSnapshotLoader`, `OrganismSnapshotBuilds*`, `OrganismTraceLoader`, `OrganismBoundaryStore`, `OrganismRevisionComparison`, `XRayCommand*`, `ProcessGraphStore`, `ProcessDiscovery`, `PRWorkflowImpactRunner*`, `ChangeReviewStore+Loading`, `WorkflowQALinkStore`, `DevelopmentSession*`, `DevelopmentMeasures`, `ContentsPanelView`, `XRaySearch`. They belong to other slices.

`audithost.Host` is owned by one goroutine (D13). It needs four interfaces that replace the Swift protocols it receives (`MarkView/Models/Audit/AuditHost.swift:138`): `ProjectProvider` (AI project folder, database, relative path), `FeatureRecorder`, `AssistantPrompter` (`Busy()`, `Send(text, submit, work)`), and `ChangeSources`.

| Event | Payload |
|---|---|
| `audit.run` | version, checked run, problems, components, hard file count |
| `audit.stage` | listing, measuring(files), history, layers, components, tool(name), change, or none |
| `audit.settings`, `audit.plan`, `audit.feed`, `audit.history` | the stored value |
| `audit.findings`, `audit.pass` | findings file; slices with their state |
| `audit.layers` | idle, reading, ended(reason), review |
| `audit.change` | mode, sources, chosen source, change run, problem |
| `audit.notice` | problem, plan notice, report notice, findings problem |

A run file is megabytes (comment at `AuditHost.swift:115`). Send the run once for each version and let the UI page through long lists; do not send it with every stage event.

## 5. macOS dependencies and the Windows replacement
| Dependency | Evidence | Replacement |
|---|---|---|
| `NSRegularExpression` (ICU) | 59 matching source lines in 13 files, for example `OrganismSnippetReader.swift:31`, `AuditTextRules.swift:61` | Go `regexp`, with the rewrites of 6.1 |
| Swift `Regex` literals | 120 lines in 13 files, for example `OrganismSystemSites+Ports.swift:25` | Go `regexp`, with 6.2 |
| CryptoKit SHA-256 | `OrganismSnapshotIdentity.swift:1`, `OrganismSystemSites.swift:1`, `UnifiedDiffTypes.swift:1` | `crypto/sha256` |
| `Darwin.memmem` | `OrganismTextScan.swift:1` | `strings.Contains` (bytes, same meaning) |
| `OSAllocatedUnfairLock` and a semaphore | `OrganismSourceReader.swift:65` | a buffered `proc.Run` that returns raw bytes |
| `CFBoolean` against `CFNumber` | `OrganismTraceJSON.swift:6`, `AuditLayersAnswer.swift:64` | `json.Decoder` with `UseNumber` and a type switch: JSON `true` must never pass as 1 |
| `Subprocess` running git | `AuditSource.swift:127`, `AuditSource.swift:158`, `AuditReadinessProject.swift:223`, `OrganismSourceReader.swift:9`, `OrganismWorkingTree.swift:42`, `OrganismRenameDetector.swift:8`, `OrganismTraceSnapshotResolver.swift:6` | `proc` (D7), hidden console window |
| `FileManager.enumerator`, `resourceValues` | `OrganismSourceReader.swift:109`, `AuditSource.swift:134` | `filepath.WalkDir`; do not follow symbolic links or junctions |
| Audit tools (Periphery, SwiftLint, ESLint, jscpd) | `AuditTools.swift:5`, `MarkView/Models/Audit/AuditToolRunner.swift:10` | ESLint and jscpd through `node_modules\.bin\<name>.cmd`; Periphery and SwiftLint show "not installed" when they are not found |
| `/private/tmp` alias | `AuditTools.swift:150` | on Windows compare case-insensitively after `filepath.ToSlash`, with 8.3 names resolved |
| `NSPasteboard`, `NSSavePanel` | `AuditHost+Watch.swift:203`, `AuditHost+Report.swift:13` | Wails clipboard and save dialog |
| Swift Charts, `Canvas` | `MarkView/Views/Audit/AuditLiveView.swift`, `MarkView/Views/Audit/AuditArchitectureView.swift` | SVG components in the React shell |

### 5.1 Swift as an oracle on Linux or Windows
The package does not compile outside macOS today. `PollingScheduler`, `DictationInsertion`, `Settings`, `WebHost`, `FileInfo`, `SQLiteSchema` and `PrivateSocket` import AppKit, SwiftUI, WebKit, ImageIO, SQLite3 or Security, and `CoreFiles.swift` calls `Darwin.renamex_np` and `listxattr`.

For this slice alone the position is good. 131 of the 260 files in the folder have no import at all. In the slice, 91 import statements are `Foundation` and only 6 are something else: `CryptoKit` 3, `os` 2, `Darwin.memmem` 1. By direct use, 18 of the 207 files touch a macOS-only symbol or an infrastructure type (`AppLog`, `ProjectPaths`, `AtomicFile`, `Subprocess`, `StoredJSON`, `CFGetTypeID`), and `AuditTools.swift` needs the plain struct `SubprocessResult`. The other 188 files (91 percent) should compile on Linux once small stand-ins for these support files exist.

Assumption: this was read from the source, not compiled, because no Swift toolchain was on the analysis machine. Even if it compiles, Linux results are only a second opinion. Foundation on Linux is a different build of ICU, JSON and `String` bridging, so **macOS CI stays the source of the golden files**. The Linux build is worth one short attempt because it gives agents an oracle on their own machine, without waiting for a runner.

## 6. Behaviour that is easy to break

### 6.1 Regular expressions: patterns that Go RE2 cannot compile
A search of all 207 files for lookahead, lookbehind, backreference, possessive and atomic groups finds **8 patterns**. None uses a possessive or an atomic group. All 8 can be rewritten, so **regexp2 is not needed**. Avoiding it also keeps linear time on untrusted source text and byte offsets; regexp2 reports rune positions and has no timeout unless one is set (its documentation at pkg.go.dev/github.com/dlclark/regexp2).

| Place | Feature | Rewrite in Go |
|---|---|---|
| `AuditLayersReading.swift:174` | `\1` closes the same quote | Two alternatives, one for each quote. The content class excludes both quotes, so the result is the same. |
| `OrganismMessagingSymbols.swift:90` | `\2` | Three alternatives (double quote, single quote, backtick). The content class excludes all three. Take the first non-empty group. |
| `OrganismMessagingSymbols.swift:96` | `\1` | The same with three alternatives. Keep the tail group `(.*)`, which the caller reads. |
| `OrganismBehaviorStorage.swift:136` | `(?=\s\|\(\|$)` | Consume it: `(?:\s\|\(\|$)`. Only groups 1 and 2 are read, never the end of the match. |
| `OrganismScenarioReader.swift:149` | `(?=\s*http\.(?:Get\|Post)\()` | The caller reads `range.upperBound` (line 151). Match the lookahead text after a group that captures `=\s*`, and use the end of that group as the end of the match. |
| `AuditTextRules.swift:61` | `(?<!\.)` and `(?![^{};]*...)` | Match `\bcatch\b([^{};]*)\{\s*\}`. In code, reject a match with `.` before it or with a cancellation word in group 1. After a rejected match continue after the word `catch`, not after the whole match. |
| `AuditTextRules.swift:63` | `(?!\s*await\s+Task\.sleep)` | Match the front part, then test the text that follows with an anchored second pattern. |
| `AuditTextRules.swift:66` | `(?![=A-Za-z0-9_])` | Match the front part, then test the next byte. After a rejected match continue one byte later. |

### 6.2 Regular expressions: patterns that compile and mean something else
There are three dialects: ICU (`NSRegularExpression`, 59 matching lines), Swift `Regex` literals (120 lines) and RE2.

| Construct | ICU | Swift `Regex` | Go RE2 | Rule for the port |
|---|---|---|---|---|
| `\w`, `\d`, `\s` | Unicode | Unicode, by `Character` | ASCII | Use `[\p{L}\p{M}\p{N}_]`, `\p{Nd}` and `[\s\p{Z}\x{85}\v]` through constants of `swiftcompat` |
| `\b` | simple word boundary | **Unicode text segmentation by default** | ASCII | See below |
| `.` | stops at LF, CR, U+0085, U+2028, U+2029 | stops at newlines | stops at LF only | Normalize newlines first |
| `^` and `$` with `anchorsMatchLines` | every line terminator | not used | needs `(?m)`; LF only | `(?m)` on the 10 patterns of `AuditTextRules.swift`, after normalization |
| `$` without that option | also before a last terminator | to be measured | end of text only | Lines have no terminator after normalization, so all three agree |
| `\u{7B}` | not used | used, for example `OrganismBoundarySites.swift:50` | not supported | Write `\{` or `\x7B` |
| `wholeMatch(of:)` | not used | 24 calls | no such call | Wrap as `^(?:...)$`. `\A` and `\z` are also accepted |
| Matching unit | UTF-16 | grapheme cluster | code point | Only matters for combining marks; normalize to NFC only for keys, not for text |

**Word boundaries are the subtle one.** 32 of the 120 lines with Swift literals use `\b`, and no pattern asks for `.wordBoundaryKind(.simple)`. Assumption: with the default kind, `.`, `'` and `:` between two letters do not break a word, so in `ctx.channel.send(` there is no boundary before `channel`, and `\b(ipcRenderer|ipcMain|ipc|queue|channel|ch)\.` (`OrganismSystemSites+Ports.swift:58`) does not match there. RE2 would match and would report an extra port. A thread on forums.swift.org ("Regex default word boundary", 75945) also reports that the default treated almost every position as a boundary in Swift 6.0.2 and was fixed in 6.0.3. The result of today's app can therefore depend on the macOS version.

The 32 places: `OrganismBehavior.swift:112`; `OrganismBehaviorPath.swift:25,46`; `OrganismBehaviorStorage.swift:67,102,110,137,146`; `OrganismBoundarySites.swift:115,167,172,182,185,189,198,203`; `OrganismMessageCode.swift:128`; `OrganismMessagingSymbols.swift:162`; `OrganismMessagingUses.swift:143`; `OrganismScenarioReader.swift:59,63,80,147,148`; `OrganismSystemSites+Ports.swift:58,122`; `OrganismSystemSites+Reading.swift:10,11,15,50,92,157`.

Rule: ENG-02 records the match results of these 32 patterns on a probe file (names after `.`, `'`, `:`, `_`, digits and non-ASCII letters). `swiftcompat` then offers `WordStart(s, i)` that reproduces the recorded behaviour, and ENG-09 uses it to filter RE2 matches. The 32 patterns stay in one table so that a later decision to use simple boundaries is one edit.

RE2 keeps leftmost-first semantics for alternatives and lazy quantifiers, so submatches agree with the other engines. The largest repeat count in the slice is 160, under RE2's limit of 1,000.

### 6.3 Line endings: the largest risk on Windows
In Swift, CR LF is one `Character`. `text.split(separator: "\n")` therefore does **not** split a CRLF file, and the whole file is one line. Six places read file text this way: `AuditChange.swift:308`, `AuditReadinessMeasure.swift:27`, `AuditReadinessProject.swift:125` and `:158`, `OrganismImportResolver.swift:38`, `StructureOutline.swift:63`. Three more places split command output (`AuditRun.swift:64`, `AuditSource.swift:168`, `AuditTools.swift:140`) and one splits a diff (`AuditChange.swift:206`).

Other code normalizes: `StaticLexicalStripper.swift:29`, `UnifiedDiffParser.swift:9`, `UnifiedDiffTypes.swift:40`. `AuditScan.swift:102` splits the raw text, and its `trimmingCharacters(in: .whitespaces)` does not remove CR, so a snippet of a CRLF file can end in CR.

Git for Windows usually checks files out with CRLF (`core.autocrlf=true`), so this is the normal case there and a rare one on macOS. Rules:
1. Every engine works on text after `NormalizeNewlines`. Do it once, where bytes become text (`AuditSource.decoded`, `OrganismSourceReader.decodeTextFiles`, `OrganismWorkingTree.readUTF8Text`).
2. Digests and hashes use the raw bytes, as today (6.4).
3. Sizes stay on raw bytes: the 512 KB limit (`OrganismModelBuilder.swift:7`). The token estimate `(bytes + 3) / 4` (`AuditReadiness.swift:23`) uses normalized text, so that a repository gives the same number on both systems.
4. LF files must give exactly the Swift result. CRLF files must give the result of the same file with LF. This is a deliberate improvement on Swift and must not be compared with a golden file made from CRLF input.

### 6.4 Hash inputs
| Hash | Input | Evidence |
|---|---|---|
| Local edit snapshot id | SHA-256 over files in sorted path order: path, NUL, byte count in decimal, NUL, raw bytes; the first 24 hex digits are used | `OrganismSnapshotIdentity.swift:84`, `:38` |
| Safe file name | up to 36 safe characters, dash, first 16 hex digits of SHA-256 of the id | `OrganismSnapshotIdentity.swift:48` |
| Citation hash of a workflow | SHA-256 of raw bytes, or of the UTF-8 text when made from memory | `UnifiedDiffTypes.swift:22`, `:28` |
| `sourceDigests` | SHA-256 of the text with the byte order mark already removed | `OrganismSystemSites.swift:97` |
| Layout seed | FNV-1a 64, modulo 1,000,000 | `OrganismLayoutMath.swift:30` |
| Repeated blocks | `hashValue` and `Hasher`, seeded at random for each process, compared without checking the text | `AuditRepeatedBlocks.swift:63`, `:68` |

- A working tree with CRLF has other bytes than the git blob with LF. A workflow traced from disk on Windows and checked against a git revision then looks changed (`PRWorkflowCitationVerifier`), and `bindProcesses` drops it. Proposal: when a raw hash differs, compare the hash of the LF text before saying "stale". Never write a second format to disk.
- Repeated blocks: the results do not depend on the seed except for a hash collision. In Go, give each distinct trimmed line an integer id through a map, and use the id sequence as the window key. This is exact.

### 6.5 Order, sorting and equality
- **Map iteration.** Swift dictionaries and sets have a random order in each process, and so do Go maps. Most loops here sort the keys first. The places that do not, and can change a result:

| Place | Effect today | Rule in Go |
|---|---|---|
| `AuditLayersProposal.swift:74` | folders are merged while iterating a grouping made before the merge, so nested parents may merge in another order | iterate sorted parents; the golden case must avoid nested ties |
| `OrganismBodyShape.swift:80` | a floating point sum over `values`; the last bits differ from run to run | iterate sorted ids; compare with a tolerance |
| `OrganismBoundaryResolution.swift:116` | the order of the review entries added for a missing target group (line 119) is random; the homes are safe, because a member named twice is refused (line 61) | iterate sorted keys |
| `PullRequestHistory.swift:46` | JSON without `.sortedKeys`: key order is random | sorted keys |

- **Stable sort.** There are 133 `sort`/`sorted` calls with a closure. Swift's sort is stable in practice, and `AuditScan.ordered` (`AuditScan.swift:149`) relies on it: rule and symbol are not in its key. Always use `slices.SortStableFunc`. Never use `sort.Slice`.
- `max(by:)` and `min(by:)` return the first of equal elements. `slices.MaxFunc` and `slices.MinFunc` do as well. 14 calls use them, for example `AuditFindings.swift:399`.
- **String order.** Swift compares strings by canonical equivalence, Go by bytes. For ASCII and NFC text the order is the same. Keys such as `"10:2"` and `"2:3"` are sorted as text on purpose (`OrganismLayoutModules.swift:65`), and the order of the springs changes the floating point sums. Do not turn them into numbers.
- **String equality.** In Swift a decomposed and a composed `é` are equal and are one dictionary key. Convert paths to NFC where git output and directory walks enter the program.
- `run == current` guards the watch (`AuditHost+Watch.swift:115`). Use a version counter instead of comparing two large values.

### 6.6 Strings, characters and numbers
- Offsets inside these engines are UTF-8 columns in the static engine (`StaticLexer.swift`) and UTF-16 units in `AuditTextRules.swift:75`, where they are only used to find a line number. No UTF-16 offset leaves the slice. Byte offsets are correct in Go.
- `count` and `prefix(n)` count grapheme clusters: 140 then 137 plus `...` (`OrganismSecurityAnalyzer.swift:65`), 160 (`AuditScan.swift:109`, `OrganismContentSearch.swift:70`), 1,600 for a pull request body (`PullRequestHistory.swift:29`). `utf8.count` limits are bytes: 2,048, 600, 512, 400, 256. Keep the two kinds apart.
- `lowercased()` is full Unicode and locale-free, like `strings.ToLower` except for special cases such as `İ`. `range(of:options:.caseInsensitive)` in `OrganismContentSearch.swift:56` needs Unicode case folding.
- `isLetter`, `isNumber` and `isWhitespace` belong to `Character`. `isNumber` includes fractions and other numerals: use `unicode.IsNumber`, not `unicode.IsDigit`.
- `NSString.pathExtension` of `.env` is empty, while `path.Ext(".env")` returns `.env`. `deletingLastPathComponent` of `a.go` is an empty string, while `path.Dir` returns `.`. Module ids depend on this (`OrganismModelBuilder.swift:199`).
- `.formatted()` uses the grouping of the person's locale. The text is English, goes into finding titles and reports, and is stored. Use a comma in Go. The Swift tests call `.formatted()` themselves, so replace those expectations with literals.
- `String(format: "%.1f")` equals `fmt.Sprintf`. `rounded()` rounds half away from zero, as `math.Round` does.
- `"\(times) times"` (`AuditReadiness.swift:242`) and `String(d)` (`OrganismOTLPValue.swift:58`) print `1.0`, not `1`. Use `DoubleText`.
- Report dates are `yyyy-MM-dd` and `d MMM yyyy, HH:mm` in local time with English month names (`AuditReport.swift:15`, `:297`).
- Titles use `−` (U+2212) and `·` (U+00B7) and `≤`; copy them exactly (`AuditTrend.swift:58`, `AuditTools.swift:173`).

### 6.7 Floating point layout
- The same input gives the same layout: Fibonacci sphere, FNV seeds, 120 iterations (`OrganismLayoutModules.swift:112`), up to 24 separation passes there and 80 in `OrganismGeometry.swift:58`.
- `sqrt` is exact in both languages. `sin`, `cos`, `pow` and `log2` come from Apple's math library in Swift and from Go's own code in Go, so the last bits can differ. 120 iterations with `if dist < minDist` branches can make a small difference larger.
- Go may join `x*y + z` into one rounded operation on arm64, but not on amd64. Write `float64(x*y) + z` in the vector type and in the force loops, so that Windows on Intel, Windows on ARM and macOS agree with each other.
- Consequence: compare layouts by properties and by tolerance (section 8), never by bytes. A saved layout must be loaded and carried forward, never computed again, because matched nodes keep their exact saved coordinates (`OrganismLayoutCarryForward.swift:6`). That rule protects a project that is opened by both apps.

### 6.8 Limits and timeouts to keep
| What | Value | Evidence |
|---|---|---|
| Largest source file | 512 KB, no NUL byte, valid UTF-8, byte order mark removed | `OrganismModelBuilder.swift:7`, `OrganismWorkingTree.swift:85` |
| Git calls | rev-parse 10 or 15 s, ls-tree 30 s, cat-file 60 s, ls-files 25, 30 or 60 s, log 120 s with at most 20,000 commits | `OrganismSourceReader.swift:10-165`, `OrganismWorkingTree.swift:16,44`, `AuditSource.swift:129,171`, `AuditRun.swift:59` |
| Files in the audit of a change | 300 | `AuditChange.swift:190` |
| Myers diff | gives up over 4,000 edits | `MyersLineDiff.swift:4` |
| Outline items | 3,000; JSON depth 5 | `StructureOutline.swift:35` |
| Tool output, tool rows | 32 MB, 500 rows; 900 s for Periphery, 300 s for the others | `AuditToolRunner.swift:26`, `AuditTools.swift:104` |
| Semantic pass | 900 s for a call, 5 files in a slice, 30 files by default; proposing layers has no time limit | `AuditSemanticPass.swift:97`, `AuditFindings.swift:286`, `AuditLayersPass.swift:17` |
| Watch | 1.5 s after the last change | `AuditHost+Watch.swift:85` |
| Development activity | 60 s | `DevelopmentSessionDiff.swift:82` |

### 6.9 Paths and git on Windows
- Paths inside every model are project-relative with `/`. Use the Go package `path`, never `path/filepath`, inside the engines. Convert once at the file system edge. `standardizingPath` in `AuditLayersReading.swift:254` becomes `path.Clean`.
- `isSafeRelativePath` (`OrganismModelBuilder.swift:218`) rejects a leading `/`, NUL, `.` and `..`. For Windows it must also reject a drive letter, `:` (alternate data streams), reserved device names such as `con` and `aux`, and names that end in a dot or a space, before a file is written under `.dde/organism/sources/`.
- `git show <commit>:<path>`, `ls-files -z`, `ls-tree -z` and `diff` use `/` on every system. `-C` accepts a native path. The path in `--exclude-from=` (`AuditReadinessProject.swift:231`) should use `/`.
- `cat-file --batch` needs raw binary standard output and LF between object ids on standard input.
- `git log --name-only` runs without `-z` and without `core.quotePath=false` (`AuditRun.swift:59`), so git quotes a non-ASCII path and its churn is lost. The diff call sets the option (`AuditChangeReader.swift:125`). Adding `-c core.quotePath=false` in Go is a fix; list it as a known difference.
- `/.dde/` and `/.git/` are filtered by substring in the watcher (`AuditHost.swift:470`). Convert watcher paths to `/` first.
- Captured sources add a folder of up to 53 characters below `.dde/organism/sources/`. Long repository paths then pass 260 characters. Test this with long paths off.
- Two files that differ only in letter case can exist in a commit but not in a Windows folder. Models built from git are not affected. Writing captured sources must report the clash.
- `node_modules\.bin\eslint` is a shell script on Windows and the runnable file is `eslint.cmd`. Starting a `.cmd` with arguments needs the safe quoting of `proc`.

### 6.10 Known defect to decide on
`StructureOutline.Item.pathJSON` (`StructureOutline.swift:23`) uses `JSONSerialization` without `.withoutEscapingSlashes`. Assumption: it writes `\/` for a key that contains a slash. The page compares the string with `JSON.stringify` output (`MarkView/Resources/Editor/js/editor.bundle.js:2571`), which does not escape slashes, so such a key is not found today. In Go use an encoder with `SetEscapeHTML(false)`, which gives the form the page expects.

## 7. Persistent formats and protocols touched
| File | Writer | Version and form |
|---|---|---|
| `.dde/organism/snapshots/<safe id>.json` | `OrganismStorage.swift:8` | bare object, `schemaVersion` 1, analyzer 2.6.0, visual rules 2.0.0, ISO 8601 whole seconds, pretty printed, sorted keys |
| `.dde/organism/sources/<safe id>/...` | `OrganismStorage.swift:100` | raw bytes |
| `.dde/organism/recordings/<safe id>.json` | `OrganismTraceImporter+Persistence.swift:133` | `schemaVersion` 2; older files are screened again when read |
| `.dde/organism/trace-mappings.json` | `OrganismTraceImporter+Persistence.swift:117` | `schemaVersion` 1; also reads the `mappings` authoring form; an empty `payloadMappings` is left out |
| `.dde/audit/last-run.json`, `findings.json`, `rule-settings.json`, `plan.json`, `feed.json`, `counts.json`, `watch.json`, `tools.json` | `AuditHost+Files.swift` | envelope `{schema, updatedAt, data}`, schema 1 (`MarkView/Models/Shared/SchemaVersionedStore.swift`) |
| `.dde/audit/changes/<name>-<8 hex>/run.json` and `findings.json` | `AuditHost+Files.swift:32` | the same envelope |
| `audit-rules.json` in the project folder | `AuditLayerRules.swift:98` | written by hand-made formatting; byte compare it |
| Bug and feature front matter field `audit_key` | `AuditRecorder.swift:14` | text; found in the first 16,384 bytes |

JSON rules for the shared encoder. 208 type declarations in the slice's `Core/` files are `Codable`; only `AuditRuleSettings`, `OrganismMappingTable` and `OrganismOTLPValue` have hand-written coding.
- An optional that is nil is left out, never written as `null`. An empty array is written as an empty array. In Go use pointers with `omitempty` for optionals and make sure that a nil slice becomes `[]`.
- Decoding is strict: a missing key without a default is an error, and the store then keeps the file and makes a backup. Go's decoder accepts missing keys silently, so each stored type needs a required-key check. Without it a damaged file would be read as empty and replaced.
- An enum with associated values is written as `{"recorded":{"id":...,"kind":...,"path":...}}`, and one without values as `{"undecided":{}}` (`AuditFindings.swift:87`).
- `AuditLevel` and `AuditPeriod` are stored as numbers; all other enums as text.
- Pretty printing uses two spaces and `"key" : value` with a space before the colon, and `/` is written as `\/` unless an option says otherwise. A whole `Double` is written without a fraction. Assumption: these are Foundation rules from general knowledge; golden files settle them.
- Sorted keys: a report on the Apple developer forums (thread 740910) says the order changed with macOS 14. The keys of `modulePositions` are paths, so the order matters for bytes there. Read any order. Write plain byte order, and treat files as equal when their parsed content is equal.
- No stored dictionary in the slice has an enum as its key: `AuditRun` converts `skipped` to text keys (`AuditRun.swift:200`), and `AuditControlNumbers` is not `Codable`.

## 8. Test plan
**Port 1 to 1 (252 functions).** Table tests with the same names. The large text fixtures (`PRWorkflowDiffFixtures.swift`, `StaticDependencyTracer*Fixtures.swift`, `OrganismTrace*Spans.swift`) become files under `testdata/`. `Tests/Fixtures/OrganismExecution`, `OrganismOrders` and `OrganismSystems` are read in place.

**Need a fake or a real tool.** Tests that build a git repository keep the real git. `OrganismTraceCaptureScriptTests` runs `tools/organism/capture-recording.sh`, so on Windows it needs Git Bash; run it on macOS and Linux and use a golden recording bundle on Windows. `AuditHost` tests need fakes for the four interfaces of section 4 and for `proc`. `OrganismAnatomyRepositoryTests` reads the MarkView tree itself and stays valid because the Swift tree stays in the repository.

**Golden files from Swift on a macOS CI runner (ENG-02).** `ci.yml` already has jobs on `macos-latest`. A new package depends on `MarkViewCore` by path, so the Swift tree is not changed. Internal functions are reached with `@testable import` in a debug build. Corpora: the three organism fixtures, the package's own test texts, the MarkView tree at one fixed commit, and three small public repositories in Go, Python and TypeScript at fixed commits. Each corpus is stored with LF.

| Golden output | Checks | Comparison |
|---|---|---|
| Stripped lines, in both modes, for each file | ENG-04 | exact |
| Symbols, imports and container types for each file | ENG-04, ENG-05 | exact |
| Match results of every regular expression on a probe file | ENG-01, ENG-09 | exact |
| Parsed diffs, line maps, impact reports | ENG-03, ENG-05 | exact |
| `OrganismProgramModel` before enrichment, `createdAt` fixed | ENG-07 | exact, as parsed JSON |
| System sites, buses, behavior and scenario | ENG-09 | exact |
| Anatomy without positions | ENG-10 | exact; numbers within 1e-9 |
| Initial and carried layouts | ENG-08 | see below |
| Imported recordings, playback and comparisons | ENG-11 | exact; times within 1e-9 |
| File measurements, problems, readiness, layers and proposal | ENG-12, ENG-13 | exact |
| Report Markdown, with a fixed date, UTC and `en_US` | ENG-13 | exact bytes |
| Stored files as bytes, one of each kind in section 7 | ENG-06, ENG-13 | Go reads them; parsed content is equal after a round trip |
| `safeFilename`, digest, FNV and `DoubleText` for 200 inputs | ENG-01, ENG-06 | exact |

Run the capture twice in two processes. Every value that differs between the two runs is not deterministic in Swift itself; list it and leave it out of exact comparison.

Layout comparison has three levels. (1) Radii and carried positions agree within 1e-9. (2) No overlaps, children inside their parents, centroid at the origin. (3) For small models of at most 5 modules, positions agree within 1e-6; for larger ones record the largest difference and do not fail. The tolerance of level 3 is a starting value, to be set from the first measurement.

**The reverse direction.** A macOS job lets the Swift decoder read files that Go wrote. This is the only real proof of D12.

**New Windows tests.** The same corpus with CRLF gives the result of the LF corpus. Paths with spaces, non-ASCII letters, 300 characters and reserved names. `eslint.cmd` found and run. Two runs give identical bytes on amd64. A Go fuzz test for the lexer, the diff parser and the JSON outline, with the rule that they never panic: Swift code indexes arrays after checks that are easy to lose.

**Speed.** ENG-02 also records the time of each stage on the MarkView tree. RE2 has no fast path for some patterns, so keep the cheap text checks that stand before the patterns today (`OrganismMessagingSymbols.swift:115`).

## 9. Risks and open questions (ranked; say what experiment settles each)
1. **CRLF changes line numbers, hashes and "stale" marks on Windows.** Experiment: clone a repository twice, with `core.autocrlf` true and false, run all engines and compare. This can run as soon as ENG-07 exists.
2. **Swift `\b` differs from RE2 and may differ between macOS versions.** Experiment: the probe file of ENG-02 on two macOS runner images. If they disagree, choose the newer one and write it down.
3. **Agents wait for each other in one 8,275-line package.** The types and the contract file must be merged before wave 1. Check: `go vet ./...` passes on the skeleton.
4. **Go's lenient JSON decoding hides damaged files.** Experiment: delete each required key from each golden file; the Go reader must refuse every one.
5. **Layouts differ in the last digits and drift.** Experiment: compare levels 1 to 3 on the MarkView tree. If drift is visible, users only see it for new layouts, because saved ones are carried forward.
6. **Unicode classes.** Experiment: the probe file includes Cyrillic, Chinese, accented and combining text.
7. **Can the package build on Linux as an oracle?** Experiment: half a day with stand-ins for the support files. Stop if Foundation differences appear in more than a few outputs.
8. **Open question for the owner:** should Go copy today's defects (quoted paths in the history, slash keys in the outline, the CRLF handling) or fix them? This document assumes fix, with one list of known differences.
9. **Open question for the core slice:** who owns the Swift-compatible JSON encoder? ENG-06, ENG-11 and ENG-13 need it in wave 0.

## 10. Objections to D1-D13, if any
- **D12, "byte compatible".** Exact bytes cannot be promised for JSON with sorted keys, for the two reasons in section 7, and they are not needed: readers do not depend on key order. Proposal: "each app reads every file the other wrote, with equal content". Byte equality stays required for `audit-rules.json` and front matter, which people commit and compare.
- **D12 and layouts.** A layout computed by Go is not bit-equal to one computed by Swift. A saved layout stays valid in both.
- No objection to D1 to D11 and D13. D3 fits the Audit screens, which are lists, tables and two drawings. The new Charts and Canvas views are plain SVG and need no chart library.
