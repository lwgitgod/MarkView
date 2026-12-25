# 03 Editor pages, bridge, PDF, book, presentation

Paths are relative to the repository root. Short forms: `ED/` = `MarkView/Resources/Editor/`, `BR/` = `MarkView/Bridge/`, `MB/` = `MarkView/Models/Book/`, `HT/` = `MarkViewHostedTests/`, `VW/` = `MarkView/Views/Workspace/`.
"Measured" means a command or a test page run for this document. Browser measurements used synthetic pages (no project source) in headless Chromium 159 on Linux, not WebView2 on Windows. Wails facts were read in the source of `github.com/wailsapp/wails/v3` v3.2.0, pdfcpu facts in v0.16.4.

## 1. What it does
- One editor page (`index.html`) per project window shows Markdown (preview, WYSIWYG, source), JSON/YAML trees, canvas files, source code with notes, data files, the X-Ray, the research map and Insight pages. Tabs replace its content; the page is not created again per tab.
- One terminal page (`terminal.html`) per terminal session, and one discussion page (`discussion.html`) per discussion view.
- Pages talk to the app through one declared contract, checked on both sides. A message that does not match is refused and logged without its values.
- Pictures next to a document are shown without changing its text. Data files are streamed to the page.
- Export of the open document as PDF: title page, running heads, page numbers, bookmarks, links, three styles, three page sizes.
- PDF Book: many files and folders become one book with cover, contents and chapters, optionally translated or shortened by an assistant.
- PDF reader tab: thumbnails, outline, search, zoom, password, copy rules, external links. It never writes to the PDF.
- Citation of a PDF passage into a research note or requirement, and reopening it at the exact passage, also after the PDF changed.
- Presentations: generated decks about the project, topic decks on demand, saved reader position, diagrams, images, videos and optional illustrations.

## 2. Size (files, lines, per sub-folder; measured by command)
| Part | Files | Lines |
|---|---:|---:|
| `MarkView/Bridge` | 10 | 2,146 |
| `MarkView/Models/Book` | 10 | 2,177 |
| `MarkView/Views/Book` | 4 | 828 |
| `MarkView/Models/Presentation` | 5 | 1,033 |
| `MarkView/Views/Presentation` | 8 | 1,672 |
| **Swift in this slice** | **37** | **7,856** |
| `WebHost.swift`, `JS.swift` (read only, slice 01) | 2 | 271 |
| First-party JavaScript in `ED/js` (`.js` and `.cjs`, without `editor.bundle.js`) | see note | 57,252 |
| First-party style sheets `ED/css` | 4 | 4,357 |
| `ED/index.html` | 1 | 358 |

Note: `ED/js` has 221 entries including the contract and the generated `editor.bundle.js` (2,077,075 bytes). `tools/web-vendor/editor-inputs.json` lists 193 inputs of that bundle.

JavaScript by feature (files / lines, file name prefix `markview-`): organism 104 / 30,829; architecture 28 / 5,833; ui-studio 14 / 3,936; research 12 / 3,728; code 8 / 1,825; data 9 / 1,761; insight 5 / 1,533; process 5 / 1,133; book 7 / 922.

Vendor files, not reviewed (`ED/vendor/js`, 38 files, plus `ED/vendor/css` with KaTeX, xterm, Prism, canvas and book styles and fonts): codemirror, cytoscape, cytoscape-elk, elk, three, data (sql.js, hyparquet, papaparse, yaml), xterm, d3, mermaid, chart, katex, auto-render, markdown-it with 3 plugins, prism with its languages, js-yaml, dompurify, turndown with its GFM plugin, tailwind-browser. `ED/vendor/css/markview-book.css` and `markview-canvas.css` are first-party although they are in the vendor folder.

## 3. Port units
| Unit ID | Swift source | Swift lines | Go package or UI folder | Depends on | Class | Difficulty | Tests to port (functions) |
|---|---|---:|---|---|---|---|---|
| BRG-01 Contract, dispatcher, page commands | `BR/TypedWebBridge`, `PageMessages`, `WebViewBridge`, `WebViewBridge+Commands` | 1,110 | `go/internal/bridge/{contract,messages,commands}` | core `JS`, `AppLog` (slice 01) | ADAPT | M | `HT/BridgeContractHostTests` (2), `BridgeContractValidationHostTests` (1), `JSCallHostTests` (2), `EditorUntrustedValueHostTests` (1); check files `BridgeContractSamples`, `EditorHostileValuesChecks` |
| BRG-02 Page host: shim, frame layer, asset and file routes | `BR/DataFileSchemeHandler`, `DocumentFileSchemeHandler` | 96 | `go/internal/pagehost`, `go/ui/src/pages/` (`FrameLayer`, `PagePort`), `go/web/shim/` | BRG-01, SHELL-01, SHELL-03, SHELL-04 (`DocumentFiles`, `EditorPage`) | REDESIGN | L | `HT/DocumentFilesHostTests` (3), `EditorCSPHostTests` (1), `WebHostIntegrationTests` (1, core package) |
| BRG-03 Editor assets, Windows overlay, page regression suite | none (`ED/**`, `tools/web-vendor/**`) | 0 | `go/web/editor/` (generated copy), `go/web/overlay/` (patches), `go/web/tests/` (Playwright) | BRG-02 | REUSE | L | `HT/EditorSecurityHostTests` (1), `EditorMermaidHostTests` (1), `EditorLargeDiagramHostTests` (1), `ThemeWebHostTests` (1), `tools/tests/document-files.test.js` |
| BRG-04 PDF engine | `BR/BookPDFRenderer`, `PDFExporter` | 590 | `go/internal/pdfbook/{render,assemble,images}`, `go/ui/src/features/pdfexport/` | `BrowserDriver` (QA-00, QA-01), BRG-02 routes, BRG-05 types | REDESIGN | L | `HT/PDFExportHostTests` (1), `PDFBookRenderingHostTests` (1); checks in `PDFExportDocumentChecks`, `PDFExportLanguageChecks`, `PDFExportShapeChecks`, `PDFExportShowcaseChecks` |
| BRG-05 Book sources, rewriting, export dialog | `MB/BookPDFSource`, `BookPDFTransform`, `BookPDFAssistant`, `BookPDFExportModel`; `MarkView/Views/Book/BookPDFExportView` | 871 | `go/internal/pdfbook/{source,transform,assistant,model}`, `go/ui/src/features/book/` | `AIOperation`, `SideBySide`, `SemanticDatabase` | ADAPT | M | `HT/PDFBookRewriteHostTests` (4) |
| BRG-06 Citation core | `MB/PDFCitation`, `PDFCitationMatcher`, `PDFCitationMarkdown`, `PDFCitationPaths` | 815 | `go/internal/pdfcite` | `FrontMatter`, `YAMLValue`, `ProjectPaths` | ADAPT | M | `HT/PDFCitationHostTests` (1), `PDFCitationRevisionHostTests` (3), `PDFCitationRoundTripHostTests` (1), `PDFCitationIntegrationHostTests` (2) |
| BRG-07 PDF reader | `MB/PDFReader`, `PDFReaderPDFView`; `MarkView/Views/Book/{PDFReaderView,PDFReaderView+CitationBanner,PDFCitationSheet}` | 1,319 | `go/internal/pdfreader`, `go/ui/src/features/pdf/` | BRG-02 routes, BRG-06, SHELL-03, SHELL-08 (`PDFCitationCoordinator`) | REDESIGN | L | `HT/PDFReaderHostTests` (1) with `PDFReaderAccessHostTests`, `PDFReaderTabHostTests` |
| BRG-08 Presentation host and generator | `MarkView/Models/Presentation/*` | 1,033 | `go/internal/presentation` | core `Presentation*` files (slice 01), `AIOperation`, `SchemaVersionedStore`, secrets (D9), `Subprocess` | ADAPT | M | `HT/PresentationsHostTests` (12) |
| BRG-09 Presentation UI | `MarkView/Views/Presentation/*` | 1,672 | `go/ui/src/features/presentation/` | BRG-08, BRG-02 routes, SHELL-03 | REDESIGN | M | `HT/PresentationReaderViewHostTests` (5), `PresentationSlideViewHostTests` (3), `PresentationsListHostTests` (2), `PresentationMarkupIsolationHostTests` (1) |
| (hand-off) | `BR/PrototypeSchemeHandler`, `BR/PrototypeScreenshots` | 350 | owned by QA-19 of slice 08 | | ADAPT | | listed in slice 08 |

