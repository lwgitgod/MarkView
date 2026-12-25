# 08 End-to-end QA, built-in browser, Prototype Studio

Paths are relative to `MarkView/` unless they start with another top folder. B = `Models/Browser`, Q = `Models/QA`, P = `Models/Prototype`. Web facts were read on 2026-12-24 and carry a link.

## 1. What it does
- Browser tabs inside the project window: address field, back, forward, reload, downloads to the Downloads folder, saved passwords, sign-in popups that keep `window.opener`, "Save Page as Markdown or PDF", "Pick Element" that sends an element with a picture to the assistant.
- "Preview Web App": finds the web apps of a project, starts the development server in a terminal and shows it.
- Agents drive the same tabs with 13 `browser_*` tools, in the background, without taking the keyboard focus. The person can stop an agent per tab.
- End-to-End QA: a branching scenario (graph editor) of web, HTTP API or native macOS steps with several players. The assistant writes the scenario and decides each move; the person approves the plan and each change on production.
- A run shows every player's picture, a live feed, a review of the screens, one MP4 with subtitles per branch, and files bug reports for failures and defects.
- A finding can be replayed and exported as a standalone Playwright test with a production approval gate.
- Prototype Studio: the assistant builds a clickable HTML prototype from requirements or from existing code, audits every screen, applies review requests, keeps versions, compares with the code, hands changes off as a feature with before and after pictures, and exports a ZIP.

## 2. Size
Measured with `find` and `wc -l`.

| Folder | Files | Lines |
|---|---|---|
| Models/QA | 103 | 17,893 |
| Views/QA | 32 | 5,275 |
| Models/Browser | 24 | 3,465 |
| Views/Browser | 6 | 1,182 |
| Models/Prototype | 47 | 8,596 |
| Views/Prototype | 9 | 1,746 |
| Total | 221 | 38,157 |

Tests: `MarkViewHostedTests/QA*.swift` 69 files, 8,809 lines, 31 test functions, 1,517 assertion calls; `Prototype*.swift` 40 files, 5,293 lines, 18 functions, 836 assertion calls; `Browser*.swift` 7 files, 1,780 lines, 19 functions, 296 assertion calls; `WebPreview*.swift` 8 files, 809 lines, 1 function, 140 assertion calls. Test functions are few and large, so progress must be counted in assertions. An assertion call is a match of `check(`, `expect(` or `XCTAssert...(`.

## 3. Port units
Every one of the 221 files belongs to exactly one unit (checked by a script: no duplicate, none missing). Units below 1,500 Swift lines are small on purpose: the new design is larger than the old code.

