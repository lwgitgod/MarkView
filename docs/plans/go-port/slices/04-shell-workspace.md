# 04 App shell and workspace

Paths are relative to the repository root. Short forms: `MW/` = `MarkView/Models/Workspace/`, `VW/` = `MarkView/Views/Workspace/`, `MA/` = `MarkView/Models/Appearance/`, `VA/` = `MarkView/Views/Appearance/`, `HT/` = `MarkViewHostedTests/`, `CORE/` = `Packages/MarkViewCore/Sources/MarkViewCore/`. Paths under `go/` do not exist yet. Behaviour statements come from reading the code; the Swift app was not run.

## 1. What it does (max 15 lines, behaviour visible to the person)
- Opens one or more workspace windows. Each has a top bar, a left panel (Files or Issues), a centre with tabs, a right panel (Contents or Tasks) and a floating Agents panel.
- Restores every window after a relaunch: folder, tabs, unsaved drafts, scroll positions, panels, theme, size, minimized state.
- Opens files and folders from the menu, drag and drop, the operating system and agents. Plain files get a window without side panels.
- Shows the project in three file views (Icons, List, Tree) with filters, sort, search, Git marks and linked folders.
- Creates, renames, moves, copies, trashes, zips and unpacks files, one or many at a time. Open tabs follow moved files.
- Opens ten tools, one tab per tool per window, from one registry that feeds the toolbar, the View menu, the welcome tiles and session restore.
- Offers four built-in layout presets and the person's own, 17 theme files and the person's own, an accent per theme, a colour per project and an interface text scale.
- Shows a welcome screen with action tiles over one of 18 animated scenes.
- Shows notices from assistants, system notifications, settings, project search, an image viewer and an archive viewer.

## 2. Size (files, lines, per sub-folder; measured by command)
| Folder | Files | Lines |
|---|---|---|
| `MarkView/App` | 3 Swift | 641 |
| `MarkView/Models/Workspace` | 63 Swift | 9,737 |
| `MarkView/Views/Workspace` (with `Questions/`) | 49 Swift | 9,777 |
| `MarkView/Models/Appearance` | 13 Swift | 2,094 |
| `MarkView/Views/Appearance` | 16 Swift | 3,472 |
| **Slice total, Swift** | **144** | **25,721** |
| `MarkView/Resources/Themes` | 17 JSON | 1,377 |
| `MarkView/Resources/Layouts` | 4 JSON | 40 |
| `MarkView/Info.plist` and the two entitlements files | 3 | 261 |
| Claimed in addition: `MarkView/Views/Shared` | 6 Swift | 206 |

`MarkView/Views/Remote` (230 lines) is NOT included: slice 05 owns it. `MarkView/Views/Shared` was in no file list given to this slice; it is claimed here because it is the seed of the component library. `CORE/FinderOpenRequests.swift`, `FileTransfer.swift`, `TabClosing.swift`, `ListSelection.swift`, `PollingScheduler.swift` and `SettingsKeys.swift` belong to the core slice; this slice depends on them. `CLAUDE.md` places `FinderOpenRequests` in `MW/`, but the file is in `CORE/`.

## 3. Port units
Sum of Swift lines: 25,721 in the slice plus 206 for `MarkView/Views/Shared`.