Sum: 7,506 + 350 handed off = 7,856. ADAPT 3,829 (plus 350 handed off), REDESIGN 3,677, MECHANICAL 0. No unit is large in Swift; BRG-02, BRG-03 and BRG-04 are large because of new design and tests.

Order: BRG-01 and BRG-02 first (they freeze section 4). BRG-06 and BRG-08 at the same time, they need no page. Then BRG-03, BRG-04, BRG-05, BRG-07, BRG-09. BRG-08 and BRG-09 may be left for the second Windows release without blocking others.

Edges with other slices: SHELL-12 owns `VW/EditorCoordinator*` and decides WHAT is shown; BRG owns HOW it reaches the page. SHELL-04 owns `DocumentFiles`, `EditorPage`, `EditorWindowPrefs`; BRG-02 calls them. AI-11 owns `MarkView/Views/Discussion/`. The terminal slice owns `TerminalSession+Page`. Each of them registers one page with the host of section 4.

## 4. Public contracts to freeze

### 4.1 Messages from the page to the app
`ED/js/bridge-contract.json` declares 36 message types in 3 channels. All 36 go from page to app; there is no declaration for the other direction. Ten types are `mainFrameOnly`. Three types carry a sub-protocol in `action`: `arch` 80 actions, `researchMap` 21, `code` 15 (116 in all).

| Channel | Domain | Types | Count |
|---|---|---|---:|
| `bridge` | Life and diagnosis | `ready`, `jsError` | 2 |
| `bridge` | Document text and state | `contentChanged`, `headingsUpdated`, `scrollPosition`, `saveRequested`, `refreshRequested`, `editorFontSize`, `editorWindowPref` | 7 |
| `bridge` | Navigation | `linkClicked`, `canvasOpenFile` | 2 |
| `bridge` | Assistant requests on text | `translateRequested`, `selectionAction`, `featureAction`, `generateGraph` | 4 |
| `bridge` | Code viewer (15 actions) | `code` | 1 |
| `bridge` | X-Ray and Organism (80 actions) | `arch` | 1 |
| `bridge` | Research map (21 actions), main frame only | `researchMap` | 1 |
| `bridge` | Insight, all main frame only | `insightIframeReady`, `insightDeepDiveClicked`, `insightBreadcrumbClicked`, `insightRequestSave`, `insightRequestUp`, `insightRequestRegenerate`, `insightRequestCustomDeepDive`, `insightRequestExploreAll`, `insightRequestRetrySection` | 9 |
| `discussion` | Discussion page | `ready`, `copy`, `save` | 3 |
| `terminal` | Terminal page | `ready`, `input`, `resize`, `pasteFiles`, `link`, `resolveLinks` | 6 |

`editorWindowPref` is sent by a script the app injects (`MarkView/Models/Workspace/EditorWindowPrefs.swift:35`), not by a file in `ED/js`. Outside the contract, `ED/js/mv-kit.js` (`send`) is the only page code that posts through `messageHandlers` in the four pages; UI Studio, element picking and the browser agent have their own channels in slices 08 and 09.

Go keeps the file as the only declaration, embeds it, and ports the validator with the same messages (`payload.x is missing`, `is not a whole number`, `is not a declared value`...). `BridgeContractSamples.swift` gives the sample of every type.

### 4.2 Calls from the app to a page
Measured: 51 places in `MarkView/` call `evaluateJavaScript(` or `callAsyncJavaScript(`: `BR/WebViewBridge+Commands.swift` 11, `VW/` 11, browser models 8, QA models 7, prototype views 5, terminal models 4, and 1 each in `BookPDFRenderer`, `PDFExporter`, `PrototypeScreenshots`, `Views/Discussion`, `Models/UIStudio`. The browser, QA, prototype, UI Studio and book pages are reached through `BrowserDriver`, not through this bridge.