| Unit ID | Swift source | Swift lines | Go package or UI folder | Depends on | Class | Difficulty | Tests to port |
|---|---|---|---|---|---|---|---|
| QA-00 | none: spikes S1 to S5 of section 9 | 0 | `go/spikes/browser` (deleted after the decision) | Wails shell window | REDESIGN | L | new spike checks |
| QA-01 | B/BrowserAgentFrames, BrowserWebView, BrowserPagePDF, BrowserSession+Scripts; Views/QA/QAWebWindow | 276 | `go/internal/browser/driver` (interface, fake), `/cdp`, `/wv2` (WebView2 host) | QA-00, atomicfile, pdf merge library | REDESIGN | L | BrowserFrameHostTests (2 of 3 functions), BrowserQAWindowHostTests (1) |
| QA-02 | B/BrowserSession, +Delegates, +Capture, BrowserDownloads, BrowserAddress, BrowserPassword*.swift; Views/Browser/BrowserPopup | 1,281 | `go/internal/browser/session`, `/passwords`, `/address` | QA-01, secrets, settings | REDESIGN | L | BrowserUploadHostTests (1), password function of BrowserFrameHostTests (1) |
| QA-03 | B/BrowserAgentExecutor*.swift, BrowserAgentScripts, BrowserAgentProvenanceScript, BrowserAgentTabs, AgentBrowserRegistration | 1,067 | `go/internal/browser/agent`; page scripts as `.js` files with `go:embed` | QA-02, agent tools slice (tool schemas, socket) | ADAPT | M | BrowserAgentBackgroundHostTests (4), BrowserAgentToolsHostTests (1) |
| QA-04 | B/WebAppPreview*.swift, WebPreview | 964 | `go/internal/webapp` | proc, terminal interface | ADAPT | M | WebPreview*.swift (1 function, 140 assertions), BrowserHostPreviewServerHostTests (4) |
| QA-05 | Views/Browser except BrowserPopup | 1,070 | `ui/browser` | QA-02, QA-04 | REDESIGN | M | new component tests |
| QA-06 | Q/QAScenario, +Problems, QAScenarioEdit, QAPlan, QAPlanDraft, QAGate, QAEffort, QAInputMark, QARun, QAStore, QARunRetention, QARunCleanup, QATriage, QAAttachments, QALanguage, QACredentials, QAGraphLayout, QAAPI | 2,668 | `go/internal/qa/scenario`, `/store` | swiftjson, schemastore, atomicfile | MECHANICAL | M | QAScenarioHostTests*.swift (22 files, 1 function, 582 assertions; shared with QA-07 and QA-08), QARetentionHostTests*.swift (7 files, 2 functions, 120) |
| QA-07 | Q/QAGeneration, QAGenerator, QAAnswerReader, QAActions, QAReview, +Prompt, QAPageEvidence, QAPageEvidenceScript, QAAPIClient, QAAPIActor, QARunAssistant | 2,163 | `go/internal/qa/assist`, `/api` | QA-06, AI operation slice | MECHANICAL | M | QAReviewHostTests*.swift (7 files, 1 function, 146), QAPageEvidenceChecks*.swift (6 files), QAAPIHostTests (1) |
| QA-08 | Q/QARunner*.swift, QARunControl, QARunDrivers, QARunModel*.swift, QARunArchive, QAModel*.swift | 2,790 | `go/internal/qa/run` | QA-06, QA-07, QA-10, QA-12 | ADAPT | L | QARunSideBySideHostTests (9) |
| QA-09 | Q/QAWebActor*.swift, QAWebRecordingScripts, QATestImage, QARegressionWebKitDriver*.swift, QARegressionDriverScript*.swift | 2,028 | `go/internal/qa/web` | QA-01, QA-03, QA-08 interfaces, QA-11 types | ADAPT | L | QAWebFaultTests (3), QARegressionExportHostTests+Locators (1) |
| QA-10 | Q/QABug*.swift, QAFeatureStoreBugSink, QATriageService | 1,015 | `go/internal/qa/bugs` | QA-06, front matter, feature store | MECHANICAL | S | QABugsHostTests*.swift (6 files, 1 function, 151) |
| QA-11 | Q/QARecordedAction, QASecretGuard, QAVisualDiff, QARegressionTest, QARegressionAssertion, QARegressionApproval, QARegressionExporter*.swift, QARegressionRuntime*.swift | 3,260 | `go/internal/qa/regression` | QA-06 | MECHANICAL | M | tools/tests/qa-playwright-export (12 files, 2,432 lines) |
| QA-12 | Q/QAVideoWriter, QAFrameComposer | 596 | `go/internal/qa/video`, `/mf` | QA-00 (S4) | REDESIGN | L | QAVideoHostTests*.swift (6 files, 1 function, 105) |
| QA-13 | Q/QANative*.swift, Views/QA/QANativePermissionsView | 2,204 | later `go/internal/qa/native` | QA-08 | DEFER | L | ManualNativeQA*.swift (9 files, 1 function, 97), QALiveAccessibilityHostTests (2), tools/tests/QANativeBehaviorChecks.swift |
| QA-14 | Views/QA: QAViews, QAGraphCanvas, QAGraphWheel, QAEditorView, QABranchList, QAInspector, +Players, +Environments, QALoginForm, QAAPIRequestEditor, QAGenerateSheet, +Discussion | 2,104 | `ui/qa/scenario` | QA-06, QA-07 | REDESIGN | M | new component tests |
| QA-15 | Views/QA: QARunPanel, QARunViews, QALiveRunView+Results, QARunReportViews, QAViewerViews | 1,224 | `ui/qa/run` | QA-08 | REDESIGN | M | new component tests |
| QA-16 | Views/QA/QARegression*.swift, QALocatorEditorView | 1,886 | `ui/qa/regression` | QA-22 | REDESIGN | M | new component tests |
| QA-17 | P/PrototypeFiles*.swift, PrototypeBaseline, PrototypeStyles, PrototypeStyleCopier, PrototypeTailwind, PrototypeThemes, PrototypeShellStructure, PrototypeEmbedded, PrototypeReference, PrototypeExport, PrototypeImages | 2,329 | `go/internal/prototype/files` | swiftjson, atomicfile, project paths | ADAPT | M | PrototypeFilesHostTests*.swift (9 files, 1 function, 252), PrototypeStaticHostTests*.swift (5 files, 4 functions, 191), PrototypeBaselineHostTests (1), PrototypeThemeHostTests (1) |
| QA-18 | P/PrototypeAI*.swift, PrototypePrompts*.swift, PrototypeSchemas, PrototypePlan, PrototypeProgress | 2,547 | `go/internal/prototype/ai` | QA-17, AI operation slice | MECHANICAL | M | PrototypeDeadline*.swift (13 files, 2 functions, 145) |
| QA-19 | P/PrototypeRuntime*.swift, PrototypeAudit*.swift, PrototypeFidelity | 1,641 | `go/internal/prototype/runtime`, `/audit` | QA-01, QA-17, goja | ADAPT | M | PrototypeRuntimeHostTests*.swift (4 files, 1 function, 39), PrototypeFidelityHostTests (1), PrototypeWebHostTests*.swift (3 files, 3 functions, 10) |
| QA-20 | P/PrototypeSession*.swift, PrototypeHandoff*.swift, PrototypeFeatureWriter | 2,079 | `go/internal/prototype/session` | QA-17, QA-18, QA-19, feature store | ADAPT | M | PrototypeFixRoundHostTests (1), PrototypeOwnershipHostTests (1), PrototypeDataHostTests (2) |
| QA-21 | Views/Prototype/*.swift | 1,746 | `ui/prototype` | QA-20 | REDESIGN | M | new component tests |
| QA-22 | Q/QARegressionReplay, QARegressionReplayEngine, QARegressionDraft*.swift, QARegressionExportModel*.swift | 1,219 | `go/internal/qa/replay` | QA-09, QA-11, proc | ADAPT | M | QARegressionExportHostTests*.swift without +Locators (7 files, 6 functions) |

Lines by class: MECHANICAL 11,653; ADAPT 14,117; REDESIGN 10,183; DEFER 2,204; REUSE and DROP 0. The JavaScript inside Swift strings is reused as text; it is counted in its unit.

Order: wave 1 is QA-00, QA-06, QA-11, QA-17, QA-04, QA-10. Wave 2 is QA-01, QA-07, QA-12, QA-18. Wave 3 is QA-02, QA-03, QA-08, QA-19. Wave 4 is QA-09, QA-20, QA-22. The four UI folders start as soon as the snapshot types of their Go unit are frozen.

Two files outside this slice do its work: `Bridge/PrototypeSchemeHandler.swift` and `Bridge/PrototypeScreenshots.swift`. QA-19 should own their Go replacement. `Models/Workspace/BrowserHost.swift`, `BrowserHost+Preview.swift` and `PrototypeStudioHost.swift` belong to the workspace slice.

## 4. Public contracts to freeze

### 4.1 BrowserDriver
One interface, two real implementations and one fake: `wv2` (WebView2 through COM, commands through `CallDevToolsProtocolMethod`), `pipe` (Chrome or Edge started with `--remote-debugging-pipe`, for macOS, Linux and CI), `drivertest.Fake` (scripted answers). `cdp.Conn` is the only thing the two real ones differ in, plus window placement.

```go
package driver

type Isolation int
const (
    SharedProfile Isolation = iota // the person's browser: persistent profile "browser"
    PrivateProfile                 // QA player, replay, prototype pictures: nothing on disk, nothing shared
    PreviewProfile                 // Prototype Studio preview: persistent, no shared cookies with the browser
)
type World int
const ( PageWorld World = iota; AppWorld ) // AppWorld is the isolated world "markview"
type RunAt int
const ( DocumentStart RunAt = iota; DocumentEnd )

type Script struct { Source string; At RunAt; MainFrameOnly bool; World World }
type Channel struct { // window.webkit.messageHandlers.<Name>.postMessage in World
    Name string; World World
    Handle func(from Frame, body json.RawMessage) // Frame comes from the browser, never from the message
}
type SiteFolder struct { Host, Root string } // https://<Host>/ answered from Root by the lookup rules of 6.6
type Options struct {
    Isolation Isolation; Viewport Size; Placement Placement // Offscreen or Embedded{Window, Rect}
    Scripts []Script; Channels []Channel; Sites []SiteFolder
    Policy Policy // the page's questions, see below
}
type Factory interface { Open(ctx context.Context, o Options) (Tab, error); Close() error }

type Tab interface {
    Navigate(ctx context.Context, url string) error
    Reload(ctx context.Context) error; Back(ctx context.Context) error; Forward(ctx context.Context) error; Stop()
    State() State              // URL, Title, Loading, Progress, CanGoBack, CanGoForward, LoadError, Version
    Events() <-chan Event      // StateChanged, Popup, DownloadChanged, Crashed, UserInput
    // Call runs body as an async function whose parameters are the keys of args (callAsyncJavaScript).
    Call(ctx context.Context, f FrameID, w World, body string, args map[string]any, out any) error
    AddScript(ctx context.Context, s Script, alsoNow bool) (remove func(), err error)
    Frames() []Frame           // ID, ParentID, URL, Origin, IsMain
    FrameOf(ctx context.Context, parent FrameID, elementSelector string) (FrameID, error)
    FrameTransform(ctx context.Context, f FrameID, scroll bool) (x, y, sx, sy float64, err error)
    Click(ctx context.Context, p Point) error             // trusted: move, press, release at main viewport CSS pixels
    InsertText(ctx context.Context, f FrameID, text string) error // trusted input event at the focused field
    Key(ctx context.Context, f FrameID, name string) error        // trusted; ErrUnknownKey
    Screenshot(ctx context.Context, clip *Rect, scale float64) ([]byte, error) // PNG; ErrNotVisible
    PDF(ctx context.Context, o PDFOptions) ([]byte, error)
    SetViewport(ctx context.Context, s Size, scale float64, darkMode *bool) error
    Place(p Placement) error; SetVisible(bool) error; SetFocusable(bool) // SetFocusable(false) = suppressesFirstResponder
    Close() error
}
type Policy interface { // called synchronously; must answer
    Navigation(NavigationRequest) NavigationDecision // Allow, Cancel, Download, OpenExternally
    NewWindow(NewWindowRequest) NewWindowDecision    // PopupVisible, PopupHidden, Handled
    Dialog(DialogRequest) DialogAnswer               // alert, confirm, prompt, beforeunload
    ChooseFiles(FileRequest) []string                // nil cancels
    Permission(PermissionRequest) bool
    Certificate(host string) bool                    // true only for BrowserAddress.isLocal
    DownloadTarget(suggested string) string
}
```
Errors that callers test: `ErrFrameGone`, `ErrNotVisible`, `ErrClosed`, `*ScriptError{Message}` (Swift reads `WKJavaScriptExceptionMessage`, B/BrowserAgentExecutor.swift:140).

### 4.2 Swift protocol to Go interface
| Swift | Go |
|---|---|
| `BrowserSessionHost` (B/WebPreview.swift:36) | `session.Host{OpenInNewTab(s, url, activate); Picked(s, element, pngPath); StartWebApp(s, target); ShowTerminal(s)}` |
| `BrowserAgentTabs` (B/BrowserAgentTabs.swift:7) | `agent.Tabs{Tabs(); Active(); Open(url, name)}` and `Run(ctx, tool, args) Reply{Text, IsError, PNGBase64}` |
| `QAActorDriver` (Q/QARunDrivers.swift:7) | `run.ActorDriver` with the same 11 methods, each with a context |
| `QADriverFactory`, `QAAssistant`, `QARunObserver` | `run.DriverFactory`, `run.Assistant`, `run.Observer` |
| `QAAPIExecuting` | `run.APIExecutor{Execute(ctx, APIRequest) (APIResult, error)}` |
| `QARunLinks` (Q/QARunCleanup.swift:14) | `store.RunLinks{WithLock(root, fn) error; LinkedRunIDsLocked(root) (set, error)}`, implemented by the Cockpit slice |
| `QABugSink` (Q/QABugFiler.swift:26) | `bugs.Sink` with the same 5 methods |
| `QARegressionBrowserDriver`, `QARegressionCommandRunner` (Q/QARegressionReplay.swift) | `replay.Browser`, `replay.CommandRunner` |
| `UserPrompts` | shared `prompt.Asker`; `QAPlayerPrompts` answers nil and gives the test image to a file chooser |

### 4.3 Functions other slices call today
Cockpit: `store.LoadScenarios`, `store.SafeID`, `passwords.All`, `regression.LeakedSecretPatterns`, a run started through `run.Model`. Workflow editor: `store.LoadScenarios`, `store.ConfigFolder`. UI Studio and the browser host: all of `webapp`. Agent tools: `files.LoadManifest`, `files.Read`, `files.ComponentMarkers`, `files.ParseReference`, `session.Changes`. Workspace: `files.MigrateLegacy` on project open.

### 4.4 Events to the UI (versioned snapshots, D13)
`browser:tab` {id, version, snapshot}, `browser:tabs`, `qa:model`, `qa:run`, `qa:runfeed` (append only, with the last id), `qa:playerframe` {tile, url, number} (the picture is fetched over the asset handler, never sent inside an event), `qa:archive`, `qa:export`, `prototype:session`, `prototype:activity`. A picture for each action of three branches would block the event channel, so pictures must go by URL.

## 5. macOS dependencies and the Windows replacement

### 5.1 WKWebView, feature by feature
| Use | Evidence | WebView2 with CDP |
|---|---|---|
| Shared persistent store for tabs | B/BrowserSession.swift:257 | own user data folder `%LOCALAPPDATA%\MarkView\browser`, profile `browser` |
| Non-persistent store per QA player and replay | Q/QAWebActor.swift:45, Q/QARegressionWebKitDriver.swift:23 | `CreateCoreWebView2ControllerWithOptions` with a unique `ProfileName` and `IsInPrivateModeEnabled` ([profiles](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/multi-profile-support)). A unique name per player is required, or two private players could share a session (Assumption; S3 tests it) |
| User scripts, start and end, main frame or all frames, `.page` or `.defaultClient` world | B/BrowserSession.swift:277-293 | `Page.addScriptToEvaluateOnNewDocument` with `worldName:"markview"` for the app world. CDP has no "document end": wrap in a `DOMContentLoaded` listener. Main frame only: start with `if (window !== window.top) return` |
| Content world isolation of the password script | B/BrowserPasswordScript.swift:3-6 | isolated world. The password must never pass through the page world |
| Message handlers | B/BrowserAgentFrames.swift:19, B/BrowserSession.swift:259, Q/QAWebActor+Faults.swift:57, Views/Prototype/PrototypePreview.swift:84 | `Runtime.addBinding` with `executionContextName` for the app world. A prelude defines `window.webkit.messageHandlers.<name>.postMessage(b)` as `binding(JSON.stringify(b))`, so the scripts stay unchanged |
| Sender origin is trusted from WebKit | B/BrowserPasswordScript.swift:109-112 | map `executionContextId` to frame and origin from `Runtime.executionContextCreated`. Never read the origin from the message |
| `callAsyncJavaScript(body, arguments, in:, contentWorld:)` | B/BrowserAgentExecutor.swift:135 | `Runtime.callFunctionOn` with `async function(k1, k2) {body}`, `awaitPromise`, `returnByValue`, `executionContextId`. Arguments stay data, never script text |
| Frames through `WKFrameInfo` and a token handshake | B/BrowserAgentFrames.swift:46-59 | `Target.setAutoAttach` with `flatten` and `waitForDebuggerOnStart`, plus `CallDevToolsProtocolMethodForSession` for out-of-process frames ([reference](https://learn.microsoft.com/en-us/dotnet/api/microsoft.web.webview2.core.corewebview2.calldevtoolsprotocolmethodforsessionasync)). Drop the `postMessage` handshake; resolve an `iframe` element to its frame with `DOM.describeNode`. Keep the refs `f1:e12` |
| Trusted mouse and keys (`NSEvent` sent to the view) | B/BrowserAgentExecutor+Input.swift:78-90, 170-189; Q/QARegressionWebKitDriver+Actions.swift:110-127 | `Input.dispatchMouseEvent`, `Input.dispatchKeyEvent`, sent on the main session. Coordinates are CSS pixels, so `windowPoint` disappears |
| Trusted text (`NSTextInputClient.insertText`) | B/BrowserAgentExecutor+Input.swift:118 | `Input.insertText`, then the same `typedValue` check and script fallback |
| Focus never stolen in background work | B/BrowserWebView.swift:15-27, B/BrowserSession.swift:107-134 | first release: keep the script click and script type for `background:true`, exactly as Swift does. `Emulation.setFocusEmulationEnabled` for QA players |
| Snapshot | B/BrowserSession+Capture.swift:81, Q/QARegressionWebKitDriver+Checks.swift:153-158 | `Page.captureScreenshot` with `clip` and `scale`. A background tab keeps today's refusal message (B/BrowserAgentExecutor.swift:146) |
| QA window at x = y = -30000 that claims to be visible | Q/QAWebActor.swift:48-57, Views/QA/QAWebWindow.swift | off-screen top-level HWND, `IsVisible=true`, environment started with `--disable-features=CalculateNativeWinOcclusion` and `--disable-backgrounding-occluded-windows` (S2) |
| Whole page PDF, one slice per page | B/BrowserPagePDF.swift | `Page.printToPDF`. This is a visible change: print layout instead of screen layout. Use `Emulation.setEmulatedMedia` "screen" and a paper size with the ratio 842/595, and keep the 300 page limit |
| Alerts, confirm, prompt | B/BrowserSession+Delegates.swift:113-152 | `AreDefaultScriptDialogsEnabled=false` and the `ScriptDialogOpening` event with a deferral |
| Popups that keep `window.opener` | B/BrowserSession+Delegates.swift:83-111, Views/Browser/BrowserPopup.swift | `NewWindowRequested` with `put_NewWindow`. The new view must have the same environment and profile, must never have navigated, and its scripts must be added before `put_NewWindow` ([rules](https://learn.microsoft.com/en-us/microsoft-edge/webview2/reference/win32/icorewebview2newwindowrequestedeventargs)) |
| Downloads | B/BrowserSession+Delegates.swift:178-199 | `DownloadStarting`: set `ResultFilePath`, `Handled=true` to hide the Edge panel. The `Content-Disposition: attachment` rule needs no code |
| File chooser answered by code | Q/QAWebActor.swift:255-258, delegate line 166 | `Page.setInterceptFileChooserDialog` and `DOM.setFileInputFiles` with the `backendNodeId` |
| Self-signed certificates of local servers only | delegate line 73 | `ServerCertificateErrorDetected`, allow only when `isLocal(host)` |
| Camera and microphone | delegate line 156 | `PermissionRequested`, `SavesInProfile=false`; deny while automating or not on screen |
| Other URL schemes go to their app, only on a manual click | delegate lines 17-25 | `LaunchingExternalUriScheme`: cancel, then ShellExecute under the same three conditions |
| Context menu entries | B/BrowserWebView.swift:53-65 | `ContextMenuRequested`: insert three items at the top |
| User agent suffix "Version/17.0 Safari/605.1.15" | B/BrowserSession.swift:263 | do not set it. WebView2 already names Edge |

Rules for the WebView2 host. All COM calls for one controller run on the thread that created it, and that thread needs a message loop. Embedded tabs use the Wails main thread. QA players, replays and prototype pictures use a second locked thread with its own loop, so a run cannot freeze the window. Policy callbacks block a page until answered: they must take a deferral and never wait for a Go mutex that the UI thread may hold. The browser environment uses another user data folder than the Wails shell, because the browser arguments differ. Password autosave and general autofill of Edge must be off, since MarkView has its own.

The Wails module ships generated bindings without cgo: `wailsapp/go-webview2/pkg/webview2` has `ICoreWebView2Environment10`, `ICoreWebView2ControllerOptions` with `PutProfileName` and `PutIsInPrivateModeEnabled`, the DevTools event receiver and `PutNewWindow` ([index](https://beta.pkg.go.dev/github.com/wailsapp/go-webview2/pkg/webview2)). I could not confirm the method for sessions on `ICoreWebView2_11`; QA-00 checks it and adds the vtable entry if it is missing.

### 5.2 How a tab is shown inside the window
| Option | For | Against |
|---|---|---|
| A. Wails `WebviewPanel` (pull request 4880) | maintained by the framework, Windows, macOS 14 and GTK | the copy read (stored 2026-09-27) shows it open and under review; `URL()` returns the last address asked for, not redirects; nothing seen for CDP, profiles, dialogs, popups or downloads ([PR](https://github.com/wailsapp/wails/pull/4880)) |
| B. Own child HWND with our own WebView2 controller | full API, real input, IME, accessibility, hardware video, own profile | our COM code; HTML of the shell cannot be drawn over it |
| C. Separate window | simplest | a tab is no longer in the window; breaks panels, tab order and focus rules |
| D. CDP screencast into a canvas | HTML can overlay it; works for remote views | JPEG or PNG frames, delay, no IME, no screen reader, no native selection or context menu |

**Recommendation: B, with option D's idea only for the QA player tiles, which already are pictures.** The React tab renders an empty box; a `ResizeObserver` sends its rectangle times `devicePixelRatio` to Go, which calls `put_Bounds`. Panel layout from option A can replace the placement code later, because only `Place` and `SetVisible` touch it. The HTML overlay problem has one rule: when a menu, sheet or dialog of the shell intersects the box, the shell asks for a frozen frame (`Screenshot`), shows it as an image and hides the HWND; it shows the HWND again when the overlay closes. The same rule serves UI Studio, which needs the same host.

On macOS and Linux later, embedded tabs need a third implementation over WKWebView or WebKitGTK, while QA players can use the `pipe` driver.

### 5.3 QA browser: WebView2 off screen or headless Edge
Use the `wv2` driver for QA players on Windows. Headless Edge through a pipe would be simpler, but the policy `RemoteDebuggingAllowed` can forbid it ([policy](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-browser-policies/remotedebuggingallowed)) and the CIS Edge benchmark asks for exactly that. Assumption: `CallDevToolsProtocolMethod` is not affected by the policy; S5 tests it. Keep the `pipe` driver as the fallback and for CI.

### 5.4 Video: replacement of AVAssetWriter
Swift draws the players side by side with a subtitle band and writes H.264 in MP4 at 10 frames per second (Q/QAVideoWriter.swift:220, 262-281).

| Option | Result |
|---|---|
| Media Foundation `IMFSinkWriter` by COM without cgo | H.264 in MP4, no extra download, about 15 COM methods. The MP4 sink supports H.264 since Windows 7 ([sink](https://learn.microsoft.com/en-us/windows/win32/medfound/mpeg-4-file-sink)). Missing on Windows N editions without the Media Feature Pack |
| Bundled ffmpeg | works everywhere, but adds tens of megabytes. A build with x264 is GPL; an LGPL build needs a separate H.264 encoder and leaves the patent question open. Reject |
| WebCodecs `VideoEncoder` in a hidden WebView2 page and a small MP4 muxer | cross platform, text shaping by the browser. H.264 support must be asked with `isConfigSupported`; VP9 in MP4 is not played everywhere ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/WebCodecs_API/Codec_selection)) |
| Animated WebP or GIF | no seek, large, breaks `branch-<n>.mp4` |

**Recommendation:** Media Foundation first, WebCodecs as the fallback, behind `video.Encoder{WriteBGRA(frame, index) error; Finish() error; Abort() error}`. When neither works, the run continues without a video and says so, as Swift does today (Q/QARunModel+Video.swift:21). Keep the file name `branch-<n>.mp4`. Details that decide success: lock the OS thread and use a multithreaded apartment; `MFVideoFormat_RGB32` with a negative default stride or flipped rows; BT.709 attributes; even width and height; sample time in units of 100 ns from the frame index. Two players are 2,312 pixels wide and four are 4,632 (Q/QAFrameComposer.swift:14-20), which is beyond the 4,096 that many H.264 encoders accept, so scale the whole frame down above 4,096.

Drawing: `image/draw`, `golang.org/x/image/draw` (CatmullRom), `golang.org/x/image/vector` for rounded boxes, and `github.com/go-text/typesetting` for shaping. Subtitles are in the scenario's language, so a font fallback chain from the Windows font folder is needed (Segoe UI, then Microsoft YaHei, Malgun Gothic, Yu Gothic, Segoe UI Symbol).

### 5.5 Native application QA: DEFER
Swift reads and drives another app with the Accessibility API (Q/QANativeAccessibility*.swift, 748 lines) and captures its window with ScreenCaptureKit (Q/QANativeCapture.swift). Reasons to defer: the roles are macOS names (`AXTable`, `AXOutline`, Q/QANativeSelection.swift:22) that prompts and tests depend on; an application is named by a bundle identifier; Windows needs UI Automation and Windows Graphics Capture, both large COM or WinRT surfaces with no gain for the web and API flows.
First release: a scenario with `appKind: "nativeMacOS"` opens, is listed and can be edited; its plan is blocked with one clear sentence. Later phase: `IUIAutomation` with a cache request instead of `AXUIElement`, `Invoke`, `Value`, `SelectionItem`, `ExpandCollapse` and `Scroll` patterns instead of actions, `SendInput` for keys, Windows Graphics Capture (or `PrintWindow`) for pictures. No permission page is needed, but an elevated application refuses input from a normal process. `QANativeTree`, `QANativeSelection`, `QANativeSnapshot*`, `QANativeEvidence` and `QANativeKeys` are pure and can then be ported 1 to 1.

### 5.6 Everything else
| Swift | Evidence | Go on Windows |
|---|---|---|
| JavaScriptCore runs `seed.js` against a stub | P/PrototypeRuntime.swift:102-124 | `goja` with an interrupt after 2 seconds (Swift has no limit). If goja reports a syntax error, confirm it in a hidden `Tab`, because goja may not know the newest syntax. Never run it in the shell's own web view |
| Keychain internet passwords | B/BrowserPasswords.swift:25-82 | D9 interface with host, user, modified time and listing. Windows Credential Manager: generic credentials, target `MarkView browser/<host>/<user>`, `CredEnumerate` with a prefix. A password blob is limited to 2,560 bytes |
| `proc_pidinfo` sockets and working folder | B/WebAppPreview+Servers.swift:187-232 | `GetExtendedTcpTable` for IPv4 and IPv6 gives the process id. Windows has no public call for another process's working folder: read its process environment block, and accept a process of our own Job Object without that read |
| `/bin/sh`, `PATH=... /bin/sh -c`, `PORT=n cmd`, `${PORT:-8000}` | B/WebAppPreview+Node.swift:66-71, B/WebAppPreview.swift:120, `Models/Workspace/BrowserHost+Preview.swift`:84 | `WebAppTarget` gets `Env map[string]string` and `PathPrefix []string`; no shell assignments in the command text. Use `node_modules\.bin\*.cmd` |
| `.venv/bin/python`, `python3`, `bin/rails` | B/WebAppPreview.swift:158-167 | `.venv\Scripts\python.exe`, then `py -3`, then `python`; `ruby bin\rails server` |
| `python3 -m http.server` for static pages | B/WebAppPreview.swift:120 | an in-process Go file server on 127.0.0.1, so Python is not needed |
| Setup command of a replay `/bin/sh -lc` | Q/QARegressionReplay.swift:53 | Git Bash when found, else `cmd.exe /d /s /c`; tell the person which one ran |
| `/usr/bin/ditto` ZIP | P/PrototypeExport.swift:80 | `archive/zip`, parent folder kept, `/` separators |
| `NLLanguageRecognizer`, confidence 0.6 | Q/QALanguage.swift:9-24 | a small pure Go detector such as `whatlanggo`. Only a prompt sentence depends on it. The confidence scale differs, so tune it on the test texts |
| CryptoKit SHA-256 | Q/QARegressionApproval.swift:99, P/PrototypeBaseline.swift:46 | `crypto/sha256` |
| CoreGraphics and ImageIO PNG | Q/QAVisualDiff.swift | `image/png` to straight RGBA. Swift goes through premultiplied pixels, so half transparent pixels can differ by rounding: port the premultiply and un-premultiply steps |
| `URLSession` in the API client | Q/QAAPIClient.swift | `net/http` with `CheckRedirect` returning `ErrUseLastResponse`, a cookie jar per client and a 2 MiB `LimitReader` |
| `fnmatch` for workspaces | B/WebAppPreview+Workspaces.swift:72 | `path.Match` per segment |
| SwiftUI `Canvas` graph and wheel monitor | Views/QA/QAGraphCanvas.swift:60, QAGraphWheel.swift | SVG in React over the Go layout; wheel zooms at the cursor, Shift plus wheel pans |
| "Open video", "Reveal in Finder" | Views/QA/QARunReportViews.swift:283 | ShellExecute; `explorer.exe /select,` |

### 5.7 Prototype preview, audit and pictures
- `mvproto://site/<path>` exists so that all files share one origin and script errors keep their text (`Bridge/PrototypeSchemeHandler.swift`:7-13). On Windows use an embedded `Tab` with `SiteFolder{Host: "p-<hash of slug>.mvproto.invalid"}` over https, answered by `WebResourceRequested`. The host is a hash because a slug may hold letters outside ASCII.
- Do NOT host the preview in a same-origin iframe of the shell (this limits D4). The files are written by an assistant. In the shell's origin their script could call the Wails bindings.
- The preview needs user scripts before the first paint (theme, pick, audit), element pictures and three channels (`mvPick`, `mvError`, `mvAudit`), so it needs the driver anyway.
- Audit: `window.__mvAudit()` is started by an acknowledged request, 8 s to start and 240 s in total (P/PrototypeSession+Checks.swift:222). In Go make it one `Call` with a context, and run it in an off-screen tab, so a hidden Studio tab can be audited too.
- Pictures for a hand-off: private profile, 1280 by 800, load limit 20 s, settle script, longest side 1,600 (`Bridge/PrototypeScreenshots.swift`).

## 6. Behaviour that is easy to break

### 6.1 Text and numbers
- Swift `String.count` and `prefix(n)` count grapheme clusters. Go must use a cluster library (for example `rivo/uniseg`) for: snapshot 8,000 and history 6 (Q/QAActions.swift:111-112), bounded evidence 12,000, review snapshot 6,000 (Q/QAReview.swift:38), API excerpt 16,000 (Q/QAAPIClient.swift:173), subtitle 2,000 (Q/QAVideoWriter.swift:97). JavaScript limits in the page scripts stay UTF-16.
- `QAScreen.signature` drops the query and fragment, everything between `[` and `]` and every character with `isNumber`, then takes FNV-1a 64 and prints hex WITHOUT leading zeros (Q/QAActions.swift:374). `QABugFiler.stableHash` uses the same hash WITH 16 digits (Q/QABugFiler.swift:284). `isNumber` includes characters such as one half, so use `unicode.IsNumber`, not `IsDigit`.
- `safeID`: lower case, ASCII letters and digits, single dashes, 60 characters, "scenario" when empty (Q/QAStore.swift:66). Prototype slugs differ: letters and digits of any script, first 6 words (P/PrototypeFiles.swift:169).
- Run id: UTC `yyyyMMdd-HHmmss-xxxx`, suffix from a UUID in lower case (Q/QAStore.swift:86).
- `URL(string:)`, `URLComponents` and Go `net/url` do not agree on spaces, empty queries, trailing slashes and default ports. This affects `BrowserAddress.url`, `QASecretGuard.scrubURL`, `normalizeTarget`. Make golden files with the Swift app.
- `changesHash` must equal `computeChangesHash` in the exported `regression-runtime.mjs` byte for byte (Q/QARegressionApproval.swift:94, Q/QARegressionRuntime.swift:50). Test the Go function against the real script in Node.
- Go regular expressions have no lookahead. Rewrite `(?!\d)` in the port replacement (B/WebAppPreview+Node.swift:74) and `(?!\s+build)` for parcel (line 137) as code. `\s` and `\b` in Go are ASCII only.

### 6.2 Browser
- Agent refs: `^(?:f[0-9]{1,3}:)?e[0-9]{1,6}$`. Refs are set as `data-mv-ref` and keep their number for the life of the page. A snapshot shows at most 300 elements, 150 clickable elements without a role, 16 frames, 8 levels, 4,000 characters of visible text and 15,000 of page text (B/BrowserAgentScripts.swift, B/BrowserAgentExecutor+Snapshot.swift:48-50). Password and card values never appear.
- `settle`: 150 ms after a load, 350 ms after an action, then poll every 100 ms, at most 30 s (B/BrowserAgentExecutor.swift:119). `waitFor`: default 10 s, limit 60 s, poll 250 ms.
- Reply texts are part of the contract with agents, including the U+2014 dash between address and title in the status line (B/BrowserAgentExecutor.swift:129) and curly quotes. Copy them exactly.
- Open cause: a page signal is valid for 2.0 s; without one, any running automation or a tab without a window means "automated" (B/BrowserSession.swift:201-211). An automated popup stays hidden and is reported; an automated link opens a tab without activating it. The provenance script signals with a synchronous `prompt` that carries a secret token. Keep it: a binding event may arrive after `NewWindowRequested`. The token must be checked before any prompt is shown or recorded.
- After a background tool ends, focus stays blocked for 0.35 s more (line 132).
- Passwords: only https, or http on local hosts; exact host without a leading `www.`; never while an agent used the tab in the last 120 s (line 403); an offer lives 180 s (line 415); `submit` reports are repeated only after 3 s.
- Download name: only the last path component, then `name 2.ext`, `name 3.ext` (B/BrowserDownloads.swift:13). On Windows also replace reserved names (`CON`, `NUL`), the characters `<>:"|?*`, and trailing dots and spaces. Keep the Mark of the Web that WebView2 writes.
- `isLocal` includes `.local`, `.localhost`, 10/8, 172.16/12, 192.168/16 and 127/8, but only whole IPv4 addresses (B/BrowserAddress.swift:28).
- Preview server: wait 180 s, poll 700 ms, probe ports on every third round (`Models/Workspace/BrowserHost+Preview.swift`:112-125). A server of another project on the same port is never shown.
- A `file:` page may read only its folder, or `localReadRoot` (B/BrowserSession.swift:320-328). Chromium treats every file as its own origin: serve local pages through `SiteFolder` instead.

### 6.3 QA run
- Side by side limit 3 (`Models/AI/CLICompletion.swift`:20); 1 when the scenario has a baseline, or any chosen branch has a `state` or `data` condition, or the app is native (Q/QARunner.swift:125).
- A step ends as stuck when the same action was chosen 4 times at the same signature AND scroll position; blocked after 3 failed actions in a row; blocked when a third unusable answer follows two (`>` 2, Q/QARunner+Step.swift:103).
- An assistant answer that arrives after Pause is thrown away and the page is read again (Q/QARunner+Step.swift:64-67).
- Results, reviews and finding numbers follow the order of the plan, not the order of finishing. Each branch has a review queue; queues are read one after another. At most 40 reviews per run (Q/QARunModel.swift:21).
- Stop cancels the run, but saving the run and filing bugs must still finish (Q/QARunModel.swift:165-167). In Go use `context.WithoutCancel`. If the window changed project during the run, no bug is filed.
- The run file is written before the phase becomes finished; videos are closed before both (Q/QARunModel+Finish.swift:6-20).
- `QARunSessions` uses generation counters so that a player created during Close is closed at once (Q/QARunControl.swift:56-77). Port the counters, not only the map.
- Confirmation questions are asked one at a time, and the gate is read again after the wait (Q/QARunner.swift:237-247).
- Fault rules: the last matching list wins, the wrapper is installed once, first rule in the list decides, main frame only, `fetch` and `XMLHttpRequest` only (Q/QAWebActor+Faults.swift). Do not move this to the CDP `Fetch` domain: that also catches page loads and changes the hit count.
- A password never reaches the assistant: `{{password}}` is filled on the way in, and every text on the way out is scrubbed when the password has 3 characters or more (Q/QACredentials.swift:12-35). CDP traffic logs would contain it, so the `cdp` package must not log parameters.
- Retention: 5 newest runs per scenario, plus runs named by bugs or by the Cockpit, plus unfinished runs. When links cannot be read, nothing is deleted (Q/QARunRetention.swift, Q/QARunCleanup.swift).

### 6.4 Video
- First frame index is `max(heldUntil, ceil(time * fps - 1e-6))`. An input mark is held for 0.75 s. Black before the first picture. Time must not go backwards. No picture means no file (Q/QAVideoWriter.swift:324-357).
- Bit rate `width * height * fps * 0.25`, between 500,000 and 20,000,000; key frame every 2 s; no B-frames; band 64 pixels; the band grows by one pixel to make the height even.
- Subtitle: at most 2 lines, font 28 down to 60 percent of the start size, then an ellipsis. Go fonts have other widths, so tests must check rules, not pixels.

### 6.5 Regression export
- A draft is exported only after a replay that FAILED at the expected check, for the same fingerprint. Any edit invalidates it (Q/QARegressionTest.swift:193).
- The production approval is for one run: the run id changes and the confirmation is cleared before the replay starts (Q/QARegressionExportModel.swift:160-165).
- Visual comparison: a pixel differs when its largest channel difference divided by 255 is above the threshold; the size must match exactly.
- Generated files on Windows. `regression-runtime.mjs` starts `/bin/sh` (Q/QARegressionRuntime.swift:256) and `run-local.mjs` starts `npx` without a shell (Q/QARegressionExporter+Runner.swift:65). Both fail on Windows. Add a `process.platform === 'win32'` branch to both. This is a planned difference from the Swift output, so update the Swift text too or list it in the golden test.
- The secret scan runs before any file is written, and paths are checked twice (Q/QARegressionExporter+Write.swift). On Windows also refuse drive letters, `:` streams and reserved names.
- References approved with WebKit will not match Chromium pixels. Drafts are not stored on disk, so only exported tests are affected, and those already run in Chromium.

### 6.6 Prototype
- `validate(path:)` refuses `\`, `..`, hidden parts, the folders `original` and `markview`, and extensions outside html, css, js, json, svg, txt, md, csv; a file holds at most 600,000 bytes (P/PrototypeFiles.swift:135-136, 230). On Windows compare the reserved folder names without case.
- An edit needs its `find` text exactly once, else nothing is written and all problems are listed (lines 301-337). Git on Windows can turn LF into CRLF, and then no multi-line edit matches: normalise to LF for matching and restore the file's line ending on write.
- Baseline fingerprints are SHA-256 of raw bytes and are committed with the project (P/PrototypeBaseline.swift:49-56). With `core.autocrlf=true` every unit looks changed on Windows. When the raw hash differs, compare the hash of the LF form before reporting a change. Never rewrite the stored value for that reason alone.
- Keys in baselines, manifests and references use `/`.
- Restore and snapshot delete the target and copy the tree (lines 364-380). On Windows an open file blocks that: copy to a temporary folder, rename, retry on sharing violations, and serve preview files from memory so no handle stays open.
- Lookup of served files: decode percent signs, refuse NUL and `..`, resolve links, stay under the root, a folder means its `index.html`, `Cache-Control: no-store`, 403 or 404 otherwise (`Bridge/PrototypeSchemeHandler.swift`:47-65).
- Audit words include Russian (`не реализован`, `в разработке`). Store the sources as UTF-8 without BOM.
- Limits: 10 screens from requirements, 40 from code (P/PrototypePlan.swift:21-23); inventory 1,200 files; styles 1.5 MB each, 8 MB in total, 250 files, import depth 6 (P/PrototypeStyles.swift:13-19); fidelity repairs 3; fix round 12 problems, more than 3 files means one run per file; settle 2.5 s; described units 12; description limit 240 s.

## 7. Persistent formats and protocols touched
| Path | Format |
|---|---|
| `.markview/qa/scenarios/<id>.json` | bare `QAScenario`, field `schema` = 1, pretty, sorted keys, slashes not escaped, ISO 8601 whole seconds. Newer schema: listed as unreadable, never written. The file name must equal the id |
| `.markview/qa/workflow-links.json` | written by the workflow slice inside our folder |
| `.markview/preview.json` | input only: `command` (4,096 bytes at most), `port`, `ports` (20 at most), `reuseRunningServer` |
| `.dde/qa/.gitignore` | fixed text of two lines (Q/QAStore.swift:106) |
| `.dde/qa/runs/<run>/run.json` | envelope `{schema, updatedAt, data}`, schema 1; a bare old payload is read. Beside it `branch-<n>.mp4` (n counts the chosen branches from 1) and `frames/<n>.png` |
| `.dde/qa/inputs/<id>/` | copies of attachments, removed after the generation: 12 files, 25,000,000 bytes each |
| `docs/bugs/*.md` and `assets/` | front matter `qa_key`, `qa_run`, `qa_outcome`, `qa_triage`, `ready_to_fix`; the key is `<run>:<branch>` or `<run>:finding:<id>`; pictures `qa-<hash>-<n>-<name>.<ext>`, 8,000,000 bytes at most |
| `docs/prototypes/<slug>/` | `prototype.json` (pretty, sorted, slashes ESCAPED as `\/`, ISO dates), `conversation.json` (compact), `site/`, `versions/v<N>/`, `baselines/v<N>.json` (slashes not escaped), `attachments/` |
| `.dde/prototypes/` | old place, moved once on project open; a conflict is left and reported |
| `.dde/exports/prototypes/<slug>-v<N>.zip` | `prototype/`, `SPEC.md`, `CHANGES.md`, `README.md` under one parent folder |
| Exported test | `<slug>.spec.mjs`, `regression-runtime.mjs`, `playwright.config.mjs`, `run-local.mjs`, `README.md`, optional `reference.png` and `qa-test-image.png` |
| Settings | `browserNeverSavePasswordHosts`, `browser.openTerminalLinksInApp`, `qaRecordVideo`, `qaReviewDepth`, `qa.panel`, `qa.inspectorWidth`, `qa.showApps`, `qa.showPlayers`, `qa.showEnvironments`, `qa.showBaseline`, `prototypeChatWidth`, `prototypePickScreenshot` |

Swift's pretty printer writes `"key" : value` with a space on both sides of the colon, and compact `JSONEncoder` output has no fixed key order. "Byte compatible" (D12) therefore needs one shared Go package, called `swiftjson` in section 3, that all slices use. An optional field that is nil is left out, never written as null.

A native Windows scenario kind must not be added to schema 1: the Swift app would report the file as "Not a QA scenario." Raise the schema to 2 for such files only.

## 8. Test plan
1. **1 to 1 in Go tables, no browser:** QAScenario, QARetention, QABugs, QAReview, QAAPI (with `httptest`), QARunSideBySide (fake drivers exist in `MarkViewHostedTests/QAScenarioHostTests+Fakes.swift`), PrototypeFiles, PrototypeStatic, PrototypeBaseline, PrototypeTheme, PrototypeFidelity, PrototypeDeadline, WebPreview discovery and terminal text.
2. **With `drivertest.Fake`:** agent executor choices (trusted click, script click, refusal), popup and cause rules, password offers, run sessions, replay engine.
3. **With a real WebView2 (tier gui, Windows runner):** BrowserFrame (cross origin frames), BrowserAgentBackground, BrowserUpload, QAWebFault, page evidence, behavioural and visual replay, prototype audit and errors. The fixture server is a small Go server on two ports. A click test must assert `event.isTrusted`.
4. **Golden files made by the Swift app on macOS:** `scenario.json`, `run.json`, `prototype.json`, `conversation.json`, `baselines/v1.json`; signature and hash inputs with their outputs; plan prompts; 60 addresses through `BrowserAddress.url`, `scrubURL` and `normalizeTarget`; one full export bundle for a behavioural, a visual and a production draft.
5. **Node tests reused as they are:** `tools/tests/qa-playwright-export/node-runtime-tests.mjs`, `approval-tests.mjs`, `run-e2e.mjs`, on Windows and Linux. `extract-runtime.py` reads the Swift literals; point it at the embedded `.mjs` files.
6. **Video:** write, then read back with the Media Foundation source reader: frame count, size, duration, colour of a known patch within 6 of 255, no file when there was no picture. Run once with the encoder forced off to test the fallback.
7. **New Windows tests:** CRLF checkout of a prototype; reserved download names; paths longer than 260 characters; two monitors at 100 and 150 percent; server ownership by process id; a file held open during restore; kill of the WebView2 process during a run (`ProcessFailed` must give the outcome interrupted with `applicationCrashed`); a leak test that opens and closes 50 players and counts processes and profile folders.

## 9. Risks and open questions
| Rank | Risk | Experiment that settles it |
|---|---|---|
| 1 | An own WebView2 child window in a Wails v3 window: thread, focus, keyboard shortcuts, DPI, overlay | **S1, 2 days.** Child HWND in a Wails window, resize for 60 s, move between 100 and 150 percent monitors, type Japanese with an IME, Tab in and out, Ctrl+W reaches the shell (`AcceleratorKeyPressed`), open a shell dialog over it with the frozen frame. Pass: no misplaced frame after a resize ends, no lost focus, freeze under 150 ms. Fail: option A, then C. Also confirms how Wails gives the HWND; the public window reference I read does not document it |
| 2 | Off-screen rendering and pictures | **S2, 1 day.** Three off-screen private players for 10 minutes with another app full screen in front. Pass: every `captureScreenshot` returns within 2 s, CSS animations finish, `document.visibilityState` is `visible`. Fail: `pipe` driver |
| 3 | CDP coverage: isolated worlds, out-of-process frames, trusted input, popup order | **S3, 2 days.** Port `MarkViewHostedTests/BrowserFrameHostTests.swift` and the popup test of `BrowserAgentBackgroundHostTests.swift`. Pass: a click in a cross-origin frame has `isTrusted` true and does not activate the window; the provenance `prompt` is answered before `NewWindowRequested`; two private players do not share a cookie |
| 4 | H.264 without cgo | **S4, 2 days.** 600 frames of 2312 by 784 through `IMFSinkWriter`, played on Windows and in QuickTime; the same with WebCodecs. Pass: faster than real time, correct colours, no crash in 100 runs with the race detector |
| 5 | Managed computers | **S5, half a day.** Set `RemoteDebuggingAllowed` = 0 and check both drivers. Check a computer without WebView2 updates |
| 6 | Pages behave differently in Chromium: some checks that passed in WebKit may fail | accept, and say so in the release notes |
| 7 | goja refuses valid new syntax in `seed.js`, and the build then repairs good code | run goja on all `seed.js` files of real prototypes; keep the check in a tab as the judge |
| 8 | Finding the project of a foreign server | compare the process block method with `netstat -ano` for node, python, dotnet and WSL. A server inside WSL or Docker shows as a relay process: treat it as "another process", as Swift does |
| 9 | Memory: each private player is at least one renderer process | measure with 3 branches of 2 players; limit players that are open at the same time if needed |
| 10 | Sign-in pages that refuse an embedded browser | try Google, Microsoft and GitHub by hand in S1 |

Open questions for the owner: (a) Is the change of "Save Page as PDF" from screen layout to print layout acceptable? (b) May agents get trusted input in background tabs on Windows, which Swift does not allow? The proposal is no for the first release, to keep the behaviour equal. (c) Should the Swift exporter get the same Windows branches, so both apps write the same test files?

## 10. Objections to D1-D13, if any
- **D4 (same-origin iframes) must not include prototype previews or any page of the open web.** They need another origin and, for pictures and early scripts, the driver. The rule holds for the first-party editor pages only.
- **D11 is right, with two additions.** The interface must be written against a CDP connection, not against WebView2, so that a second transport stays possible. Also, macOS WKWebView and Linux WebKitGTK do not speak CDP, so embedded tabs there need their own implementation of the same interface. "Windows first, then macOS and Linux" is a new driver, not a recompile.
- **D10 (PDF through WebView2 print)** changes the look of "Save Page as PDF" for web pages, as question (a) says.
- **D12 (byte compatible)** holds for every file in section 7 only with the shared `swiftjson` package. The exported Playwright files are the one planned exception.
- **D5 to D9 and D13:** no objection. This slice uses no SQLite of its own.
