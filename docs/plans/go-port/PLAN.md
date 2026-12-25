# MarkView in Go: execution plan

Read `SPEC.md` first. This plan says who does what, in which order, and what counts as proof.

## 1. How the speed is reached

- **158 units.** Each unit is one session of work with its own files. `ownership.csv` guarantees that two units never port the same Swift file.
- **Interfaces first.** One early unit, CTR-01, freezes all interfaces as compiling code. After that, screens are built on recorded data while the logic is still being written.
- **The longest chain has 14 units.** Everything else can run beside it. After the freeze, between 13 and 36 units become ready in each of the next five waves.
- **Tests are ported before the code.** Agents then work against a clear target and do not wait for a person to judge the result.

Do not start 30 agents at once on the first day. Before the freeze only 1 to 8 units can run, and work started too early would be written against interfaces that still change.

## 2. Phases

| Phase | Units | Agents at the same time | Gate to leave the phase |
|---|---|---:|---|
| **0. Base** | Step 0 of the coordinator prompt, then TST-01 | 1 | An empty Go app builds and is tested on GitHub's Windows, Linux and macOS runners |
| **1. Proof** | SPK-1 to SPK-5, TST-02, TST-03, TST-04, TST-07, AI-12 | up to 8 | Every spike has a written result. Two reference answers came from the Swift app. The parity ledger lists all 1,082 Swift test functions |
| **2. Freeze** | CTR-01, CORE-02, CORE-07, CORE-12, ENG-01, ENG-02 | 4 | `go vet ./...` and `tsc` pass on the skeleton of all packages. A second agent compared each contract with its slice |
| **3. Pilot** | CORE-01, CORE-03, CORE-04, SHELL-03, ENG-04, QA-01 | 6 | Six units merged through the complete process. Real time and token use per 1,000 Swift lines are measured, and this plan gets a forecast |
| **4. Mass work** | all other units, as they become ready | 10, then up to 16 | Milestones A, B and C pass their assembly units |
| **5. Release** | INT-A, INT-B, INT-C | 1 to 3 | Section 6 |

The waves below show how many units could start together if every unit took the same time.

| Wave | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Units | 1 | 8 | 2 | 4 | 13 | 36 | 19 | 32 | 25 | 11 | 4 | 1 | 1 | 1 |

When more units are ready than agents are free, the coordinator picks in this order: a unit that the longest remaining chain waits for, then milestone A before B before C, then the larger unit.

## 3. Proof units

A spike is a short experiment that answers one risky question. Its code is thrown away. Its result is a page in `go/docs/spikes/` with numbers, and a change to `SPEC.md` when a decision falls. All spikes except SPK-4 need a real Windows computer with a screen.

| Unit | Question | Passes when | If it fails |
|---|---|---|---|
| SPK-1 | Can a Wails 3.2.0 app show two windows from a Next.js static export, host the editor page on a fixed second origin, and move large data quickly? | A hostile page in the frame cannot call any Go method. Browser storage survives a restart. The largest page fixture never blocks typing in a terminal for more than 200 ms. Playwright can drive both windows | Same origin with a caller check, or the editor in its own WebView2. Vite instead of Next.js |
| SPK-2 | Can our own second WebView2 live inside the window and follow DevTools commands? | Correct position after resizing and at 100, 125 and 150 percent scaling. Tab key and Japanese input work. Menus appear above it. A click in a frame from another site counts as a real click. Off-screen screenshots take under 2 seconds. Printing to PDF works. Two private instances share no cookies | A separate window, or a video picture of the page |
| SPK-3 | Do the five assistants work in a ConPTY inside a Job Object? | Each one starts, takes a long pasted prompt, stops cleanly in 50 runs, and its helper programs belong to the job. Codex runs in its read-only sandbox | A setup step in Settings. The sandbox is never switched off |
| SPK-4 | Can Go write H.264 video without a C compiler? | 600 frames play on Windows and in QuickTime, faster than real time | The video encoder of the browser |
| SPK-5 | Are saves safe under OneDrive and Microsoft Defender? | 10,000 replacements without lost content. The retry time is chosen from measurements. The search database works in a synced folder, or a rule says where it goes | Keep the database outside the synced folder |

**CTR-01, the contract freeze.** Input: section 4 of slices 01 to 10 and section 6 of `SPEC.md`. Output: `go/internal/...` packages with types, interfaces, stubs and fakes; `go/ui/src/contract/` generated from Go; a table of all events and commands; one recorded data file per screen topic. One agent writes it, and three agents review it against slices 01 to 03, 04 to 06 and 07 to 10.

**CORE-12, secrets, and CORE-13, choice of the shell.** Described in `SPEC.md`, sections 6.2 and 6.3.

**INT-A, INT-B, INT-C.** The assembly unit replaces fakes with the real parts in `internal/app`, runs the complete test plan of its milestone on Windows, and fixes what only appears when the parts meet. It may edit files of any merged unit.

## 4. How one unit is done

Every unit that ports Swift code passes through three agents. No agent checks its own work. Spikes and test tools (SPK, TST, CTR and INT units) have no Swift tests to port first. They need an implementer, a reviewer, and the pass condition written in section 3 or in slice 10.