| Page | Functions the app calls | Result used |
|---|---|---|
| `index.html`, from `WebViewBridge+Commands` (27) | `mvSetDocument`, `setContent`, `setStructuredContent`, `setCodeContent`, `setDataContent`, `setDocumentBase`, `setTheme`, `scrollToHeading`, `documentGotoLine`, `codeGotoLine`, `revealStructure`, `setCodeNotes`, `setCodeAudit`, `onCodeNavEvent`, `mvResearchMapSet`, `showArchitecture`, `setArchitectureProgress`, `setProjectOperations`, `setProcessState`, `setOrganismState`, `setOrganismContentSearch`, `setDevelopmentState`, `loadInsightSkeleton`, `updateInsightSection`, `setInsightError`, `setInsightStatus`, `releaseInsightBlobs` | no |
| `index.html`, from the editor host | `leaveCodeView`, `leaveArchitectureView`, `leaveDataView`, `mvSetUIScale`, `scrollToText`, `scrollToHeadingText`, `showSelectionResult`, `document.documentElement.classList.toggle` | no |
| `index.html`, probes | load probe in `VW/EditorCoordinator+Page.swift` (drop it), Insight body for PDF (`BR/PDFExporter.swift`, `insightProbe`) | text |
| `terminal.html` | `mvWrite`, `mvSetTheme`, `mvSetFontScale`, `mvRefit`, `mvFocus`, `mvReset`, `mvDropped`, `mvExited`, `mvResolvedLinks`, `mvTail` | only `mvTail`; `mvWrite` uses completion |
| `discussion.html` | `mvSetTheme`, `mvSetTurns`, `mvSetLive` | no |
| `book.html` | `BookPDF.prepare`, `assets`, `setChapter`, `proseWords`, `prosePassages`, `setPassage`, `title`, `layout` | all, some are promises |

Argument rule to freeze: some functions take a parsed value (`JS.JSONText` in Swift), others take JSON as a STRING and parse it themselves. String takers are `mvSetTurns`, `mvSetLive`, `revealStructure` (first argument). A Go caller must keep that difference.

### 4.3 Go interfaces
```go
package pagehost

type PageKind string // "editor", "terminal", "discussion"
type FrameID string  // UUID made by Go, one per page instance

type JSONText json.RawMessage // arrives in the page as a parsed value
type Call struct {
    Fn        string // identifier path, also in the allow-list of the page kind
    Args      []any  // string, bool, finite number, nil, slices, string-keyed maps, JSONText
    IfDefined bool
}
type Page interface {
    ID() FrameID
    State() State                    // Loading, Attached, Ready, Gone
    // Send runs the calls in one task of the page, in order. Before Ready they are queued; a new generation drops the queue.
    Send(calls ...Call) error
    // Eval is one call whose value (or promise) comes back.
    Eval(ctx context.Context, c Call, out any) error
    // Flush returns after every message the page posted before this call has been handled.
    Flush(ctx context.Context) error
    Focus()
    Reload()
    Close()
}
type Boot struct { // values the page reads before its own scripts
    ThemeAttributes map[string]string // data-preset, data-theme, data-accent, data-theme-tokens
    UIScale, FontScale float64
    WindowPrefs map[string]string     // EditorWindowPrefs.keys only
    Operation bool                    // terminal: window.mvOperation
}
type Host interface {
    Open(w contract.WindowID, k PageKind, boot func() Boot, h Handler) (Page, error)
}
type Handler interface {
    PageReady(p Page, gen uint64)                 // send the complete state again
    PageMessage(p Page, m bridge.Message)         // already validated; called in order on the window loop
    PageGone(p Page, reason string)
}

package bridge
type Message struct { Channel, Type, Doc string; Payload any; Raw json.RawMessage }
func On[P Payload](d *Dispatcher, handle func(p P, m Message)) // exactly one handler per type
var ErrPageGone, ErrNotEncodable, ErrNotAllowed error
type ScriptError struct{ Name, Message string }
```
```go
package pdfbook
type Engine interface {
    Prepare(ctx context.Context, ch []Chapter, o Options, allow func(path string) bool) (Prepared, error)
    SetChapter(ctx context.Context, id, html string) error
    ProseWords(ctx context.Context) (int, error)
    ProsePassages(ctx context.Context, id string) ([]Passage, error)
    SetPassage(ctx context.Context, chapter, id, html string) error
    Render(ctx context.Context, o Options, labels map[string]string, progress func(page, count int)) (Result, error)
    Close() error
}
package pdfcite
type Host interface { // Swift PDFCitationHost, implemented by SHELL-08
    ProjectRoot() string
    Destinations() []Destination
    SaveCitation(sel Selection, pdf string, allowsCopying bool, to Destination) (Citation, error)
    OpenNote(path string)
}
```
Topics of the shell contract (slice 04, `State`): `pdf.reader` (key = tab id), `pdf.export`, `book.export`, `presentation.host`, `presentation.reader`. Page traffic does NOT use topics; it uses the envelope below.

### 4.4 Decision on D4, per page
| Page | Iframe with shim? | Evidence and conditions |
|---|---|---|
| `index.html` | Yes, with 3 conditions | It never reads `window.top` or `window.parent`. It already owns a nested sandboxed frame. Conditions: injected scripts must be files, its own policy refuses inline script (measured); the page must be served over HTTP, not set as `srcdoc`; the frame must never be moved in the DOM. |
| `terminal.html` | Yes | All output goes through `mvWrite`; `connect-src 'none'` stops the page itself from fetching, so the shell delivers every payload. The first `ready` needs a frame with a size (`ED/js/markview-terminal.js`, `refit`). |
| `discussion.html` | Yes | Links use `target="_blank"`, so the shim must catch clicks. Its styled figures are `srcdoc` frames with an empty `sandbox`. |
| `book.html` | No | It posts no messages, and it must be the top document of a private browser instance, because printing prints the top document. Host it in `BrowserDriver` with a private profile. |

Main weakness of D4: in the Swift app each web view has a content process of its own. Same-origin frames share one main thread with the React shell, so a long task in one page (Mermaid, ELK, a 12 MB document) stops typing in terminals and the shell. For that reason the shim uses a `MessagePort` only and never touches `parent` after the handshake. The editor can then be moved to another origin, or to a WebView2 of its own, without changing pages or Go code.

### 4.5 The shim, exact design
**Serving.** Go answers `GET /mv/page/<frame>/<path>` from the embedded editor folder, so relative addresses in the pages (`js/...`, `vendor/...`) keep working, including `fetch(path)` in `markview-insight-srcdoc.js`. For the HTML file Go inserts these lines directly after the policy `<meta>` element:
```html
<script src="mv-shim.js"></script>   <!-- constant file -->
<script src="mv-boot.js"></script>   <!-- generated for this frame and generation, Cache-Control: no-store -->
<script src="mv-early.js"></script>  <!-- index.html only: editor.bundle.js up to MARKVIEW_EDITOR_EARLY_END -->
<link rel="stylesheet" href="mv-platform.css">
```
`mv-boot.js` sets, in this order: the root attributes of the theme, `--ui-scale`, `window.mvBridgeContract` (text of the contract), the `EditorWindowPrefs` storage wrapper, `window.__markviewInsightNonce`, and for the terminal `mvFontScale` and `mvOperation`. The order follows `VW/EditorCoordinator+Page.swift` (contract, prefs, early part, nonce). For `index.html` Go also appends `'nonce-<n>'` to `script-src` with the rule of `EditorPage.injectNonce`; the nonce is 16 random bytes in hex, new for each load.