| Unit ID | Swift source | Swift lines | Go package or UI folder | Depends on | Class | Difficulty | Tests to port (test functions) |
|---|---|---|---|---|---|---|---|
| SHELL-01 Contract and window state | `MW/` WindowCommands, WindowRequests, WindowSurface, WindowTitle, WindowUIState, WindowChrome, PanelLayout, LayoutPreset, LayoutCatalog, WorkspaceLayoutPresets, ToolRegistry, WelcomeActions; `Resources/Layouts/*` | 1,200 | `go/internal/shell/{contract,state,tools,layout}`, `go/ui/src/contract/` | core settings | MECHANICAL | M | `HT/ToolRegistryHostTests.swift` (1), `HT/WindowChromeHostTests.swift` (1), `HT/WorkspaceStateHostTests.swift` (1), `HT/WorkspaceAppearanceHostTests.swift` (3, shared with 02), `HT/WelcomeCatalogueChecks.swift` (0, helper) |
| SHELL-02 Themes and colours | `MA/` AppFontScale, AppTheme, ThemeCatalog, ThemeDefinition, +Parsing, +Web, WebThemeArguments, WindowTheme, ProjectColor; `VA/` AppFontScaleView, AppPalette, ProjectColorViews, ThemePickerView; `Resources/Themes/*` | 1,775 | `go/internal/shell/theme`, `go/ui/src/features/theme/` | 01, 03 | MECHANICAL | M | `HT/ThemeModelHostTests.swift` (1), `HT/ThemeUserFilesHostTests.swift` (0, helper), `HT/WindowThemeHostTests.swift` (1), `HT/WorkspaceProjectHostTests.swift` (5) |
| SHELL-03 React foundation and component library | `MarkView/Views/Shared/*` | 206 | `go/ui/` scaffold, `go/ui/src/kit/`, `go/ui/src/lib/` | 01 (types) | REDESIGN | M | none in Swift; new component tests |
| SHELL-04 Tabs and documents | `MW/` TabsController (6 files), DocumentState, DocumentScrollSideTable, EditorDocumentRouting, DocumentFiles, EditorPage, EditorWindowPrefs, WorkspaceManager+Documents | 1,350 | `go/internal/shell/tabs`, `go/internal/shell/docfiles` | 01, core files | ADAPT | M | `HT/TabsControllerHostTests.swift` (1, runs the three `TabsController*Checks.swift` files), `HT/EditorDocumentRoutingHostTests.swift` (1), `HT/DocumentFilesHostTests.swift` (3), `HT/EditorCSPHostTests.swift` (1) |
| SHELL-05 Project, file tree, file operations | `MW/` ProjectContext (4 files), WorkspaceFileTreeStore, FileNode, ExcludedFolders, FileBrowserModel, FileOperationsController, ArchiveModel | 1,882 | `go/internal/shell/{project,filebrowser,fileops}` | 01, 04, core files and proc, semantic database slice | ADAPT | L | `HT/FileBrowserRulesHostTests.swift` (1), `HT/FileOperationsHostTests.swift` (1), `HT/ProjectContextHostTests.swift` (2), `HT/ProjectIndexHostTests.swift` (4) |
| SHELL-06 Application, windows, composition, session | `MarkView/App/*`; `MW/` WindowComposition, ToolTabsRouter, ToolOpener, CockpitHost, UIStudioHost, PrototypeStudioHost, WorkspaceManager, WorkspaceManager+Hosts, WindowSession, WindowSessionController, WindowSessionSnapshotter | 2,666 | `go/cmd/markview`, `go/internal/app`, `go/internal/workspace`, `go/internal/shell/session` | 01, 02, 04, 05; interfaces of every feature slice | ADAPT | L | `HT/WindowSessionHostTests.swift` (3), `HT/WindowSessionSnapshotHostTests.swift` (2), `HT/WindowCompositionHostTests.swift` (9), `HT/ToolTabsRouterHostTests.swift` (5) |
| SHELL-07 Feature flow, new project, AI tool runs | `MW/` FeatureFlowCoordinator (4 files), NewProject, NewProjectFlow, ProjectBootstrap, ProjectDraftStore, WorkspaceManager+AIToolRuns | 1,605 | `go/internal/workspace/flow`, `go/internal/workspace/newproject`, `go/internal/workspace/aitools` | 01, 04, 05; lifecycle, Git and AI slices | MECHANICAL | M | `HT/FeatureFlow{Coordinator (6), Intake (2), BugBasket, GitHubCheckout, Handoff, IssueStart, Recipient}HostTests.swift`, `HT/FeaturePreviewHostTests.swift` (2), `HT/FeaturePreviewGateHostTests.swift` (1), 16 in all, `HT/EditorProjectHostTests.swift` (4), `HT/WorkspaceTaskHostTests.swift` (2), `HT/NewProjectCancelChecks.swift` (0, helper) |
| SHELL-08 Terminal, browser and document hosts | `MW/` AITerminalsController (2 files), BrowserHost (2 files), AssistantNotifier, DocumentTranslator, MarkdownDocumentChunker, WebClip, PDFCitationCoordinator | 1,675 | `go/internal/workspace/{terminals,browserhost,notify,translate,clip,citations}` | 04, 05; terminal, browser, AI, book slices | ADAPT | L | `HT/AITerminalsControllerHostTests.swift` (4), `HT/AITerminalsControllerSessionHostTests.swift` (4), `HT/BrowserHostHostTests.swift` (5), `HT/BrowserHostPreviewServerHostTests.swift` (4), `HT/DocumentTranslatorHostTests.swift` (1), `HT/PDFCitationIntegrationHostTests.swift` (2), `HT/PDFCitationRoundTripHostTests.swift` (1) |
| SHELL-09 Window frame UI | `VW/` ContentView, WorkspaceWindow (3 files), WorkspacePaneWidths, WindowAccessor, TabBarView, ToolTabViews, LeftPanelView, LayoutMenuItems, ProjectToolsMenu, FloatingAgentsView, SelectionActionBar | 2,427 | `go/ui/src/features/frame/`, `go/ui/app/window/` | 01, 02, 03 | REDESIGN | L | `HT/ToolbarMenuHostTests.swift` (1) as the menu inventory |
| SHELL-10 Files panel UI | `VW/` FileTreeView (8 files), FileBrowserViews | 1,703 | `go/ui/src/features/files/` | 03, 05 | REDESIGN | L | none; new component tests |
| SHELL-11 Right panel, search, image, archive | `VW/` TOCView, ContentsPanelView, SearchPanelView, SharedSearchView, ImageViewerView, ArchiveTabView | 2,027 | `go/ui/src/features/{contents,search,image,archive}/` | 03, 05; core outline and image siblings | REDESIGN | M | none found for these views |
| SHELL-12 Editor host | `VW/` EditorView, EditorCoordinator (7 files) | 1,369 | `go/internal/shell/editorhost`, `go/ui/src/features/editor/` | 04; bridge slice | REDESIGN | L | `HT/EditorHostTests.swift` (6), `HT/EditorMessageIdentityHostTests.swift` (1), `HT/EditorSecurityHostTests.swift` (1), `HT/EditorChangeReviewHostTests.swift` (1), `HT/WorkspaceEditorHostTests.swift` (1) |
| SHELL-13 Settings, welcome, dialogs, notices | `VW/` DDESettingsView (4 files), WelcomeView, ProjectWelcomeScreen, NewProjectSheet, NewProjectClarifyStep, GitHubPublishViews, `Questions/*` | 2,251 | `go/ui/src/features/{settings,welcome,newproject,publish,notices}/`, `go/ui/app/settings/` | 03, 07; AI, Git, remote slices | REDESIGN | M | `HT/WelcomeInteractionChecks.swift` (0, helper) as the behaviour list |
| SHELL-14 Backdrop engine and ten scenes | `MA/` BackdropRegistry, BugScene, ProjectBackdrop, WelcomeBackdrop; `VA/` BackdropLayerBuilders, DevBackdropLayers, ProjectBackdropLayers, WelcomeBackdropView | 1,916 | `go/internal/shell/backdrop`, `go/ui/src/features/backdrop/` | 01, 02, 03 | REDESIGN | M | `HT/BackdropRegistryHostTests.swift` (1), `HT/BackdropAndIssueListHostTests.swift` (2), `HT/WelcomeScreenHostTests.swift` (4, runs the `HT/Welcome*Checks.swift` helpers) |
| SHELL-15 Eight remaining scenes | `VA/` AtmosphereBackdropLayers, CellBackdropLayers, ConvectionBackdropLayers, ConvectionFieldData, CrystalBackdropLayers, ScienceBackdropLayers, TypewriterBackdropLayers, WaveBackdropLayers | 1,875 | `go/ui/src/features/backdrop/scenes/` | 14 | DEFER | M | `HT/WelcomeScienceChecks.swift` (0, helper) |
| SHELL-16 Windows integration | `MarkView/Info.plist`, `MarkView/MarkView.entitlements`, `MarkView/MarkViewDebug.entitlements` | 0 Swift (261 XML) | `go/internal/platform/{openwith,trash,notify,clipboard,reveal,appearance}`, `go/build/windows/` | 01 | REDESIGN | M | none; new Windows tests |

Order: 01 and 03 first (they freeze the contract), together with 16. Then 02, 04, 05 in parallel. Then 07, 08, 09, 10, 11, 12, 14 in parallel. 06 starts with fakes at the same time as 04 and finishes last. 13 follows 07. 15 comes after the first release.

## 4. Public contracts to freeze (Go interface/type sketches for what other slices call; protocols in Swift -> Go interfaces; names of events)

### 4.1 Ownership and threads
- One `workspace.Window` value per workspace window replaces `WorkspaceManager` plus `WindowComposition`. All its parts run on one serial executor per window, the **window loop**. This keeps the `@MainActor` guarantee the Swift code relies on, so parts need no locks between each other.
- Work that waits (disk, network, child process, a question to the person) never runs on the loop. It runs in `Tasks.Go(key, work, then)`: `work` gets a context, `then` runs on the loop and is skipped when the key was replaced or cancelled. This is the port of `TaskBag`.
- State shared by every window (themes, layouts, project colours, transparency, drafts, assistant questions, saved sessions, recent folders) lives in app services that own a mutex and publish to all windows.

```go
package contract // go/internal/shell/contract, imports nothing of the app

type WindowID string // UUID, the same value the session file stores

type Loop interface {
    Post(fn func())                                   // ordered, never blocks
    Call(ctx context.Context, fn func() error) error  // used by command handlers; must not be called from the loop
}
type Tasks interface {
    Go(key string, work func(context.Context) (any, error), then func(any, error))
    Cancel(key string)
    CancelAll()
}
type Snapshot struct {
    Topic string `json:"topic"`
    Key   string `json:"key,omitempty"` // tab id, tool id or path when one topic has several values
    Rev   uint64 `json:"rev"`           // rises by at least 1 per publish of (topic, key) in this process
    Data  any    `json:"data"`
}
type Publisher interface {
    State(topic, key string, data any)  // coalesced: only the newest value of a 16 ms frame is sent
    Signal(name string, data any)       // one-shot, ordered, never coalesced, never replayed
}
type Prompts interface { // port of UserPrompts; blocks the calling goroutine, so never call it on the loop
    Ask(ctx context.Context, p Prompt) (button int, answered bool)
    ChooseFiles(ctx context.Context, o FileDialog) ([]string, bool)
}
type Prompt struct{ Title, Detail string; Buttons []string; Destructive int; Input *PromptInput }
```
**Rule for prompts.** The Swift alert stops the whole app while it is shown (`MarkView/Views/Shared/AlertPrompts.swift`), so callers read state after the answer as if nothing happened. In Go other events run meanwhile. After every `Ask` the caller goes back to the loop and finds its tab, file or run again by id, never by index.