| Step | Agent | Result |
|---|---|---|
| 1 | **Test author** | Reads the slice, the Swift source and the Swift tests. Writes the Go or TypeScript tests with the same check names, and requests missing reference answers. Commits them. They fail |
| 2 | **Implementer** | Ports the code until the tests pass on Windows and Linux. May not edit the tests of step 1. If a test is wrong, says why, and the test author decides |
| 3 | **Reviewer** | Compares the Go code with the Swift files side by side, checks section 6 of the slice line by line, picks one ported function at random and traces it. Writes findings. The implementer fixes them |
| 4 | **Coordinator** | Runs the gate, merges, updates `units.json`, starts what is now ready |

**The gate grows with the tools.** TST-01 delivers `go run ./tools/testrun` with `quick`, `unit` and `race`. The command `parity` is required after TST-03 is merged, `pages` after TST-05, and `app` after TST-06. When a tool arrives, it also checks all units that were merged before it. All commands run in the `go` folder.

Working rules:

- Each unit has its own branch `go/<unit id>` and its own Git worktree, a second working folder of the same repository.
- Worktrees live outside OneDrive, for example in `C:\src\markview-go\`. OneDrive would try to sync thousands of build files and would lock some of them.
- Pull requests go into the integration branch `go-port`, never into `main`. `main` receives `go-port` once per milestone, with the owner's approval.
- An agent edits only the Go folders of its unit. A needed change elsewhere is a request to the coordinator.
- An agent that fails the same check three times stops and reports what it tried. The coordinator splits the unit, changes the contract or asks the owner.
- An agent's text is not proof. Only a green check on GitHub counts as done.
- The Swift reference stays at one commit. New Swift work is collected and ported after milestone B and again after C.

## 5. Proof of quality

| Layer | Content | Where |
|---|---|---|
| Parity ledger | One row per Swift test function: 447 in the package and 635 in the app. A row turns green only when the named test ran and passed and reported the same check names | Every pull request |
| Reference answers | Output recorded from the unchanged Swift app on a GitHub Mac: stored files, prompts, command lines, layouts, search order, exported tests | Read by tests, written only by the oracle workflow |
| Unit tests with race detector | Linux: everything. Windows: processes, terminals, pipes, stores, and everything at night | Every pull request |
| Page tests | The existing pages in Chromium with a fake connection | Every pull request |
| App tests | The real app in WebView2, driven by Playwright, with screenshots in light and dark | Pull requests that touch the interface, and every merge |
| Fuzz and mutation tests | Random input for parsers. Deliberate small faults that the tests must notice, at least 70 percent of them in pure packages | Night |
| Two-way project test | Swift writes, Go changes, Swift reads again | Every milestone |
| Smoke test by hand | Clean Windows 10 and Windows 11 computers | Every milestone |

The pull request fails when a test or check disappears, a skip or retry is added, a tolerance grows, or a reference answer changes outside its workflow. Slice 10, section 8, has the complete rules.

**The oracle workflow** starts when a branch changes `go/oracle/`, because GitHub starts manual and scheduled workflows only from the default branch. It stores the reference answers as a downloadable result. The coordinator then opens the pull request, because a pull request opened by the workflow itself would not start the checks. This replaces the start by hand in slice 10. Outside a fork, the coordinator starts the nightly jobs by pushing to a branch named `go-nightly`.

GitHub's `windows-latest` computer is Windows Server 2025. It does not replace the smoke test on Windows 10 and 11.

## 6. Release gates

**Every milestone:** zero open findings of high severity, no `todo` rows in the ledger for its units, the two-way project test passes, the performance limits hold, the installer passes the smoke test, and the owner has used the app on a real project.

**Milestone B also:** a security review of the command policy, the MCP servers, the frame isolation and the secrets package by an agent that wrote none of them.

**Milestone C also:** the same review for the browser driver, deployments, QA credentials and remote assistants. No `deferred` rows remain outside milestone D.

## 7. Time and usage

- **Lowest possible time.** The Swift code and its tests are about 21 million characters, roughly 5.7 million tokens. Writing the same amount takes one agent about 11 hours of pure output. Ten agents in parallel cannot finish the writing in less than about one hour.
- **The real time will be much longer,** because agents must read, compile, wait for checks, review and repair. There is no honest number before the pilot. Phase 3 measures it on six units, and the coordinator then writes a forecast here.
- **Usage is large.** The ten agents that wrote the slices used between 0.33 and 0.75 million tokens each. Assumption: a port unit with three agents needs at least 1 million. That means more than 150 million tokens for the project. Check the plan limits before phase 4.
- **Two things do not get faster with more agents:** the identity check for the signing certificate, and the queue for GitHub's macOS runners. Start both in the first week.

## 8. Where agents run

| Work | Place |
|---|---|
| Pure logic, parsers, stores, React components | Anywhere: the Windows computer, or a Linux session |
| Processes, terminals, pipes, WebView2, installer | The Windows computer, or GitHub's Windows runner |
| Reference answers from Swift | Only GitHub's macOS runner |

The Windows computer needs Go 1.26.10, Node 22, Git for Windows, GitHub CLI, the WebView2 runtime, the Wails 3.2.0 command and at least one installed assistant. TST-01 writes a script that checks this.

If the computer becomes slow, reduce the number of agents and not the number of tests.