**Handshake.**
1. React renders `<iframe src="/mv/page/<frame>/index.html?g=<gen>">` inside `FrameLayer`. `gen` is given by Go and rises with each load.
2. The shim makes a `MessageChannel`, keeps `port1`, and sends `parent.postMessage({mv:1, kind:"attach", frame, gen}, location.origin, [port2])`.
3. The shell accepts it only when `event.source` is the `contentWindow` of the frame it made with that id, `event.origin` is its own origin, and `gen` is current. A second attach for the same generation is refused.
4. The shell reports `attached`. Messages are accepted from now on (`jsError` and `editorFontSize` arrive before `ready`).
5. The page posts its own `ready` message. Go sets Ready, calls `PageReady`, and the owner sends the complete state (theme, scale, document). Only then is the queue opened.
6. No `ready` within 30 seconds: reload once with a new generation; the second failure shows an error panel with a Reload button. A terminal frame counts the time only while it has a size.

Do not use the frame's `load` event as readiness. Swift sets ready both on `didFinish` and on `ready`; the second one alone is enough and avoids sending the document twice.

**Page to app.** `window.webkit.messageHandlers.<channel>.postMessage(body)` exists only for the channel of that page kind. It copies the body at once with `structuredClone` (a page may change the object after the call) and posts:
```json
{"k":"msg","seq":41,"channel":"bridge","body":{"type":"contentChanged","payload":{"markdown":"..."},"doc":"<tab uuid>"}}
```
The shell collects what arrives in one task and calls the bound method `Pages.Post(frame, gen, firstSeq, bodies)`. It has at most ONE such call in flight per frame, because bound calls may run side by side in Go. Go checks window, frame, generation and the next `seq`, validates each body against the contract, and handles the list in order on the window loop. `isMainFrame` is true for the shim. Nested frames get no handler at all (measured: a sandboxed `srcdoc` frame gets `SecurityError` for `parent.webkit`), so `mainFrameOnly` stays true by construction; Go still keeps the check.

**App to page.** One Wails event per window, `mv.page`, sent with the window's own `EmitEvent`:
```json
{"frame":"...","gen":3,"seq":17,"id":0,"calls":[{"fn":"window.mvSetDocument","args":["<uuid>"]},{"fn":"window.setContent","args":["# Text"]}]}
```
- The shell forwards it to the port. The shim runs all calls of one envelope in one task. This is required: `mvSetDocument` and the load must not be separated (BUG-031, BUG-043).
- `fn` is resolved as a path of identifiers from `window` and called with the right `this`. No script text and no `eval` exist in this design, so the policy needs no exception. `ifDefined` skips a missing function; without it a missing function is an error in the log.
- `seq` must rise by 1. A gap means a lost event: the shell asks Go for a reload of the frame.
- When the encoded envelope is larger than 256 KB, `calls` is replaced by `"ref":"/mv/payload/<token>"`. The SHELL page fetches it (terminal pages may not) and later envelopes of that frame wait for it. A token works once, for one window, for 60 seconds.

**Replies.** With `id` > 0 the shim awaits the value of the last call and posts `{"k":"reply","id":5,"ok":true,"value":...}` or `{"ok":false,"error":{"name":"TypeError","message":"..."}}` through the same port. Because the port keeps its order, every message posted before the reply is handled before the reply. `Flush` is an envelope with no calls and an `id`. Default limit is 10 seconds; `ErrPageGone` when the generation ends first.

**Other duties of the shim** (all in the capture phase, before page code, unless stated):
- Command key: on Windows and Linux a `mousedown`, `mousemove`, `mouseup` or `click` with `ctrlKey` gets an own property `metaKey = true`. In `index.html` the same is done for `keydown` of `[` and `]`. It is not done for other keys, because CodeMirror and xterm would read them wrongly. Seven page lines test `metaKey` alone: `markview-code-nav.js:70,104,141` and `markview-terminal.js:9,36,40,44`; `markview-organism-view-toolbar.js:152` accepts Alt or Meta.
- Terminal paste: xterm would send Ctrl+V to the program as a control character. The shim stops the propagation of `keydown` for Ctrl+V and Ctrl+Shift+V without cancelling it, so the browser pastes and the page's own `paste` handler keeps working (`pasteFiles` for a picture or files). Ctrl+C with a selection copies, without one it goes to the program; Ctrl+Shift+C always copies.
- Links: after the page's handlers (bubble phase), a click on `a[href]` that nobody cancelled is cancelled and sent as `{"k":"nav","href":...}`. `blob:` links with `download` and fragments of the same page are left alone. Go applies the rules of `decidePolicyFor` in `VW/EditorCoordinator+Page.swift`.
- App shortcuts: key events in a frame do not reach the shell (measured: 0 `keydown` events in the parent). After the page's handlers, an event that is not cancelled and is in the shell's shortcut table is sent as `{"k":"key",...}` and cancelled.
- Focus: `Focus()` calls `iframe.contentWindow.focus()` and then the page function (`mvFocus`). A `pointerdown` in a frame is reported so that the shell can close menus and mark the active pane.
- File drag: the shim reports `dragenter` with files so the shell can show its drop target. Pages that take files themselves (the research map, `markview-research-map-dialogs.js:144-191`) keep the event.

**Frame layer rules.** Frames are children of one fixed `FrameLayer` and are placed over a layout slot by position. React must never move them: moving a frame in the DOM reloads it (measured: the page state was lost and a second attach came). Hide with `visibility:hidden`, never `display:none` at creation, so that a terminal has a size. Timers and animation frames go on in both hidden states (measured), so the owner must tell a page when it is not shown if it animates.

## 5. macOS dependencies and the Windows replacement