### 4.2 UI state contract (used by every React view)
| Part | Rule |
|---|---|
| Transport | Go to UI: one Wails event name per window, `mv`, sent with the window's `EmitEvent`. Payload is `{kind:"state", snapshot}` or `{kind:"signal", name, data}`. UI to Go: bound service methods. |
| Subscribe | `Shell.Subscribe(window, topic, key)` returns the current `Snapshot`. The UI registers the listener first, then subscribes, and drops any snapshot whose `rev` is not higher than the one it holds. No event is lost and none is applied twice. |
| Snapshots | Always the complete value of the topic, never a patch. A topic whose JSON can pass 256 KB must be split by key or paged (`limit`, `cursor`). Logs, terminal output and answers that grow use a signal stream with `seq` plus a `ReadFrom(seq)` command. |
| Commands | Named `<slice>.<verb>`. A command returns `{ok:true, value}` or `{ok:false, code, message}`; `message` is the sentence the person reads. A command never returns new state; state always arrives as a snapshot. |
| Window identity | The page URL carries `?w=<window id>`. Go checks it against the calling window. Assumption: Wails gives the calling window to a bound method; spike SP-2 confirms it. |
| Drafts of text fields | Kept in React. Go gets the value on submit or after 300 ms. A snapshot never overwrites a field that has focus. |
| Per-window interface state | `useWindowState(key)` reads topic `shell.ui` and writes `shell.setUI`. It replaces `@WindowStorage` and accepts only keys of the settings table with window scope. |
| Settings | `useSetting(key)` reads topic `settings` (app scope). Replaces `@AppStorage`. |

Topics this slice publishes:

| Topic | Data (main fields) | Replaces |
|---|---|---|
| `shell.window` | id, title, folderName, folder, openedAsFolder, projectKey, projectColor, isActive, version | `WindowTitle`, `updateWindowIdentity` |
| `shell.chrome` | files, center, right, agents, contentsColumn, globalSearch, notifications | `WindowChrome` |
| `shell.layout` | area, workSection, navigator, left, issuesFeature, gitSection, stage, backdrop | `PanelLayout` |
| `shell.ui` | map of key to value | `WindowUIState` |
| `shell.tabs` | ordered list {id, kind, title, icon, path, modified, notesView, toolId, scope, sessionId, fileType}, activeId (empty means Welcome), saveError | `TabsController` |
| `shell.headings` key=tab id | headings, activeHeading | `DocumentScrollSideTable` |
| `shell.theme` | id, mode, accent, defaultAccent, css (map of variable to value), payload (the web page JSON) | `WindowTheme` |
| `shell.requests` | open sheet and its arguments | `WindowRequests` |
| `shell.tools`, `shell.layouts`, `shell.themes`, `shell.welcome` | registry data and ignored files with reasons | `ToolRegistry`, `LayoutCatalog`, `ThemeCatalog`, `WelcomeCatalogue` |
| `files.listing` | mode, location, crumbs, rows or entries, selection-safe keys, note, busy, git decorations | `FileTreeView` caches |
| `project` | root, linkedFolders, excluded, recentProjects, recentFiles, progress, indexProgress, refreshVersion, hasMarkdown | `ProjectContext` |
| `notices` | questions, results, status lines | `AssistantQuestions` (AI slice publishes, SHELL-13 renders) |

Signals: `shell.scrollToHeading`, `shell.scrollToText`, `shell.revealCodeLine`, `shell.revealStructure`, `shell.exportPDF`, `shell.revealInFileTree`, `shell.beep`, `shell.prompt` (answer with `shell.answerPrompt`), `shell.openQuestions`. They replace the window-scoped `NotificationCenter` posts (`MarkView/App/MarkViewApp.swift`, `Notification.isFor`); being sent to one window makes the scope check unnecessary.

The document text is not in `shell.tabs`. The editor host reads it once per (tab id, content revision) with `docs.read` and pages report edits with `contentChanged` as today.

### 4.3 Host protocols to Go interfaces
Each interface stays in the package of the feature that needs it. `workspace.Window` implements all of them. No feature package imports `internal/workspace`; a lint test on `go list -deps` checks it. This is the same layering rule as `MarkView/Models/Workspace/WindowComposition.swift:9`.

| Swift protocol (file) | Go interface | Owner |
|---|---|---|
| `ProjectProviding` (`MarkView/Models/Shared/ProjectProviding.swift`) | `project.Reader` | SHELL-05 |
| `WindowCommands` (`MW/WindowCommands.swift`) | the command table of 4.4, plus `contract.WindowCommands` for Go callers | SHELL-01 |
| `WindowSessionHost`, `WindowSessionWindow` | `session.Host` | SHELL-06 |
| `ToolTabsWindow`, `ToolOpening`, `ToolOpener` | `workspace.ToolWindow`, `workspace.ToolRunner` | SHELL-06 |
| `FileOperationsHost` | `fileops.Host` (one method: refresh) | SHELL-05 |
| `AITerminalsHost` (extends `TerminalLinkTarget`) | `terminals.Host` | SHELL-08 |
| `BrowserHostWindow`, `DevServerTerminals`, `BrowserSessionHost` | `browserhost.Window`, `.DevServers`; `browser.SessionHost` | SHELL-08, browser slice |
| `FeatureFlowTabs` | `flow.Tabs` | SHELL-07 |
| `CodeXRayHost`, `ArchitectureHost`, `InsightHost`, `ResearchHost`, `CockpitWindow`, `StudioWindowServices`, `PDFCitationHost`, `AgentControlWindow`, `ProjectOperationsPresenter` | same names in their feature packages | their slices |

A tool that needs wiring registers `ToolRunner{ID() ; Prepare(root) ; NewTab(root) (Tab, bool) ; Opened(tab) ; ProjectOpened(root) ; ProjectClosed() ; Close()}`. `ToolTabsRouter` becomes a map from tool id to runner. Close order is part of the contract (`MW/WindowComposition.swift`, `close()`): tabs, project, polls, code analysis, flow, browser, tools, terminals, Git, tasks, subscriptions.

### 4.4 Tool registry and tab kinds
Ids, titles and sentinel paths are saved values and never change (checked by `HT/ToolRegistryHostTests.swift`). Sentinels are `.dde/.markview-<name>`.