### 5.1 Page hosting
| macOS | Evidence | Windows replacement |
|---|---|---|
| `WKScriptMessageHandler`, `WKUserScript` at document start | `VW/EditorView.swift:43-47`, `VW/EditorCoordinator+Page.swift` | Shim and boot files of 4.5. The insertion is done by our server, so it does not depend on what Wails injects into frames. |
| `loadHTMLString(page, baseURL: mvproto://site/)` | `VW/EditorCoordinator+Page.swift`, `EditorPage.resourceBaseURL` | Normal HTTP page from the asset server. |
| Scheme `mvproto` (`BR/PrototypeSchemeHandler.swift`) | Two uses: files of the editor page, and files of a prototype. Refuses NUL, `..` and links that leave the root (403), missing 404, folder means `index.html` | Editor: `/mv/page/<frame>/...` from the embedded folder. Prototype: slice 08. |
| Scheme `markview-doc` | `BR/DocumentFileSchemeHandler.swift`, `MarkView/Models/Workspace/DocumentFiles.swift`: 12 picture extensions, only inside the project folder or the folder of an open document, links resolved first; 403 otherwise, 404 when unreadable; `Cache-Control: no-store` | `GET /mv/doc/<frame>/<escaped absolute path>`, same rule, asked for on every request. |
| Scheme `markview-data` | `BR/DataFileSchemeHandler.swift`: only a file open in a data tab of the window; `application/octet-stream`, `Access-Control-Allow-Origin: *`, whole file | `GET /mv/data/<frame>/<tab id>`. Use the tab id and not a path, so the check is a lookup. Drop the CORS header. |
| Range requests | None of the three Swift handlers answers them; each sends the whole body | Keep whole bodies for doc and data. New for this port: `GET /mv/media/...` with `http.ServeContent` for video and for PDF files. |
| Custom schemes at all | | Not usable: the Wails request handler on Windows ignores every request that is not `http` at a host starting with `wails.localhost` (`webview_window_windows.go`, `processRequest`). |
| Navigation rules | `VW/EditorCoordinator+Page.swift` `decidePolicyFor`; `DiscussionThreadView` | Shim link rule plus the shell policy `frame-src 'self'`. A page address without a scheme rule is refused. An `href` that resolves to the app's own origin is a broken relative link, not a web address: ignore it. |
| `NSSavePanel`, `NSPasteboard` for `save` and `copy` | `MarkView/Views/Discussion/DiscussionThreadView.swift` | Go file dialog and clipboard through the shell contract. |
| Process per web view | WebKit | Lost with D4, see 4.4 and risk 1. |

Every route checks that the frame id belongs to the calling window (Wails adds a window id header to each request on Windows) and answers only `GET` and `HEAD`. File content types come from a fixed table in Go. Do not use `mime.TypeByExtension`: on Windows it reads the registry, and a changed registry can serve JavaScript as text.

### 5.2 Content security policy
| Page | Policy today | Change |
|---|---|---|
| `index.html:22` | `default-src 'self'; script-src 'self' 'wasm-unsafe-eval'` plus nonce; `style-src 'self' 'unsafe-inline'`; `connect-src 'self' markview-data:`; `img-src 'self' data: https: markview-doc:`; `object-src 'none'; base-uri 'none'` | None needed: the new routes are `'self'`. |
| `terminal.html:5`, `book.html:3` | `default-src 'none'`, scripts `'self'`, `connect-src 'none'` | None. |
| `discussion.html:10` | the same with `frame-src about: data:` | None. |
| Insight frame (`markview-insight-srcdoc.js:168`) | `default-src 'none'`, nonce script, `connect-src 'none'`, inside `sandbox="allow-scripts"` | None. A `srcdoc` frame inherits the policy of its page in Chromium too; the page's nonce let the frame's script run in the test. |
| Shell page (new) | | `default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob:; media-src 'self'; frame-src 'self'; connect-src 'self'; object-src 'none'; base-uri 'none'` |

### 5.3 WebKit against Chromium
| Topic | Fact and action |
|---|---|
| Fonts of controls | `--font-sans` in `editor.css:4` has `Segoe UI`. Rules with only `-apple-system, sans-serif` (for example `editor.css:1010`, `discussion.html`) fall to Arial when no `system-ui` follows. Overlay: add `system-ui`. |
| Fixed-width fonts | `--font-mono` (`editor.css:5`) ends `Menlo, Monaco, 'Courier New', monospace`, so Windows shows Courier New. `mv-platform.css` redefines it as `'Cascadia Mono', Consolas, monospace`. Rules that name `"SF Mono", Menlo, monospace` fall to the browser default. |
| Canvas text | `markview-organism-scene-canvas.js` and `-canvas-bodies.js` build font strings with `-apple-system`; same overlay. |
| Shortcuts | 11 page files already accept Command or Control. The Meta-only ones are handled by the shim. |
| Shift changes the key name | `markview-edit.js:369` waits for `key === 'p'` with Shift. Chromium reports `P` (measured), so this handler never runs; `markview-init.js:47` uses `code === 'KeyP'` and does the work. Test the toggle once per key press. |
| Browser shortcuts | Wails turns off WebView2 browser accelerators (`PutAreBrowserAcceleratorKeysEnabled(false)`), so Ctrl+R, Ctrl+P and Ctrl+F do not reload, print or search the shell. |
| Labels | 35 places in the page files show Mac key symbols, 9 of them lines of `index.html`. Overlay replaces them with `Ctrl+...` text. |
| `prompt()` | `markview-edit.js:206-250` uses `window.prompt` for links, images, tables and diagrams. `EditorView` sets no `uiDelegate`, so Assumption: these do nothing in the Swift app. In Chromium a frame shows the dialog (measured). Keep for the first release, replace by a shell dialog later. |
| `execCommand` | Bold, strike and `formatBlock` work in a frame and give `<b>`, `<strike>`, `<h2>` (measured). Turndown rules must be tested with these tags. |
| Scroll bars, sliders | `-webkit-scrollbar` and `-webkit-slider-*` rules exist in Chromium. Scroll bars always take space on Windows; check the X-Ray toolbar and the code notes column. |
| xterm | Add the option `windowsPty` with the build number for ConPTY line wrapping, and a Windows font, by overlay. The comment in `terminal.html` about cut glyphs is about WebKit; test at 100, 125 and 150 percent display scale. |
| Mermaid | The code hides the document while it draws because WebKit restyles the page (BUG-105). Keep it; it does no harm. |
| WebGL | The Organism falls back to a 2D canvas when no renderer exists (`markview-organism-scene-context.js:29-31`). Virtual machines and remote desktops need that path. |

**Overlay instead of edits.** The Swift tree stays untouched (D1). `go/web/editor/sync` copies `ED/` and applies a short list of named patches with exact old and new text. A patch whose old text is not found fails the build. Expected patches: picture address function, fonts, labels, terminal options, one new page function that returns the Insight body.

### 5.4 PDF
| macOS | Evidence | Windows replacement |
|---|---|---|
| Hidden `WKWebView`, `createPDF` once per page with a page rectangle | `BR/BookPDFRenderer.swift:115-128` | One `Page.printToPDF` for the whole book through `BrowserDriver.PDF`. |
| PDFKit joins pages, adds links and outline | `BookPDFAssembly` | pdfcpu, low-level objects (below). |
| ImageIO: decode, turn by EXIF, limit to 4,000 pixels, write PNG | `BookPDFImage` | `image/*` and `golang.org/x/image` for PNG, JPEG, GIF, WebP, BMP, TIFF with an EXIF step. HEIC and AVIF have no pure Go decoder: decode with the browser instance or the Windows imaging component, else the document shows "Picture not available". |
| `NLLanguageRecognizer`, `NLTokenizer` | `MB/BookPDFSource.swift:176`, `MB/BookPDFTransform.swift:108` | A pure Go language detector limited to the 8 label languages; `rivo/uniseg` words. Results differ from Apple's for short or Chinese text. |
| PDFKit reader, thumbnails, selection, search | `MB/PDFReader.swift`, `PDFReaderPDFView.swift` | pdf.js viewer components in React, worker file served from `'self'`. |
| AVKit player, first frame | `MarkView/Views/Presentation/PresentationVisualViews.swift` | `<video preload="metadata" controls>` over `/mv/media`. |
| `NSTextView` with links and selection rectangle | `PresentationSlideText.swift` | React spans and `Selection.getRangeAt(0).getBoundingClientRect()`. |

**Printing, measured.** A page of the book is 595 by 842 CSS pixels, and WebKit writes one pixel as one point. Chromium writes a pixel as 0.75 point.
| Setting (30 and 400 pages, three paper sizes) | Pages | Page box |
|---|---|---|
| `scale: 4/3`, `paperWidth: 595/72`, `paperHeight: 842/72`, margins 0, `printBackground` | exactly 30 and 400 | 594.96 x 841.92 (A4), 612 x 792 (Letter) |
| `preferCSSPageSize` with `@page` in pixels | one page too many | 445.92 x 631.92, too small |

Use the first setting. 400 simple pages took 0.4 seconds. Set the exact MediaBox afterwards. If the number of pages differs from `layout.count`, stop with an error and save nothing.

**Steps of the engine:** open a private instance; `Emulation.setEmulatedMedia("print")` and a device scale of 2 BEFORE layout, so that measuring and printing use the same text widths; load `book.html`; `prepare`; read pictures in Go; `assets`; optional rewriting; `title`; `layout`; print; check the page count; assemble; write with `AtomicFile`.

**Assembly.** The layout already gives everything: `destinations` (id, page from 0, x, y from the top), `links` (page, rectangle, target or url), `outline` (id, title, level), `title`, `author`, `warnings` (`ED/js/markview-book.js`, `layoutResult`). Page numbers, running heads and the contents page are part of the page itself, so no print header or footer is used.
- Remove the annotations Chromium made, then write our own, as Swift does. Chromium does keep in-document and web links (measured), but it cannot know targets that exist only in `data-alias-ids`.
- Do not use the high-level pdfcpu calls. Measured: `AddBookmarks` can point only to a page, not to a height, and names each target by its title, so equal headings can collide; `NewLinkAnnotation` changed zoom 0 to 1, so a click would change the reader's zoom, and it takes whole numbers only.
- Measured to work with `CGO_ENABLED=0`: read the context, add annotation and outline dictionaries with `IndRefForNewObject`, destinations `[page /XYZ x y null]`, write. Titles are UTF-16 with a byte order mark.
- Info: Title, Author, Creator `MarkView`, Subject `Document` or `Book · <language>`.

**Quality limits to accept:** line breaks and page counts differ from the Mac because the fonts differ (`Iowan Old Style` on a Mac, `Palatino Linotype` on Windows). Compare text and structure, never page images. Chromium embeds font subsets; text in Chinese may use other code points when copied, as the Swift test already notes.

### 5.5 PDF reader and citations
- Text of a page: Go stores only what the page sends. Freeze one function `pageText(page)` in the UI: pdf.js text items in order, a line feed where `hasEOL` is set. Selection offsets and search use this text only.
- Rights: `getPermissions()` returning null means free; without the copy flag, copy, the menu item and citation are disabled. Assumption: pdf.js cannot tell an owner password from a user password, while PDFKit gives full rights to the owner. Test it.
- Forms are shown read-only, scripts are off (`enableScripting: false`), and only `http`, `https` with a host and `mailto` links are opened (`PDFReaderLinks.allows`). Named actions allowed: first, last, next, previous page, back, forward, zoom in, zoom out, find.
- Scale limits 0.1 to 10, zoom step 1.25, fit margins 24 and 16 points, search delay 200 ms, search ignores case and wraps round.

## 6. Behaviour that is easy to break
**Documents and messages**
1. `doc` names the tab whose document the page showed. Save and `contentChanged` go to THAT tab, not to the selected one (BUG-031). `mvSetDocument` first hands unsaved WYSIWYG text over under the old id (`markview-edit.js`, BUG-043). Before a window closes or a frame is reloaded, call `mvSetDocument("")` and then `Flush`.
2. The text of a document is never changed to show pictures. The page keeps the written path in `data-mv-src`, `data-mv-srcset`, `data-mv-href` and restores it before Turndown runs. Any new address form must go through the same function (`markview-document-files.js`).
3. The key of a loaded document is text, file and tab id together; the notes view adds `notes\u{1}` in front (`VW/EditorCoordinator+Content.swift`). A research map that changed on disk gets a new snapshot instead of a reload.
4. A page text comes with line feeds only. A `<textarea>` turns `\r\n` into `\n`, so a Windows file with CRLF would be marked as modified or rewritten. Go must remember the line ending of the file, compare normalised text, and write the original ending back. This has no counterpart in the Swift app.
5. JSON rules: booleans are `true`/`false`, never 1/0; NaN and infinity are not encodable; `int` allows a whole value up to 2^53 and also `3.0`; a boolean is not a number; `null` counts as absent; an object payload may be missing, an array payload may not (`BR/TypedWebBridge.swift`). In Go decode with `UseNumber` and test the JSON type, not the Go type.
6. A type name in a log line has control characters replaced and is cut at 64 characters. Values are never logged.
7. UUID text from Swift is upper case. Compare tab ids without case, and send the form Swift sends.
8. A second handler for one type, or a type without a handler, is a programming error; keep the test that compares both sets.