| ToolID | Title | Sentinel name | macOS keys | Toolbar | View menu slot, order, needs folder | Restored |
|---|---|---|---|---|---|---|
| `git` | Git | `git` | none | primary | none | yes |
| `deployments` | Build & Deployment | `deployments` | Ctrl+Cmd+D | primary | after Agents, 1, no | yes |
| `workflow` | Workflow | `workflow` | none | primary | none | yes |
| `qa` | End-to-End QA | `qa` | Cmd+8 | primary | after Web Preview, 2, yes | yes |
| `uiStudio` | UI Studio | `ui-studio-` plus session id | Cmd+7 | primary | after Web Preview, 1, yes | no |
| `cockpit` | Copilot Cockpit | `cockpit` | none | primary | after Web Preview, 3, yes | no |
| `discussions` | Discussions | `discussions` | Ctrl+Cmd+I | after Browser | after Agents, 2, no | yes |
| `audit` | Audit | `audit` | none | after Browser | after Web Preview, 4, yes | yes |
| `presentations` | Presentations | `presentations` | none | after Browser | after Web Preview, 5, yes | yes |
| `changeReview` | File changes | `file-changes` | none | none | none | yes |

Every tool has a different SF Symbol; SF Symbols may not ship on Windows. A search for literal symbol names in `MarkView/` gives 200 distinct names. SHELL-03 maps them by their SF name to one bundled open icon set in `go/ui/src/kit/icons.ts`; a missing name fails the build.

Tab kinds (`MW/DocumentState.swift`): file, insight, architecture(scope), terminal, image, pdf, archive, github, browser, data, tool, prototype, uiStudio, cockpit. The editor page draws file, data, architecture and insight; every other kind is a React view or a hosted view above it, and the editor stays mounted (`VW/WorkspaceWindow+Center.swift`, `tabContent`).

### 4.5 React folder structure
```
go/ui/
  app/window/page.tsx        workspace window (reads ?w=)      owner SHELL-09
  app/settings/page.tsx      settings window                   owner SHELL-13
  src/contract/              generated types + topics.ts       owner SHELL-01 (generated, never edited by hand)
  src/lib/                   useSnapshot, useCommand, useWindowState, useSetting, useSignal, usePrompt, PageHost   owner SHELL-03
  src/kit/                   components, icons.ts, tokens.css  owner SHELL-03
  src/features/<name>/       one folder per unit, exclusive owner
      feature.ts             exports defineFeature({...}); the only file other code may import
      *.tsx, *.module.css, *.test.tsx
  scripts/collect-features.mjs   writes src/generated/features.ts from src/features/*/feature.ts
```
`defineFeature` may contribute `tools` (tool id to component), `tabKinds`, `leftPanels`, `rightPanels`, `sheets`, `settingsSections`, `statusItems` and `commands`. Adding a panel means adding a folder; no shared list is edited, so agents do not meet in one file. ESLint boundary rules: a feature imports `contract`, `lib`, `kit` and its own folder only. Every view gets data through `useSnapshot`, so it runs in tests and in a plain browser with `src/lib/mock.ts`. Commands take part in search and shortcuts through the same table:

```ts
defineCommand({ id: "shell.openFolder", title: "Open Folder…", menu: "file/10",
  keys: { win: "Ctrl+Shift+O", mac: "Cmd+Shift+O" }, enabled: s => true, whenTerminal: "app" })
```

### 4.6 Component library (SHELL-03)
Counts are uses in `MarkView/Views` found by a text search. They set the priority.

| Component | Replaces (count) |
|---|---|
| `Button` variants plain, bordered, borderless, prominent, link, small; sizes mini, small, regular, large | `Button` (1,162), `SmallButton` |
| `IconButton` with tooltip and required label, `ToolbarButton` with states closed, open, current | top bar buttons |
| `Menu`, `ContextMenu`, `Submenu`, `MenuNote` | `Menu` (79), context menus |
| `TextField`, `SecureField`, `TextArea` (paste and drop of images), `SearchField` | `TextField` (165), `TextEditor` (24), `SecureField` (7) |
| `Select`, `Segmented`, `RadioGroup`, `Checkbox`, `Switch`, `Stepper`, `Slider`, `DatePicker`, `ColorField` | `Picker` (118), `Toggle` (75), `Stepper` (7), `Slider` (3), `DatePicker` (2), `ColorPicker` (1) |
| `Sheet`, `Popover`, `ConfirmDialog`, `PromptDialog`, `Tooltip`, `Banner`, `Toast` | sheets, popovers, `NSAlert` |
| `SplitPane` (min sizes, saved width, keyboard resize), `ScrollArea`, `Divider`, `GroupBox`, `Disclosure`, `Section` | `HSplitView` (4), `VSplitView` (1), `ScrollView` (125), `GroupBox` (17), `DisclosureGroup` (20) |
| `VirtualList`, `VirtualTree`, `TileGrid`, `DataTable` | `LazyVStack` (41), `LazyVGrid` (12), `List` (5) |
| `Spinner`, `ProgressBar`, `Badge`, `StatusDot`, `KeyCap`, `FactRows`, `EmptyState`, `PanelTabs`, `Relative time` | `ProgressView` (124), `FactRows`, `PanelTabButton` |
| `Attachments` (strip, menu, paste, drop) | `ImageAttachmentViews` |
| `PageHost` (iframe plus bridge channel), `NativeViewSlot` (rectangle for a native web view), `Overlay` (reports its rectangle, see 9, risk 2) | `NSViewRepresentable` hosts |
| `CanvasStage` (device pixels, pause when hidden, Reduce Motion) | Core Animation hosts, `TimelineView` (17), `Canvas` (4) |