**File addresses on Windows**
9. `setDocumentBase` needs a URL that ends with `/`: `file:///C:/Users/a%20b/docs/`. Path to URL and back must handle drive letters, spaces, `#`, `%`, non-ASCII names and UNC paths. Write one function pair in Go and use it everywhere.
10. `pictureURL` refuses a `file:` URL with a host (`markview-document-files.js:29`). A project on a network share or in WSL (`\\server\share`, `\\wsl.localhost\...`) has a host, so its pictures would be missing. The overlay must send host and path.
11. "Inside the folder" compares resolved paths. On Windows ignore letter case, resolve junctions, and refuse device names, alternate data streams (`a.png:x`) and trailing dots or spaces.

**Terminal page:** output is sent in pieces of at most 32,768 bytes every 16 ms as base64 of raw bytes, which may cut a UTF-8 character; `mvWrite` completion is counted before `mvExited`; an operation terminal keeps at most 16,000,000 bytes and drops to 8,000,000 (`TerminalSession+Output.swift:15-47`).

**Insight page:** sections may arrive before the frame is ready and are kept by the page; the parent accepts only origin `null` and only its own frame (`markview-insight-handlers.js:299-311`); section text is forwarded from a cursor counted in Swift characters. In Go count the cursor in bytes at rune borders.

**PDF book limits** (`BR/BookPDFRenderer.swift`, `MB/BookPDFSource.swift`): 1,000 chapters; 12 MiB of text in one file and in the whole book; pictures 24 MiB each and 96 MiB as data URLs in total; download 30 s without cookies; 1 to 2,000 pages; 30 s to load the renderer. Over a limit the export stops, nothing is cut.
- Skipped folders: `.git`, `.dde`, `node_modules`, `.build`, `.DS_Store`, hidden files. On Windows also treat the hidden attribute as hidden. A link inside a chosen folder is skipped and named; a link that was chosen itself is followed.
- Folder order is `localizedStandardCompare` (`2` before `10`). Use `collate` of `golang.org/x/text` with numeric order and a test table from the Mac.
- Text decoding: UTF-16 only with a byte order mark, no NUL byte, else UTF-8, else unsupported.
- A document prints a note in place of a missing picture or a broken diagram; a book stops with an error.
- `BookPDFTransform` patterns use a back-reference and a negative look-ahead (`MB/BookPDFTransform.swift:54,69`). Go `regexp` has neither: write a small scanner. Chunk size 7,000 is counted in Swift characters; pieces are at most 200 long and a token is never cut. A book can be prepared with other chunk borders in Go; only `restore(prepare(x)) == x` must hold exactly.
- An answer is valid only when its tokens are the same list in the same order and it has no `<`, `>` or code fence. Attempts: 2 for translation, 3 for shortening; time limit 240 s; length window 10 points on each side, minimum 3 percent.
- Pages wait with a `MessageChannel`, not a timer, because hidden pages slow timers down. Keep it.

**Citations** (`MB/PDFCitation*.swift`)
- Same SHA-256 of the file: use the saved ranges. They are UTF-16 offsets in the text of ONE PDF library (`page:location+length`, comma separated).
- Another hash: search the whole document by the quote only. Zero or several hits mean "needs review". Page and context may not be used to choose (DEC-005).
- Text compare: every run of white space is one space, spaces at the end are dropped, letter case and all else count. `CharacterSet.whitespacesAndNewlines` is not the same set as Go `unicode.IsSpace`; test U+200B and U+0085.
- Context is 80 UTF-16 units before and after, widened to whole user-visible characters; when the page has none, the neighbour page is used.
- Link form: `./` or `../` first, percent-encoded, then `#page=2&mv-citation=CIT-001`. The path in the note always uses `/`. Ids are `CIT-%03d`, highest number plus one.
- Opening a citation WRITES its status into the note on disk (`PDFCitationCoordinator.persistReviewStatus`). See risk 3.
- The hash is checked again on disk before the citation is shown.

**Presentations** (`MarkView/Models/Presentation/`)
- One writer runs saves in order. A generation that was cancelled, or whose folder closed, saves nothing. Each regeneration has a run id, so an older run cannot end a newer one.
- Files: at most 300,000 bytes each, 50,000 paths in the walk, `git ls-files -co --exclude-standard -z` with 60 s and 64 MiB. Assistant 900 s, one repair. Picture service 180 s, at most 12 MiB, must start with the PNG signature; its error text is never shown.
- Fingerprint is SHA-256 of the text in UTF-8. With Git `autocrlf` the same commit has other bytes on Windows, so decks made on a Mac would look stale. Do not change the stored format; see risk 8.
- Topic search ignores letter case and accents and wants whole words. Port with a fold table and keep offsets of the original text.
- The date in the default name is `d MMM` in fixed English.

## 7. Persistent formats and protocols touched
| Item | Path or key | Format |
|---|---|---|
| Presentation | `.dde/presentations/<id>/presentation.json` | `SchemaVersionedStore` envelope, schema 1, ISO 8601 whole seconds, sorted keys, pretty printed. `id` equals the folder name |
| Reader position | `.dde/presentations/<id>/reader.json` | the same envelope, `path: [{deckID, slide}]` |
| Illustrations | `.dde/presentations/<id>/media/<deckID>-<8 characters>.png` | PNG; names from letters, digits, `.`, `_`, `-`, at most 120, no leading dot |
| Ignore file | `.dde/presentations/.gitignore` | written once, comment plus `*` |
| Citations | front matter key `citations` of a note, section `## Citations` | `id, document, page, quote, prefix, suffix, document_hash, page_ranges, status, review_reason`; all values are strings; `status` is `active` or `needs-review`. A note whose front matter cannot be rewritten without loss is refused |
| Settings | `pdfExport.theme`, `pdfExport.paper`, `presentations.illustrations`, `editorTextSizeMirror` (window), `editor.<key>` (window) | unchanged names |
| Window values of the page | `markview-font-size`, `markview-xray-details-hidden`, `markview-xray-details-width`, `markview-code-notes-width` | at most 32 characters |
| Page `localStorage` | research map view per document, inspector states, output languages, Organism entries | belongs to the origin and the WebView2 data folder. It is not shared with the Swift app and is lost if the origin changes, so fix the origin before the first release |
| Bridge contract | `ED/js/bridge-contract.json`, `contract: 1` | unchanged |

## 8. Test plan
**One to one in Go:** contract parsing and validation with every sample and every broken sample; `JSCallTests` (11, slice 01) reused as argument encoding tests; citation markdown, paths, matcher on plain page texts; book source collection, transform, labels; presentation model (11) and sources (9) in slice 01, host (12) with a scripted assistant.

**Needs a fake:** `Page` (records calls, answers `Eval`), `BrowserDriver` for engine errors and cancellation, assistant runner, picture service (`httptest`), file dialogs.

**Page tests in Playwright** against the real asset routes and the real shim, with a scripted Go side. They run in Chromium on every pull request and once a day in WebView2 on Windows. Port the check lists of the hosted tests (hostile values, security, policy, Mermaid, 250 diagrams, themes, research map, Insight page). Many Swift tests are one function with a long list of checks: count the checks.

**New tests for the shim:** order of 10,000 messages; `Flush` after 1,000 messages; two calls in one envelope with no message between them; attach from a wrong frame, origin and generation; message from a nested frame; page reload during a call; payload of 50 MB; Ctrl+click in code and terminal; Ctrl+V with text, with a picture and with copied files; Ctrl+C with and without selection; link clicks of every kind; Shift+Ctrl+P toggles once.

**Golden files made once by the Swift app on a Mac:** `page.string` of 20 PDFs with selections and saved citations; a project with presentations; notes with citations; a book from `Tests/Fixtures/pdf-export` with its outline, links and page texts; the file order of a folder with mixed names.

**PDF checks:** page count equals the layout; every marker word of the source occurs exactly as often as in the source; each outline item and link points to the page that holds its heading; page boxes exact; Cyrillic text can be searched; an oversized formula fails with "overflowing content"; cancel during a long layout ends within 10 seconds.

**Windows only:** 125 and 150 percent scale, UNC and WSL projects, names with `#`, `%` and Cyrillic letters, a changed registry type for `.js`, CRLF documents through open, edit and save, a machine without WebGL.

## 9. Risks and open questions (ranked)
| # | Risk | Experiment that settles it |
|---|---|---|
| 1 | One main thread for all frames: a heavy document or X-Ray layout freezes terminals and the shell. | Day 1 on Windows: open the largest fixture (250 diagrams, 18,000 elements, named in `markview-render.js`) in a frame while a terminal prints; record long tasks in the shell. If typing stops for more than 200 ms, host the editor frame on a second site or in its own WebView2; the port design allows it. |
| 2 | Text widths may differ between layout on screen and printing, so a line wraps again and is cut by `overflow:hidden`, with no error. | Print the `pdf-export` fixture at 100, 125 and 150 percent; compare the word list of each PDF page with the DOM page. Repeat with print media and device scale 2. |
| 3 | Page text of pdf.js differs from PDFKit. A Mac citation of a repeated phrase then fails the range check, becomes "several matches", and opening it on Windows writes `needs-review` into the note. | Rule for Go: when the hash is equal but the ranges do not fit, choose the hit by page, then by prefix and suffix; this is allowed because the PDF did not change. If it is still unclear, show the notice but do not write the note. Measure with the golden citations in both directions. |
| 4 | Speed and order of Wails events and calls for terminal output and streaming text. Small pieces every 16 ms per terminal use the window's main thread. | Print 100 MB in 4 terminals; measure delay of a key press. Alternatives: larger pieces when behind, or the stream support that Wails v3.2.0 ships (`pkg/application/stream.go`). |
| 5 | Regressions in 57,252 lines of page code that nobody will read line by line. | The Playwright suite of BRG-03 must exist before other slices build on the page. |
| 6 | pdf.js viewer cost for large files and exact match of thumbnails and search marks. | 1,000 page PDF: first page under 2 seconds, memory after scrolling through. |
| 7 | HEIC and AVIF pictures, `.mov` and HEVC video. Chromium may not play files that AVKit plays. | Try 10 sample files on a clean Windows 11; show the existing "cannot be shown" note otherwise. |
| 8 | Stale marks of presentations across systems because of line endings. | Clone a project with `autocrlf=true`. Proposal: accept a source as unchanged when either the raw text or the text with LF has the saved fingerprint. |
| 9 | Presentation markup is untrusted. In the Swift app every navigation is refused; a frame with an empty `sandbox` stops scripts but a link can still load inside the frame. | Shell policy `frame-src 'self'` must block it; test with a link, a form and a refresh tag. Keep `PresentationMarkup.cleaned` and its own policy text. |

Findings about the Swift tree that affect the port:
- PDF export of an Insight page looks broken today. `insightProbe` tests `window.state`, but `state` is a top-level `const` and never a property of `window`; it also reads `contentDocument` of a frame with an opaque origin, which is null. Found by reading, not by running. The port needs a message to the Insight frame that returns its body.
- `tools/tests/bridge-contract-tests.sh` and `tools/tests/document-files-tests.sh` are named in the contract file, the guide and comments, but do not exist. The checks live in `MarkViewHostedTests` and `tools/tests/document-files.test.js`.
- All hashes in `ED/vendor/MANIFEST.txt` match the files, but some version labels differ from `tools/web-vendor/package.json` (cytoscape 3.30.2 against 3.34.3, xterm 5.5.0 against 6.0.0). Take versions from the lock file.

## 10. Objections to D1-D13
- **D4: accepted for three of four pages.** `book.html` cannot be a frame, because printing works on the top document. For the other three, sharing one main thread is a real loss against the Swift app, so the shim must use only a message port, and risk 1 must be tested before React work starts.
- **D4 "unchanged as far as possible":** a small overlay is needed (picture address, fonts, labels, terminal options, Insight body). It is applied to a copy at build time.
- **D10: accepted with two changes.** The high-level pdfcpu calls are not good enough for links and bookmarks; use its object layer. Wails v3.2.0 has no public call for print to PDF or for DevTools commands, so the PDF engine depends on the `BrowserDriver` of D11 and cannot start before it. The build also needs Go 1.26, which D1 already asks for.
- **D11: request.** `BrowserDriver` must also offer: print with `scale` and paper size, media emulation, device scale before load, a page address that serves the editor folder to a private instance (a loopback server with a random token, or request fulfilment), and calls that run for minutes and can be cancelled.
- **D12: limit.** `page_ranges` are offsets in the text of one PDF library. The format stays the same, but the values of one app are only a hint for the other. The Mac app checks ranges against the quote and then searches, so it never shows a wrong passage, but it can mark a repeated quote as "needs review".
- **D2: note.** On Windows Wails serves only `http://wails.localhost`. All three custom schemes become HTTP routes.