Use headless accessible primitives for menus, dialogs, popovers and trees, styled with the tokens. All dialogs are drawn in the page: the Wails documentation lists `AttachModal` for macOS only (https://v3.wails.io/features/windows/multiple).

## 5. macOS dependencies and the Windows replacement (each with file:line evidence)

### 5.1 Windows of the application
| Window | Evidence | Windows design |
|---|---|---|
| Workspace, many; min 900 x 600, first size 1200 x 800 | `MarkView/App/MarkViewApp.swift:160,163`; `MW/WindowSessionController.swift:168` | Wails window with `?w=<uuid>` |
| Settings, one, min 600 x 440, first 640 x 740; bound to the workspace that opened it, released on close | `MarkView/App/DDESettingsWindow.swift:29` | second Wails window; rebinding publishes a new `settings.workspace` |
| QA picture viewer; browser popup; QA web window; off-screen screenshot window | `MarkView/Views/QA/QAViewerViews.swift:41`, `MarkView/Views/Browser/BrowserPopup.swift:33`, `MarkView/Views/QA/QAWebWindow.swift:7`, `MarkView/Bridge/PrototypeScreenshots.swift:147` | other slices; they use the window service of SHELL-06 |

Window sheets driven by `WindowRequests`: PDF book, graph creator, prototype creator, definition of done, project search, operation console, operation editor, intake, new project, GitHub publish, cycle time (`VW/WorkspaceWindow+Events.swift:70-117`, `VW/WorkspaceWindow+Header.swift:12`). One sheet is shown at a time; the topic `shell.requests` holds a single value.

Title bar: macOS hides it and draws under it (`VW/WorkspaceWindow+Events.swift:200`). For Windows keep the native title bar in release 1. It gives snap layouts, the system menu and high contrast without extra code. The title text is folder name, space, U+2014, space, `MarkView <version>` (`MW/WindowTitle.swift`).

### 5.2 Menus
File: New Window (system item), Open File, Open Folder, New Project, Publish to GitHub, Close Folder, Link Folder, Recreate Metadata, Remove Metadata, Save, Export PDF Book, Export PDF. View: Search Project, Theme, Toggle File Tree, Toggle Right Panel, Agents, [after Agents tools], X-Ray, Browser, Preview Web App, [after Web Preview tools], Layout submenu. Settings: DDE Settings. SwiftUI adds Edit, Window and Help by itself; Windows needs explicit Edit (Undo, Redo, Cut, Copy, Paste, Select All), Window and Help menus. Items without a folder are disabled as in `MarkView/App/MarkViewApp.swift`. The top bar adds New, AI, Browser, Layout and More menus (`VW/WorkspaceWindow+Header.swift`, `VW/ProjectToolsMenu.swift`). All are generated from the command table of 4.5.

### 5.3 Keyboard shortcuts
| Action | macOS | Windows | Conflict and ruling |
|---|---|---|---|
| Open File / Open Folder | Cmd+O / Shift+Cmd+O | Ctrl+O / Ctrl+Shift+O | Ctrl+O belongs to the shell while a terminal has focus |
| Save | Cmd+S | Ctrl+S | The page also handles it (`Resources/Editor/js/markview-edit.js`); the page wins and sends `saveRequested`. Terminal keeps Ctrl+S |
| Export PDF / PDF Book | Cmd+E / Shift+Cmd+E | Ctrl+E / Ctrl+Shift+E | Terminal keeps Ctrl+E |
| Search Project | Shift+Cmd+K | Ctrl+Shift+K | none; Ctrl+K stays "insert link" in the editor |
| Theme | Shift+Cmd+T | Ctrl+Shift+T | People may expect "reopen closed tab"; accepted for parity |
| DDE Settings | Shift+Cmd+, | Ctrl+Shift+, and Ctrl+, | second binding is new |
| File Tree, Right Panel, Agents, X-Ray, Browser, Preview, UI Studio, QA | Cmd+1 to Cmd+8 | Ctrl+1 to Ctrl+8 | Shells read Ctrl+2 to Ctrl+8 as control characters. The app wins, because Ctrl+3 must leave the terminal |
| Build & Deployment | Ctrl+Cmd+D | Ctrl+Shift+D | Ctrl+Alt+D is AltGr+D and types a letter on some layouts, so it is not used |
| Discussions | Ctrl+Cmd+I | Ctrl+Shift+I | WebView2 opens developer tools with it unless browser accelerators are off (Microsoft "browser features" page) |
| Switch editor mode | Shift+Cmd+P | Ctrl+Shift+P | in page |
| Bold, italic, link, refresh | Cmd+B, I, K, R | Ctrl+B, I, K, R | in page; WebView2 reload on Ctrl+R must be off |
| Find | Cmd+F | Ctrl+F | page, PDF reader, data views each handle it; WebView2 find must be off |
| Go to definition / usages | F12, Shift+F12, Cmd+click, Option+Cmd+click | F12, Shift+F12, Ctrl+click, Ctrl+Alt+click | page tests only `metaKey` today, see 6; developer tools must be off in release builds |
| Code back / forward | Cmd+[ / Cmd+] | Alt+Left / Alt+Right, also Ctrl+[ / Ctrl+] | Ctrl+[ is Escape in a terminal, not relevant in the code view |
| Reload browser tab | Cmd+R | Ctrl+R, F5 | only while a browser tab has focus |
| Send in composers | Cmd+Return | Ctrl+Enter | none |
| Trash selection in Files | Delete | Delete | macOS uses the backspace key; use Delete only, not Backspace |
| Image viewer | + - 0 1 Space Left Right | same | none |
| Close window, new window, quit, minimize | system Cmd+W, N, Q, M | Alt+F4 (window), Ctrl+N, none, none | Cmd+W closes the WINDOW on macOS. Proposal: Ctrl+W closes the active tab. Needs the owner's decision |
| Default and cancel buttons | Return, Escape | Enter, Escape | `Sheet` handles both |

Dispatch: one React `keydown` listener in the capture phase reads the command table; `PageHost` forwards keys that the framed page did not use; a native browser view forwards through its accelerator event. Menus show the key text only and register no accelerator, so nothing fires twice. In a terminal every plain Ctrl+letter goes to the shell; Ctrl+Shift+letter and Ctrl+digit go to the app. Turn off WebView2 browser accelerator keys (https://learn.microsoft.com/en-gb/microsoft-edge/webview2/concepts/browser-features).

### 5.4 Other dependencies
| macOS | Evidence | Windows |
|---|---|---|
| File types and folder in `Info.plist`; open event | `MarkView/Info.plist`; `MarkView/App/MarkViewApp.swift`, `application(_:open:)` | Installer writes ProgIDs for md, markdown, mdown, mkd, canvas as proposed default, and adds MarkView to "Open with" for json, xml, plist, xsd, svg, yaml, yml, pdf, and "Open in MarkView" on folders. Wails sets associations through its NSIS installer (https://v3.wails.io/guides/file-associations/). A person must choose the default app; an installer cannot |
| Finder Quick Action polls a file once a second | `CORE/FinderOpenRequests.swift` | not ported; replaced by single instance. Port only if macOS ships |
| Second launch | the system sends an event | Wails single instance passes `Args` and `WorkingDir` (https://v3.wails.io/guides/single-instance/). Treat them as untrusted: resolve against `WorkingDir`, clean, check existence, cap at 256 paths. Then `enqueueOpen`. The first process calls Restore and Focus; the second must allow foreground change first |
| Trash | `MW/FileOperationsController.swift:32` | `IFileOperation` with recycle flags, no system dialog. A drive without a Recycle Bin must return an error and never delete |
| Reveal, open with default app | `VW/FileTreeView+Menus.swift:80,111` | `explorer /select,` with one quoted argument; `ShellExecute` with verb `open` after an extension check. Label "Show in Explorer" |
| Open in Terminal.app | `VW/FileTreeView+FileActions.swift:96` | Windows Terminal `wt -d <folder>`, else PowerShell. Label "Open in Windows Terminal" |
| Notifications and their routing | `MW/AssistantNotifier.swift`; `MarkView/Models/ProjectOps/ProjectOperationNotificationRouter.swift` | toast with the same user info keys; needs an AppUserModelID from the installer. The body never contains the question |
| Clipboard text plus image in one write | `MW/BrowserHost.swift:176` | one clipboard transaction with text and PNG/DIB formats |
| Folder watch by one descriptor on the root, plus 10 s poll | `MW/WorkspaceFileTreeStore.swift:155,179` | `ReadDirectoryChangesW` on the shown folders; keep debounce and poll. A watched folder cannot be renamed by others on Windows unless opened with share delete |
| Follow the system appearance | `MA/WindowTheme.swift:14` | `AppsUseLightTheme` registry value plus the settings change message |
| Reduce Motion | `VA/WelcomeBackdropView.swift:73` (the only native check) | `prefers-reduced-motion` in the page. Apply it to all kit animation, not only the backdrop |
| Window occlusion pauses polls | `CORE/PollingScheduler.swift` | minimized, cloaked (other virtual desktop) and inactive. Full occlusion is not detected in release 1 |
| `defaults` snapshot per window | `MW/WindowUIState.swift:65` | copy of the settings map when the window is created |
| Drag files in | `VW/WorkspaceWindow+Events.swift:12`, `VW/FileTreeView+Rows.swift` | Wails file drop gives absolute paths, element id, classes and position (https://v3.wails.io/features/drag-and-drop/files/). It lists no key state, so read the Ctrl key in Go when the drop arrives |
| Drag inside the app (tree move, tab order) | `VW/TabBarView.swift:196` | HTML drag with private types `application/x-markview-files` and `application/x-markview-tab`, plus plain path text for editor and terminal |
| Drag a file out to another app | `VW/ImageViewerView.swift:117`, `VW/FileTreeView+Rows.swift:155` | not covered by the Wails page; needs OLE drag. Defer; "Show in Explorer" and "Copy" are the substitutes |
| Finder label, `~` shortening, `/` paths in text | `VW/FileTreeView+Rows.swift` | `%USERPROFILE%` shown as `~`; show backslashes to the person |

### 5.5 Themes: how native views and pages share tokens
Today a theme file has `native` colours for SwiftUI (`ThemePalette`) and `web` token groups `t`, `syn`, `struct`, `term` for the pages; missing web tokens are derived from the native ones (`MA/ThemeDefinition+Web.swift`). In the port both consumers are web pages, but the split stays:
- Go parses, validates, derives and builds the palette and payload once. React never computes a colour.
- `shell.theme.css` carries `--mv-bg`, `--mv-bg-sidebar`, `--mv-bg-input`, `--mv-bg-hover`, `--mv-bg-active`, `--mv-bg-banner`, `--mv-text`, `--mv-text-dim`, `--mv-text-bright`, `--mv-border`, `--mv-selection`, `--mv-accent`, `--mv-on-accent`, `--mv-badge`, `--mv-blue`, `--mv-green`, `--mv-orange`, `--mv-yellow`, `--mv-purple`, `--mv-red`, `--mv-cyan`, `--mv-ui-scale`, `--mv-workspace-opacity`. `src/kit/tokens.css` only names them. A lint forbids literal colours in features.
- Pages keep `setTheme(id, accent, definition)` and `mvSetTheme`, and the first-paint attributes `data-preset`, `data-theme`, `data-accent`, `data-theme-tokens` (`MA/WindowTheme.swift:152`). The asset server writes them into the page so nothing flashes.
- Interface scale: 80 to 200 percent in steps of 10; other values mean 100 (`MA/AppFontScale.swift`). Sizes in `kit` are `calc(<px> * var(--mv-ui-scale))`. Font: Segoe UI Variable, then system.
- High contrast mode of Windows: honour `forced-colors` in `kit`; no Swift equivalent exists.

### 5.6 Backdrops: port as canvas
Decision: one Canvas 2D engine, scenes as pure functions `draw(ctx, t, scene, colors)`. The scene models are plain data from a seeded generator, so they port 1 to 1 to TypeScript; only the layer code (basic and keyframe animation, gradient and shape layers in `VA/`) is redesigned. Do not use WebGL: the scenes are bounded (at most 220 matrix columns, 140 or so network nodes).
- All 18 ids stay registered from release 1 with order, title and flags. Ten are drawn: matrix, aurora, bugs, network, orbit, blueprint, circuit, garden, launch, gitflow. These include every scene By Project can choose. The other eight (typewriter, deepsea, warp, living-cell, crystal-growth, molecular-diffusion, wave-interference, thermal-convection) draw a still gradient until SHELL-15. Dropping an id would make `WelcomeBackdrop.stored` replace the person's choice with Matrix and save it.
- Cap 30 frames per second, device pixel ratio at most 2, stop when hidden, minimized or covered by a tab. Reduce Motion draws one still frame. Rebuild 150 ms after a resize ends. Mouse events pass through; hidden from assistive technology.
- Scene coordinates grow upwards from the bottom left (`MA/WelcomeBackdrop.swift`); flip once in the engine.

### 5.7 Accessibility
The views carry 211 accessibility modifiers. Keep every label text. New duties on Windows: tree with `role=tree`, levels and expanded state; tab strip with `role=tablist`; focus ring; focus trap and return in sheets; live region for notices and save errors; keyboard path for each drag action (Move to, tab reorder with Ctrl+Shift+PageUp and PageDown); Narrator check of the Files panel and dialogs. The Swift file list has no arrow-key navigation; the tree component adds it.

## 6. Behaviour that is easy to break (exact limits, timeouts, orders, formats, regex, Unicode/UTF-16 offsets, sorting, date formats, path separators, line endings, file locking, race rules; file:line evidence)

**Tabs and documents**
- A page message names its document (`doc`, a tab UUID). A named tab that is closed means the message is dropped, never applied to the active tab. An unnamed message goes to the active tab (`MW/EditorDocumentRouting.swift`, BUG-031). Compare UUIDs without regard to case; Swift writes upper case.
- Active index -1 is the pinned Welcome tab, also while tabs are open. After closing several tabs: keep the active one, else nearest left, else first right, else Welcome (`CORE/TabClosing.swift`). Closing one tab clamps the index instead (`MW/TabsController.swift`, `normalizeActiveTabIndex`).
- A text open that finishes after the folder changed is dropped (`generation`). Opening the same path twice at once gives one tab.
- Files are written as UTF-8 bytes of the tab text, permissions kept (`MW/TabsController+Editing.swift:101`). No line ending is changed. On Windows, test that a CRLF file is still CRLF after an edit in the page.
- Open files are checked every 2 s while terminals run (`MW/TabsController+DiskChanges.swift:51`); only unmodified tabs reload, and only if the text still equals what was read.
- Heading ids in Go are random per parse; the page's own ids replace them. Do not compare them in golden files.
- Line link pattern: `^L(\d+)(?:-L?(\d+))?$` (`MW/WorkspaceManager+Documents.swift:116`). Wiki links with `..` are refused; heading scroll waits 600 ms (line 171). Canvas references that are absolute or contain `..` are refused (line 182): on Windows also refuse drive letters, UNC paths and backslashes.
- Tab icons, modified dot and titles: `VW/TabBarView.swift`. Titles depend on kind (`Terminal: <folder>`, `X-Ray: <name>`, `PR X-Ray`, `Prototype: <slug>`).

**Unsaved text can be lost in the Swift app (found by reading, not run).** `closeOtherTabs`, `closeTabsToRight` and `closeAllTabs` do not ask (`MW/TabsController+Closing.swift:71,77,91`). `openFolder` empties the tabs without asking (`MW/WorkspaceManager.swift:148`). The window close check asks about assistants and operations but not about documents (`MW/WindowSessionController.swift:364`). None of these three ends the shell of a removed terminal tab or closes a removed browser session; the shells live until the folder or window closes. Recommendation: port with a question (`resolveUnsavedChanges`) and a proper end of sessions, and record it as an intended difference.

**Files**
- Folders first, then the field, ties by name ascending. `FileBrowser` compares names without case and then by code point; `FileTree` uses lowercased text only (`MW/FileBrowserModel.swift:231`, `MW/FileNode.swift`). Name search ignores case and accents (line 188): fold with Unicode NFD and remove marks.
- Search is breadth first, at most 2,000 matches and 300,000 visited items, does not follow links to folders, waits 250 ms after typing (`MW/FileBrowserModel.swift:263`, `VW/FileTreeView+Model.swift:208`).
- Hidden means a leading dot or the hidden flag (line 165). On Windows read `FILE_ATTRIBUTE_HIDDEN`.
- Drop rule: move when every item is inside the project or a linked folder, else copy; the modifier forces a copy (`MW/FileOperationsController.swift:93`). Windows modifier: Ctrl. Taken names become `name 2.ext`. Nothing is overwritten and a folder never goes into itself (`CORE/FileTransfer.swift`).
- Nested selection: a folder and its children selected together act on the folder only (`VW/FileTreeView+Selection.swift`, `withoutNested`). The project folder and linked folders are never dragged, moved or trashed.
- Trash dialog lists the first 6 names. `closeTabs(under:)` handles file, image, pdf and archive tabs but not data tabs (`MW/TabsController+Closing.swift:61`); include data tabs.
- Name check allows characters Windows forbids. Add `< > " | ? * \`, control characters, trailing dot or space, and the reserved device names. A rename that changes case only goes through a temporary name.
- An open preview, terminal or SQLite file locks its folder on Windows. Before rename, move or trash, release handles of tabs under the path, then retry sharing violations for up to 2 s.
- Excluded folders match by plain text prefix (`MW/WorkspaceFileTreeStore.swift:111`), so `src` also excludes `src2`. "Stage All in Folder" has the same fault (`VW/FileTreeView+FileActions.swift:88`). Fix both with a separator.
- Relative paths, document ids, sentinel and excluded values always use `/` in stored data. Convert only at the file system edge. Compare Windows paths without case, but keep the case on disk.

**Opening a folder**: order is operations store, remember folder, register the browser, cancel tasks, reset tabs, reset analysis, then a cancellable task: legacy prototype move, tree, watcher, database, Git, flow, tools, index, automatic analysis (`MW/WorkspaceManager.swift:140`). The 100 ms waits exist for SwiftUI drawing; drop them. The task result is true only when the folder really opened; session restore depends on it (BUG-139). Recent folders 30, recent files 20 (`MW/ProjectContext.swift:36`). A single Markdown file opened without a folder uses database `file_<name>.db`.

**Index process**: the app starts itself with `--dde-index <folder>` and reads `[mvindexer] N/M` from stderr (`MW/ProjectContext.swift:366`). A chunk can end inside a line; read by lines in Go. The other modes to keep: `--mcp-browser`, `--mcp-project`, `--mcp-control`, the assistant call flag, `--project-call`, `--remote-workspace-mcp`, `--remote-workspace-guard` (`MarkView/App/DDEAppEntry.swift`). They must run before single instance and window code. A Windows GUI program has no console: stdio works only when the parent passes handles. Test it, or ship a second console program.

**Session**: save 400 ms after the last change, one writer, a rising revision, nothing after quit begins. A window still restoring is saved with its old state. Windows are written front to back. The first window of a launch takes the first saved state. A file from a newer version is never written and the person is told once per launch. Tabs return only if the folder opened and is still the current one (`MW/WindowSessionController.swift`, `MW/WindowSession.swift`). Every restore step tolerates a missing file; a draft of a deleted file comes back as a tab.

**Quit order** (`MarkView/App/MarkViewApp.swift:70`): ask about running operations, freeze questions, finish relay settings, finish connection changes, save the session, cancel Cockpit runs and wait. Then stop servers and all child processes. Windows log-off gives about 5 s: save the session first there.

**External opens**: the queue is kept until a restored, active window takes all of it at once. Only files: an empty window or a new one without side panels. Any folder in the request: the active window (`VW/WorkspaceWindow+Events.swift:239`). In Swift the poll stops when the last window closes and only a launch starts it (`MW/WindowSessionController.swift:219`, `MarkView/App/MarkViewApp.swift:115`), so a later window gets no Quick Action request; do not copy that.

**Panels**: a toggle never hides the last of files, centre and right (`MW/WindowChrome.swift`). Compact when width is below 1280 times scale; top bar compact below 1100 times scale (`VW/ContentView.swift:159`, `VW/WorkspaceWindow+Header.swift:7`). Left width 180 to 6000, standard 220; right 320 to 1200, standard 500, at most half on restore; centre at least 400 (`VW/WorkspacePaneWidths.swift:10,77`). Agents panel at least 280 x 180, offsets from the bottom right corner.

**Layout files**: 16 KB, 64 files, id `^[a-z0-9][a-z0-9-]*$` up to 40, name 40, summary 120, unknown keys refused, a boolean is not a schema number, reasons are exact sentences (`MW/LayoutPreset.swift`). **Theme files**: 64 KB, 64 files, id equals the file name, contrast 4.5 for text and 3.0 for the accent, 8 chart colours, `vars` only in built-in themes (`MA/ThemeDefinition.swift`). Go must round half away from zero as Swift `rounded()` does and use the 0.03928 threshold (`MA/AppTheme.swift:48`), or derived colours differ by one.

**Terminals**: commands are quoted for a POSIX shell and joined with `&&` (`MW/AITerminalsController.swift:96`); preview sets `PORT=<n> <command>` (`MW/BrowserHost+Preview.swift:84`). PowerShell and cmd need other quoting and `$env:PORT`. Pass environment and arguments to the process instead of typed text where possible. Preview waits 180 s, checks every 700 ms, ports every third round.

**Pages with Command-only tests**: `markview-code-nav.js`, `markview-terminal.js` and `markview-organism-view-toolbar.js` in `MarkView/Resources/Editor/js/` check `metaKey` alone. Change them at the source to a platform test and rebuild `editor.bundle.js`. Do not make the shim report `metaKey` for Ctrl: xterm and CodeMirror read both keys and Ctrl+C or Ctrl+S would break.

**Notices**: panel 372 wide, 3 cards, finished work leaves after 12 s, waiting questions stay (`VW/Questions/AssistantNoticesOverlay.swift`).

## 7. Persistent formats and protocols touched (paths, schema versions, field names)
| What | Where | Format |
|---|---|---|
| Window sessions | `<app data>/MarkView/windowSessions.json`, private to the user | envelope `{schema:1, updatedAt, data}`, payload `{version:1, windows:[...]}`; a bare payload is also read. Window: `id, folder, tabs, activeTabIndex, panels, frame, minimized, theme, uiState` |
| Tab entry | same | one key per case: `{"file":{"url","draft":{"content","original"},"notes","scroll"}}`, `{"image":{"_0":url}}`, also pdf, archive, terminal, browser, data, architecture; github `{"_0":{"issue":{number,repo,title}}}`; tools `{"git":{}}`. Any unknown name reads as a tool and is skipped on restore |
| `uiState` value | same | `{"bool":{"_0":true}}`, also int, double, string. Swift's generated coding; make a golden file |
| `frame` | same | CGRect coding `[[x,y],[w,h]]`, origin at the bottom left of the main screen. Assumption from the standard library; confirm with a golden file. On Windows use the top left origin in physical pixels; the file is per computer, so nothing is shared |
| File URLs | same | `file:///C:/dir/a%20b.md`; read and write percent encoding and UNC hosts |
| Recent files | `<app data>/MarkView/recentFiles.json` | schema 1 envelope, array of paths |
| Drafts of new projects | `<app data>/MarkView/ProjectDrafts/<UUID>/draft.json` and `workspace/` | schema 1 envelope, ISO 8601 dates |
| Own themes and layouts | `<app data>/MarkView/themes/*.json`, `layouts/*.json` | schema 1; never written by the app |
| Settings | names in `CORE/SettingsKeys.swift` | names unchanged. Themes: `theme.lastChanged.v1` holds JSON bytes |
| Project colour | setting `project.colors`, key = real path; automatic colour = FNV-1a 64 of the lower-case folder name modulo 8 | must match across systems |
| Page theme payload | `ThemeDefinition.webPayload` | one line, sorted keys, `/` not escaped, lower-case `#rrggbb` |
| Workspace folders | `.dde/cache/{provider_responses,embeddings,indexes}`, `.dde/overlays` | created on open |
| Picture scheme | `markview-doc:///<path>`, 12 picture extensions, inside project or document folders after resolving links (`MW/DocumentFiles.swift`) | becomes an HTTP route of the asset server; the page URL form must be mapped by the shim |

`<app data>`: `%APPDATA%` on Windows, Application Support on macOS, `$XDG_CONFIG_HOME` on Linux. A build with another bundle id uses its own folder (`MW/WindowSessionController.swift`, init); keep that with an app id setting.

## 8. Test plan (which Swift tests port 1 to 1, which need a fake, which need golden files made by the Swift app, new Windows-only tests)
Many Swift tests are one test function that calls a list of check methods with a sentence each. Port every sentence as a named Go subtest and compare the count of sentences, not of functions.

- **1 to 1, table tests**: tool registry, welcome catalogue, chrome, layout presets and catalogue, theme model and user files, project colours, tab controller, document routing, document files, file browser rules, chunker, web clip names, backdrop registry and scene models.
- **With a fake**: session snapshot (`HT/WindowSessionSnapshotHostTests.swift` already has a fake host), file operations (injected trash function), project context (fake database and process), terminals and browser host (fake session), flow (fake assistant and Git), router (fake runners). Shared fakes live in `go/internal/shell/shelltest`, owned by SHELL-01: `FakePrompts` with scripted answers, `ManualLoop`, `FakePublisher`, `FakeClock`.
- **Golden files made by the Swift app** (Assumption: a Mac with Xcode is available for this one export): (1) `windowSessions.json` with every tab kind, `uiState` types and frame; (2) palette and web payload of the 17 themes, each with and without an accent; (3) derived theme from four colours; (4) `MatrixScene`, `AuroraScene`, `NetworkScene`, `BugScene` for fixed size and seed; (5) recent files and a draft; (6) all sentences of ignored theme and layout files. Without a Mac, (2) and (3) can be checked only against the contrast rules, which is weaker.
- **UI**: component tests with a mock publisher; screenshot tests of `kit` in one dark theme, one light theme, at 100 and 150 percent; an accessibility scan of every feature story; one keyboard test per row of 5.3, run with focus in the frame, the editor, a terminal and a browser tab.
- **New, Windows only**: second launch with relative, quoted and Unicode paths; association launch before and after start; trash on a local, a network and a removable drive; rename of a folder with an open terminal inside; reserved names; paths over 260 characters; case-only rename; UNC project; CRLF round trip; drop with and without Ctrl; restore on a missing monitor and on mixed scale; log-off during a save; toast click while minimized; each command line mode with piped stdio; AltGr typing on a German, a Polish and a US International layout; Narrator pass.
- **Leak tests**: `testAClosedWindowsWorkspaceIsFreed` becomes: open and close 20 windows, then goroutines, handles and child processes return to the start value.

## 9. Risks and open questions (ranked; say what experiment settles each)
1. **Same-origin frames give page scripts the whole native interface.** A Markdown document, web clip or AI answer that beats the sanitizer in a frame of the same origin can reach `parent` and call every bound Go method, terminals included. Today it can only post messages that `bridge-contract.json` allows. *SP-1*: serve the pages from a second host name, talk through `postMessage` with a private channel, and check local storage, module and WebAssembly loading, theme first paint and clipboard in WebView2.
2. **Native browser views cover the page.** A browser tab, UI Studio or QA view (D11) is its own window surface, so menus, sheets, notices and the floating Agents panel would be drawn behind it. *SP-3*: `Overlay` reports its rectangles; Go cuts them out of the native view's window region, or replaces the view with a still picture while a sheet is open. Measure flicker and focus. Decide before SHELL-09 starts.
3. **Keyboard focus across three layers.** The Wails page on shortcuts does not say what happens when a frame has focus. *SP-2*: a window with one frame, one terminal and one native view; verify the dispatch of 5.3, tab order, input methods for Chinese and Japanese, and the calling window of bound methods.
4. **Prompts no longer stop the world.** 4.1 gives the rule. A test fake that changes tabs while a question is open must run against every caller of `Ask`.
5. **Theme and scene arithmetic drift** between Swift and Go or TypeScript floating point. Golden files (2) to (4) settle it. Scene generation uses 64-bit integers: TypeScript needs `BigInt`.
6. **Speed of `shell.tabs` and `files.listing`** with 200 tabs or 20,000 rows. Measure one snapshot per key press; target below 8 ms in the page. Titles only change on real change, so typing publishes only the first `modified` flip.
7. **Contract churn.** Many agents start from section 4. Freeze after SHELL-01 with a schema test; later changes only add fields.
8. **Parity on Windows only.** macOS menus, proxy icon and dock behaviour are not designed here.

Decisions needed from the owner: (a) Ctrl+W closes the tab, not the window; (b) questions before unsaved text is lost, which the Swift app does not ask; (c) exclusion by whole folder name; (d) ten animated scenes in release 1; (e) native title bar and menu bar in release 1; (f) a Mac for the golden file export.

## 10. Objections to D1-D13, if any
- **D4, same-origin iframes: objection.** Reuse of the pages is right; the same origin is not. Use a separate origin and message passing (risk 1). The pages already post one-way messages through one function (`mvBridge.send` in `MarkView/Resources/Editor/js/mv-kit.js`), and the app calls named page functions with arguments, so nothing in this slice needs direct access. If SP-1 fails, the fallback is same origin plus removal of the Wails runtime from frames, and a Go check that privileged commands come only from the top page.
- **D11, separate WebView2 views: condition.** Accept only with the overlay rule of risk 2.
- **D13, "one goroutine or mutex": narrow it.** Everything inside a window uses the one window loop; a mutex is for app-wide services only. Mixed use inside a window would create lock order problems that the Swift code never had.
- **D12, names in stored data: addition.** Stored relative paths use `/` on every system, or a project cannot be opened by both apps.
- **D4 and Command keys: note.** The pages cannot stay fully unchanged on Windows (three files, section 6).
- No objection to D1, D2, D3, D5 to D10.
