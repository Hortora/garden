# tools Index

| ID | Title | Type | Score |
|----|----|-------|-------|
| GE-0002 | Use git -C <path> to operate on a repo without cd-ing into it | technique | 8/15 |
| GE-0003 | Use a second Claude to verify the first Claude's work — and always confirm the absolute file path | technique | 11/15 |
| GE-0006 | Use `>?<` as a safe sed target for SVG text-element replacement in CI | technique | 9/15 |
| GE-0009 | Add a corruption signature check after text transformations that could silently garble content | technique | 11/15 |
| GE-0010 | Order dependent artifact creation by information flow, not by convention | technique | 13/15 |
| GE-0011 | Commit messages describe intent, not content — Claude can be confidently wrong about file state | gotcha | 13/15 |
| GE-0012 | Use git commit hash as authoritative arbiter when multiple Claude instances disagree about file state | technique | 14/15 |
| GE-0013 | Inject mandatory instructions directly into an existing session to override ignored guidelines | technique | 10/15 |
| GE-0015 | Browser cache hides a server fix — tests pass, user still sees the bug | gotcha | 13/15 |
| GE-0018 | Test encoding correctness at every pipeline layer with a shared garbling-signature helper | technique | 13/15 |
| GE-0019 | Generate realistic UI screenshots for blog posts using Playwright headless screenshots | technique | 10/15 |
| GE-0020 | Use `typora-root-url` in YAML front matter to make Jekyll root-relative image paths work in Typora | technique | 10/15 |
| GE-0021 | Queue debug commands as Runnables in the S2Agent for cross-thread execution in onStep() | technique | 12/15 |
| GE-0022 | Dual-runner scenario library: same named tests run against mock and real system | technique | 12/15 |
| GE-0025 | Use a stateful mock as a living specification that accumulates knowledge of the real system | technique | 13/15 |
| GE-0026 | ocraft `S2Coordinator` builder ends with `.launchStarcraft()` — there is no `.create()` terminal call | gotcha | 10/15 |
| GE-0027 | ocraft `agent.debug()` NPEs if called outside `onStep()` — debug interface only initialised during game loop | gotcha | 13/15 |
| GE-0028 | ocraft `DebugInterface` has no `debugSetMinerals(int)` — precise resource setting requires raw protobuf | gotcha | 12/15 |
| GE-0029 | ocraft unit observation returns `UnitInPool` wrapper with Optional fields — not plain `Unit` objects | gotcha | 14/15 |
| GE-0030 | ocraft `Units` enum uses full underscore separation for multi-word building names | gotcha | 11/15 |
| GE-0034 | Use a sparse pair log to avoid O(N²) re-comparison across a growing corpus | technique | 13/15 |
| GE-0035 | Trigger exhaustive sweeps by activity count, not time, to match cost to actual need | technique | 12/15 |
| GE-0039 | Use surefire `reuseForks=false` to isolate Panama FFM native I/O tests from each other | technique | 11/15 |
| GE-0040 | Use `waitpid(WNOHANG)` polling to verify signal delivery in subprocess tests | technique | 11/15 |
| GE-0042 | Python `format(?:ting|ted|s)?` matches "formats" (plural noun) — false positive in text classifiers | gotcha | 11/15 |
| GE-0043 | Use conventional commit scope as the primary feature-clustering signal over file paths | technique | 12/15 |
| GE-0044 | MADR `Date:` field is never auto-populated — always empty unless manually set | gotcha | 13/15 |
| GE-0048 | Large Bash tool output is saved to a temp file — `cat` on that path loops; use Read tool | gotcha | 10/15 |
| GE-0049 | Create and close GitHub issues in bulk with a bash function and URL number extraction | technique | 11/15 |
| GE-0050 | Use conventional commit scope to cluster commits into issues without reading per-commit diffs | technique | 10/15 |
| GE-0054 | Demand-load reference material in Claude Code skills via separate .md files | technique | 13/15 |
| GE-0055 | Restrict Claude Code skill CSO triggers to explicit user invocation; use pointer mentions in callers | technique | 12/15 |
| GE-0074 | tmux resize-pane Silently No-ops for Detached Sessions | gotcha | 14/15 |
| GE-0075 | tmux capture-pane Output Ends with 
 — split() Gives paneHeight+1 Elements | gotcha | 12/15 |
| GE-0082 | html2text strips trailing whitespace inside bold/italic markers via internal `stressed` flag | gotcha | 13/15 |
| GE-0083 | BeautifulSoup `prettify()` silently discards trailing whitespace from inline element text nodes | gotcha | 12/15 |
| GE-0084 | Headless Playwright does not cache iframe responses the way real browsers do — content assertions give false passes | gotcha | 12/15 |
| GE-0085 | Two `sync_playwright()` context managers in the same pytest session conflict with asyncio | gotcha | 11/15 |
| GE-0086 | Regex matching social platform names silently strips content paragraphs that mention those platforms as topics | gotcha | 9/15 |
| GE-0087 | Assert that `iframe.src` changes after a save, not that the iframe content changed | technique | 13/15 |
| GE-0088 | Move trailing whitespace from inside inline HTML elements to after the closing tag before html2text | technique | 11/15 |
| GE-0089 | Use Unicode WORD JOINER (U+2060) as an invisible reversible marker to preserve adjacency information through BeautifulSoup `prettify()` | technique | 10/15 |
| GE-0090 | html2text `stressed` flag: causes `data.strip()` on first text node inside bold/italic — not documented anywhere | undocumented | 11/15 |
| GE-0091 | validate_document.py flags markdown tables inside fenced code blocks as corrupted | gotcha | 11/15 |
| GE-0092 | Use `.locator().all()` not `.locator().nth(n)` when screenshotting multiple elements of the same class | gotcha | 10/15 |
| GE-0096 | send-keys silently interprets "Enter"/"Escape" as key names without -l flag | gotcha | 8/15 |
| GE-0097 | send-keys key name lookup is per-argument, not per-word within an argument | gotcha | 8/15 |
| GE-0098 | capture-pane pads every output line to full pane width — blank lines are grid artifacts | gotcha | 8/15 |
| GE-0099 | attach-session fails from ProcessBuilder — requires a real PTY | gotcha | 8/15 |
| GE-0100 | TUI apps render garbled on WebSocket connect — tmux pane dimensions not synced to browser viewport | gotcha | 8/15 |
| GE-0101 | `page.evaluate()` does not await async JavaScript functions | gotcha | 8/15 |
| GE-0102 | `to_be_visible()` fails on elements inside collapsed parent containers | gotcha | 8/15 |
| GE-0103 | `wait_for_selector(':not(.open)')` waits for visible, but the closed modal is `display:none` | gotcha | 8/15 |
| GE-0106 | SVG textPath `dy` attribute does not reliably position text below a circular arc line | gotcha | 13/15 |
| GE-0107 | Partial Heading Match in `str.replace()` Corrupts Markdown Headings When Heading Has a Suffix | gotcha | 8/15 |
| GE-0108 | Use Deprecated HTML `align` Attribute (Not `style="float"`) for Image Wrapping in Markdown | technique | 12/15 |
| GE-0113 | `gh auth refresh` Requires an Interactive Terminal — the `!` Prefix in Claude Code Won't Complete the OAuth Flow | gotcha | 10/15 |
| GE-0114 | `href="dir/"` serves `index.html` on a web server but opens a directory listing locally | gotcha | 9/15 |
| GE-0115 | `maven-compiler-plugin` `<excludes>` Doesn't Prevent Transitive Compilation | gotcha | 13/15 |
| GE-0118 | `git restore --staged .` Also Reverts Working Tree Changes | gotcha | 10/15 |
| GE-0121 | `mv` Project Folder Invalidates Bash Tool's Shell cwd Mid-Session | gotcha | 11/15 |
| GE-0124 | Renaming a Claude Code Project Directory Leaves Stale Absolute Paths in `.claude/settings.local.json` | gotcha | 12/15 |
| GE-0127 | Use `terminal.paste()` not `ws.send()` to inject text into an xterm.js terminal from JavaScript | technique | 13/15 |
| GE-0129 | iframe swallows mousemove events when the cursor enters it during a drag | gotcha | 11/15 |
| GE-0130 | `JSON.stringify()` in HTML onclick attribute silently truncates at the first inner double-quote | gotcha | 11/15 |
| GE-0132 | Walk text character-by-character tracking quote state to skip keyword matching inside strings | technique | 11/15 |
| GE-0135 | Return resolved data instead of calling a complex interface directly — eliminates mocking even with 12+ overloads | technique | 11/15 |
| GE-0136 | Structured text validators produce false positives from markers inside fenced code blocks | gotcha | 12/15 |
| GE-0137 | `git push` to a non-bare repo is rejected when the target branch is checked out | gotcha | 12/15 |
| GE-0140 | `git filter-branch --msg-filter` doubles footers already in commit bodies — two-pass required | gotcha | 11/15 |
| GE-0141 | Use `$GIT_COMMIT` in `--msg-filter` to selectively rewrite only specific commits by hash | technique | 11/15 |
| GE-0145 | Playwright Java: `waitForFunction(String, WaitForFunctionOptions)` silently serialises options as JS arg | gotcha | 12/15 |
| GE-0147 | Java 11 WebSocket: `ws.request(N)` must be called before `onText` fires | gotcha | 12/15 |
| GE-0149 | Maven Surefire: profile `<excludedGroups/>` doesn't clear base config — use `combine.self="override"` | gotcha | 11/15 |
| GE-0150 | Expose `window.__test` semantic API for robust canvas/WebGL test assertions | technique | 13/15 |
| GE-0151 | Prove WebSocket end-to-end connectivity by waiting for first message, not just `onOpen` | technique | 12/15 |
| GE-0152 | PixiJS 8: Graphics mask added as child of anchored Sprite makes Sprite invisible | gotcha | 13/15 |
| GE-0153 | CSS `var()` in an iframe `<style>` tag silently produces no output | gotcha | 15/15 |
| GE-0154 | Replacing a CSS rule block silently deletes adjacent rules not included in the replacement | gotcha | 13/15 |
| GE-0155 | SVG `fill=""` presentation attributes don't reliably resolve CSS custom properties | gotcha | 12/15 |
| GE-0156 | macOS `sed -i ''` silently empties a file when the pattern contains `**` (double asterisk) | gotcha | 13/15 |
| GE-0157 | macOS tmp filesystem full silently blocks all Claude Code Bash tool commands | gotcha | 13/15 |
| GE-0159 | Gitignored CLAUDE.md symlink for consistent AI workspace config across entry points | gotcha | 14/15 |
| GE-0161 | `gh project item-edit --field-id` rejects field names — requires internal GraphQL node ID | gotcha | 11/15 |
| GE-0162 | Gradle 8.6 fails cryptically when JAVA_HOME points to Java 26 | gotcha | 10/15 |
| GE-0166 | Dispatch parallel agents for exhaustive cross-codebase comparison | gotcha | 13/15 |
| GE-0169 | Assert on side effects, not LLM output, when testing AI tool use | technique | 8/15 |
| GE-0170 | Use real LLM invocations as protocol capture, replace with scripted replay for CI | technique | 8/15 |
| GE-0171 | Use claude `--mcp-config` + `--strict-mcp-config` to test MCP servers in isolation | technique | 8/15 |
| GE-0172 | `claude` CLI subprocess uses keychain OAuth — ANTHROPIC_API_KEY not required on dev machines | gotcha | 8/15 |
| GE-0174 | `git filter-branch` fails with staged changes — even for message-only rewrites | gotcha | 10/15 |
| GE-0175 | Merging a branch with `--delete-branch` auto-closes any PR targeting that branch | gotcha | 11/15 |
| GE-0177 | Python `HTTPServer('localhost', port)` may bind to IPv6 on macOS 14+ — health checks on 127.0.0.1 then fail | gotcha | 12/15 |
| GE-0178 | Use `git filter-branch --msg-filter` with a Python hash→refs mapping to bulk-add commit footers | technique | 11/15 |
| GE-0180 | `jest.useFakeTimers()` also fakes `setImmediate` — mock process exit events hang | gotcha | 12/15 |
| GE-20260412-17c8ce | Enable GitHub Pages Actions source and fix branch protection via gh API — no browser | technique | 12/15 |
| GE-20260412-48e9e2 | GitHub Pages 'Deploy from branch' ignores your Gemfile and builds with Jekyll 3.9 | gotcha | 14/15 |
| GE-20260412-b6c0f8 | Claude Code Read tool fails on files over ~256KB — use offset/limit or Bash grep | gotcha | 8/15 |
| GE-20260412-e4773d | Python regex alternation matches leftmost option — longer pattern must come before any pattern that is a prefix of it | gotcha | 11/15 |
| GE-20260414-3d73c3 | Structure architecture docs as property claims with Guarantees and Graceful Degradation | technique | 14/15 |
| GE-20260414-c08ba3 | `gh issue close` only accepts one issue number — bulk close requires a loop | gotcha | 9/15 |
| GE-20260518-2de2f8 | Maven SNAPSHOT jar from sibling branch persists in .m2 — tests fail with constructor mismatch | gotcha | 10/15 |
| GE-20260518-d1775a | git cherry-pick -X ours brings in new files cleanly but silently discards field additions in conflicted files | gotcha | 11/15 |
| GE-20260518-3adcb9 | git diff main..<branch> shows files as 'Added' when main deleted them but the branch predates the deletion | gotcha | 8/15 |
| GE-20260518-e7b226 | Read any branch's files without checkout using git show and git ls-tree | technique | 10/15 |
| GE-20260518-4b7541 | Apply journal merges to main before merging two epics that both modify DESIGN.md | technique | 8/15 |
| GE-20260518-ae7612 | Bash tool CWD resets between tool calls — jar xf then javap in separate calls uses wrong directory | gotcha | 11/15 |
| GE-20260518-554158 | git add -A silently stages nested git repo as a submodule (mode 160000) | gotcha | 10/15 |
| GE-20260518-cf67e4 | git cherry-pick -X ours silently drops feature code from conflicting files | gotcha | 14/15 |
| GE-20260518-96bd10 | IntelliJ MCP get_file_text_by_path and read_file return stale cached content diverging from on-disk file | gotcha | 14/15 |
| GE-20260518-6e11a4 | Resolve knowledge scope at capture time to prevent audit debt | technique | 14/15 |
| GE-20260519-c93fd8 | `git add -A` after targeted `git checkout <branch> -- <files>` stages all untracked files, not just checked-out ones | gotcha | 11/15 |
| GE-20260519-54d86a | git filter-repo --refs flag does not exempt the non-fresh-clone safety check | gotcha | 11/15 |
| GE-20260520-be8d9e | git filter-repo --force on a non-fresh clone rewrites all SHAs, breaking origin/branch..HEAD range | gotcha | 12/15 |
| GE-20260520-03f1a7 | cc-praxis: hooks/check_project_setup.sh is the canonical source — not install-skills/SKILL.md | gotcha | 13/15 |
| GE-20260520-9807cd | git stash on feature branch: stash pop returns you to that branch — subsequent commits land on it, not main | gotcha | 9/15 |
| GE-20260520-ebd8b7 | Semantic Scholar public API returns full citation networks programmatically — no scraping needed | undocumented | 11/15 |
| GE-20260520-836d5b | cc-praxis sync-local silently updates the deployed session-start hook — indicated only by a status message | undocumented | 11/15 |
| GE-20260520-7fb7a8 | Claude Code Edit replace_all corrupts variable definition when pattern appears in both definition and call sites | gotcha | 10/15 |
| GE-20260521-b6a1a7 | git merge --ff-only brings branch-only workflow markers (.meta, EPIC-CLOSED.md) to main | gotcha | 10/15 |
| GE-20260521-340888 | git branch --merged reports cherry-picked branches as NOT merged — SHA-based, not content-based | gotcha | 10/15 |
| GE-20260521-cb1eea | git diff A...B (three-dot) shows branch's changes since divergence — not what's missing from main | gotcha | 10/15 |
| GE-20260521-c89fd1 | Resolve cherry-pick conflict by checking out the mature-branch version of the whole file | technique | 11/15 |
| GE-20260521-50acf0 | grep -c with || echo 0 produces double-line output — non-empty check sees clean repo as dirty | gotcha | 11/15 |
| GE-20260521-53dae7 | git stash exits 0 with 'No local changes to save' — recording stash@{0} points at the previous stash | gotcha | 10/15 |
| GE-20260521-523b94 | A && B || C shell pattern is not if/else — C runs when A is false, not only when B fails | gotcha | 9/15 |
| GE-20260521-5446cf | Uniform 'N commits behind upstream' across all local branches signals squash-merged stale branches | technique | 11/15 |
| GE-20260521-eaa1e1 | git rebase $BRANCH while on main replays main's commits onto the branch tip, not the other way | gotcha | 10/15 |
| GE-20260413-66dbe0 | Jekyll permalink: pretty silently breaks all relative image paths | gotcha | 15/15 |
| GE-20260413-7f2e60 | Chain Liquid replace filters in Jekyll layouts to fix relative paths without touching source files | technique | 15/15 |
| GE-20260413-83d434 | ImageMagick `convert` silently shadowed by macOS built-in — use `magick` instead | gotcha | 12/15 |
| GE-20260413-83dedd | GitHub Pages `configure-pages` action fails if Pages not enabled via API first | gotcha | 10/15 |
| GE-20260413-c7dc5b | python-build-standalone Windows archive is .tar.gz not .zip — and has no shared/static discriminator | gotcha | 12/15 |
| GE-20260414-007a93 | Use a module-level configurable dict for scoring/bonus rules so strategy is data not code | technique | 11/15 |
| GE-20260414-0a7d31 | bash $() strips trailing newlines — git commit --amend footer concatenates to last line | gotcha | 10/15 |
| GE-20260414-119352 | macOS BSD sed silently ignores \b word boundaries — use perl for Java class renames | gotcha | 13/15 |
| GE-20260414-338984 | sed appends trailing comment inside a Python string argument when the string is the last positional arg | gotcha | 9/15 |
| GE-20260414-4d4976 | Validator cross-checks silently do nothing when their HTML dependency is absent | gotcha | 9/15 |
| GE-20260414-55f1ed | Cherry-pick loop to rewrite commit messages without interactive rebase | technique | 11/15 |
| GE-20260414-5687e0 | mvn test -pl <module> fails with 'cannot find symbol' when sibling module has new classes not yet installed | gotcha | 11/15 |
| GE-20260414-6c9bfc | gh pr create requires --body even when --title is provided in non-interactive mode | gotcha | 9/15 |
| GE-20260414-736039 | Subagent prompts must explicitly include issue-workflow steps — CLAUDE.md automatic behaviours don't propagate | gotcha | 10/15 |
| GE-20260414-8c43a9 | ConcurrentHashMap<ID, CompletableFuture> registry for suspending workflows pending external events | technique | 12/15 |
| GE-20260414-db76e9 | `git worktree remove` fails after merge when worktree was used as subagent CWD | gotcha | 10/15 |
| GE-20260414-f0bfd8 | Dispatch TDD subagents with 'read source first, then write tests' instruction to get targeted assertions | technique | 10/15 |
| GE-20260415-0761e9 | Floating-point boundary check with == speed is fragile — use a smaller arrival threshold | gotcha | 8/15 |
| GE-20260415-1788e5 | fitAddon.fit() is a no-op in headless Playwright — terminal.onResize never fires | gotcha | 12/15 |
| GE-20260415-20f08f | Playwright page.request() does not inherit page.setExtraHTTPHeaders() | gotcha | 11/15 |
| GE-20260415-2af3bb | Assert derived values via the same source as the implementation — not hardcoded magic numbers | technique | 10/15 |
| GE-20260415-5aac89 | PixiJS 8: tile-rectangle top-left uses (VIEWPORT_H - y - 1) * SCALE — not the point formula | gotcha | 10/15 |
| GE-20260415-7ca64f | Truncated hash as SQL primary key with INSERT OR IGNORE silently discards rows on collision | gotcha | 12/15 |
| GE-20260415-84faaf | Git branch naming conflict: can't create a branch whose name is a prefix of an existing branch path | gotcha | 9/15 |
| GE-20260415-8d619d | Bare .gitignore pattern matches all files with that name recursively, including deeply nested ones | gotcha | 10/15 |
| GE-20260415-95b40f | git textconv driver makes binary file diffs human-readable — SQLite databases show as SQL dumps in git diff | technique | 10/15 |
| GE-20260415-d07a2c | FastMCP serializes list tool returns as one TextContent per element — empty list produces zero content items | gotcha | 11/15 |
| GE-20260415-ec4471 | Stacked PRs from a fork: push the base branch to upstream first | technique | 10/15 |
| GE-20260416-41a9cb | PixiJS Graphics loop over full grid size draws invisible off-screen tiles silently | gotcha | 9/15 |
| GE-20260416-5df109 | `podman machine rm` permanently destroys the VM — it is not a stop command | gotcha | 8/15 |
| GE-20260416-a5e990 | `git cherry-pick --continue` applies all remaining queued commits, not just the conflicted one | gotcha | 9/15 |
| GE-20260416-eb035d | GitHub stacked PRs from a fork: base branch must exist on the upstream repo, not the fork | gotcha | 9/15 |
| GE-20260417-29c2e3 | File-naming trick for top-level inline templates: name file after output class, template class differently | technique | 10/15 |
| GE-20260417-3b862c | jar xf without -C extracts to the current working directory, not a temp dir | gotcha | 10/15 |
| GE-20260417-988839 | WorldState.get() returns false for absent keys — open-world semantics | undocumented | 10/15 |
| GE-20260417-a1f3e9 | Maven plugin keepTemplate=true with inline=false writes template class to generated sources | undocumented | 9/15 |
| GE-20260417-a420df | PR base becomes stale when upstream maintainer merges your content as a new PR directly to main | gotcha | 10/15 |
| GE-20260417-a7f7fc | GOAP cheaper plan bypasses intended action when precondition complement is missing | gotcha | 10/15 |
| GE-20260417-c6e3db | GOAP wrong goal key produces empty plan — units idle with no error | gotcha | 11/15 |
| GE-20260417-def63b | Python one-liner to resolve all merge conflicts in a file by uniformly taking one side | technique | 9/15 |
| GE-20260417-f661fd | GOAP action correctness: verify reachability and goal-advancement independently | technique | 12/15 |
| GE-20260417-fdb17f | Create clean branch from target base + cherry-pick only new commits when old branch has accumulated already-merged content | technique | 11/15 |
| GE-20260418-8edb81 | Tamboui TestBackend is in tamboui-core:test-fixtures, not tamboui-tui:test-fixtures | undocumented | 12/15 |
| GE-20260418-b5775c | Playwright Java waitForFunction requires explicit null arg — passing options as second arg silently misbehaves | gotcha | 11/15 |
| GE-20260420-146d7c | sed range deletion /start/,/end/d corrupts XML when the end pattern appears multiple times | gotcha | 8/15 |
| GE-20260420-1ffdff | git rebase with 40+ commits onto diverged upstream cascades into unmanageable conflicts — use fresh branch + diff patch instead | gotcha | 9/15 |
| GE-20260420-374a25 | Dispatch parallel implementation subagents within subagent-driven-development for disjoint tasks | technique | 9/15 |
| GE-20260420-500405 | Inspect nested ZIP/JSON structure with a Python one-liner before writing any typed-language parsing code | technique | 9/15 |
| GE-20260420-5df542 | Split a large single-commit branch into stacked PRs using git diff patches — no interactive rebase needed | technique | 9/15 |
| GE-20260420-89f0c6 | gh issue create does not support --json flag — capture issue number by parsing stdout URL | gotcha | 8/15 |
| GE-20260420-ca3fb3 | str.replace with list[0] silently no-ops when list order changes | gotcha | 9/15 |
| GE-20260420-dc3c2f | Separating observed_at from indexed_at makes time-series backfill free | technique | 11/15 |
| GE-20260420-de730c | git rebase-merge directory persists after session ends mid-rebase — blocks new rebases on any branch | gotcha | 10/15 |
| GE-20260420-e3f2c4 | Claude Code response size limit (~32k) is separate from context window — large plan generation silently kills the session | gotcha | 13/15 |
| GE-20260421-368e34 | Use a terrainReady flag in window.__test instead of threeReady when loadTerrain() is async — prevents Playwright race | technique | 9/15 |
| GE-20260421-49a3ca | tmux #{pane_activity} is blank without an attached client — use #{window_activity}; display-message requires -t before -p | gotcha | 10/15 |
| GE-20260421-5817bb | Superpowers brainstorm server serves static files from the content dir at /files/<filename> — not documented in the skill | undocumented | 8/15 |
| GE-20260421-654530 | GitHub PR mergeable status is asynchronous after force push — stays CONFLICTING for 1+ minutes | gotcha | 9/15 |
| GE-20260421-690e47 | Inject a decide_fn callback to make interactive CLI tools fully unit-testable | technique | 11/15 |
| GE-20260421-954775 | Trace iterative algorithms by hand for 3-4 iterations before coding to catch silent convergence failures | technique | 9/15 |
| GE-20260421-ac2a7b | gh run view --log-failed shows only failing CI step logs — fast alternative to browser navigation | technique | 9/15 |
| GE-20260421-c8fdb8 | sed -i '' silently truncates Java files with generics on macOS | gotcha | 12/15 |
| GE-20260421-d1580e | Passing new Map() per call as a tracking meshMap leaks 3D objects — they are added but can never be removed | gotcha | 10/15 |
| GE-20260421-e580ee | Two-constructor CDI pattern: @Inject for production wiring, package-private for unit tests without Quarkus boot | technique | 12/15 |
| GE-20260421-ef0a4e | Refactoring tests to extend an abstract base class silently removes implementation-specific test methods | gotcha | 9/15 |
| GE-20260421-f8f11c | Squash multi-commit PR with repeated GARDEN.md conflicts into a single clean commit | technique | 10/15 |
| GE-20260422-164498 | Use scene.traverse() + getWorldPosition() in Playwright to catch off-map geometry without visual inspection | technique | 11/15 |
| GE-20260422-273e02 | zsh variable-as-command shorthand fails when the command string contains arguments | gotcha | 8/15 |
| GE-20260422-2afcb2 | Quoted heredoc delimiter prevents variable expansion in bash installer embedded scripts | technique | 10/15 |
| GE-20260422-390ac3 | Substring occurrence count in tests breaks when a new line contains the same substring | gotcha | 9/15 |
| GE-20260422-4407a2 | GitHub 'Closes #N' commit messages don't reliably auto-close issues on direct push to main | gotcha | 9/15 |
| GE-20260422-458078 | Spawn a research agent with targeted academic + standards queries to drive architecture decisions | technique | 9/15 |
| GE-20260422-75b92e | git checkout/rebase on a branch checked out in a worktree fails — use git -C <worktree-path> instead | gotcha | 10/15 |
| GE-20260422-8d2613 | Sentinel-guarded heredoc append for idempotent bash installer blocks | technique | 11/15 |
| GE-20260422-8e9873 | GitHub /retest bot comment produces 'completed skipped' workflow — use gh run rerun --failed instead | gotcha | 9/15 |
| GE-20260422-9d2c28 | Use grep -l across files to identify cross-file method duplication before extracting to shared utility | technique | 9/15 |
| GE-20260422-b3423e | Visually duplicate methods across two files may have silently diverged — extraction reveals hidden differences | gotcha | 12/15 |
| GE-20260422-b45302 | Wrapper script eliminates shell expansion prompts in Claude Code agents without disabling security | technique | 11/15 |
| GE-20260422-c0181c | garden_db_migrate.py leaves an empty GE-20260421-test999.md artifact after migration | gotcha | 8/15 |
| GE-20260422-ceb229 | git rebase --onto silently drops commits already present upstream — prints 'patch contents already upstream' | undocumented | 10/15 |
| GE-20260422-e5e20f | Cascade rebase a chain of dependent PRs onto new base using captured old tips and git rebase --onto | technique | 11/15 |
| GE-20260423-1593b7 | Read a live JS variable from the Playwright page to make Java assertion thresholds profile-aware | technique | 10/15 |
| GE-20260423-522c5a | Design MCP @ToolArg descriptions as LLM classification prompts for typed enumerations | technique | 10/15 |
| GE-20260423-5f606b | git push --force-with-lease rejected after local history rewrite | gotcha | 11/15 |
| GE-20260423-aed486 | git filter-repo silently removes the origin remote on every run | gotcha | 12/15 |
| GE-20260423-af9030 | Describe sprite visuals in plans instead of writing draw code — keeps batched plans under LLM token limits | technique | 10/15 |
| GE-20260423-d40b93 | Playwright scene-object count passes when units are fogged — visual invisibility is not tested | gotcha | 11/15 |
| GE-20260424-12e346 | ocraft 0.4.21 Abilities enum is missing several Zerg and Protoss build/morph constants | undocumented | 9/15 |
| GE-20260424-3f5e60 | GitHub repo transfer API returns 200 immediately but transfer completes asynchronously | gotcha | 8/15 |
| GE-20260424-64118d | gh repo transfer has no --yes flag — use the API directly | gotcha | 8/15 |
| GE-20260424-7955ee | Three.js tile-coord visualizer: negative game-tile z values map outside world bounds and silently disappear | gotcha | 10/15 |
| GE-20260424-918740 | XML comment containing '--' crashes Maven with Non-parseable POM | gotcha | 9/15 |
| GE-20260424-ccdff5 | sed replace of a SNAPSHOT version in a pom corrupts parent version declarations | gotcha | 9/15 |
| GE-20260426-0915b7 | Poll a semantically-meaningful ready signal, not just HTTP 200, for fast-starting services | technique | 10/15 |
| GE-20260426-165fd9 | jq @base64 wraps output at 76 chars — breaks while-read-r line-by-line parsing in bash | gotcha | 12/15 |
| GE-20260426-1a8caf | git stash one-liner to baseline-check if a build failure pre-existed your change | technique | 8/15 |
| GE-20260426-3e6b29 | maven-deploy-plugin retryFailedDeploymentCount retries with zero delay — useless for GitHub Packages first-upload | undocumented | 9/15 |
| GE-20260426-4576d1 | GitHub Pages environment protection custom branch policy silently blocks main after stale branch entry | gotcha | 9/15 |
| GE-20260426-5800d0 | SC2 .SC2Map terrain file t3SyncCliffLevel: binary format and cliff-tier encoding | undocumented | 13/15 |
| GE-20260426-5c059f | Use jq @tsv + IFS=$'\t' read to iterate multi-field JSON objects in bash without base64 | technique | 11/15 |
| GE-20260426-611fdc | SC2 replay GAME_EVENTS unit tags encode tagIndex and tagRecycle as a single integer | undocumented | 12/15 |
| GE-20260426-61854e | Create GitHub org team and grant write access to all repos via gh CLI — no browser needed | technique | 10/15 |
| GE-20260426-6ec343 | Strip Unicode control characters before piping GitHub API JSON to jq | technique | 11/15 |
| GE-20260426-805acb | workflow_dispatch trigger definition is cached — adding it doesn't immediately enable manual dispatch | undocumented | 10/15 |
| GE-20260426-840309 | mvn deploy fails on first SNAPSHOT publish to GitHub Packages — metadata lookup error | gotcha | 13/15 |
| GE-20260426-a91e05 | actions/checkout@v6 with ref: <SHA> fails silently when fetch-depth=1 | gotcha | 12/15 |
| GE-20260426-ad8f5a | Maven multi-module: root parent POM must be deployed to GitHub Packages even when maven.deploy.skip=true — downstream consumers need it | gotcha | 12/15 |
| GE-20260426-c8f5c6 | Jekyll defaults: silently ignored on files without YAML frontmatter | gotcha | 10/15 |
| GE-20260426-d58530 | GitHub Packages silently accepts Maven artifact uploads to non-existent repository paths | gotcha | 12/15 |
| GE-20260427-0460f9 | Unicode box-drawing characters misalign in GitHub code blocks — use pure ASCII | gotcha | 9/15 |
| GE-20260427-39f085 | Python len(line.rstrip()) verifies ASCII diagram column alignment where awk fails | technique | 9/15 |
| GE-20260427-a15a51 | Three.js worldToScreen at y=0 misses raycaster hit for sprites with non-zero Y — causes ~27px click offset in isometric view | gotcha | 10/15 |
| GE-20260427-b5ec7a | git add -A before .gitignore on a new repo commits target/ and binaries permanently | gotcha | 9/15 |
| GE-20260427-b90696 | JavaScript .then() promise chains silently swallow TypeErrors — async/await surfaces them | gotcha | 10/15 |
| GE-20260427-f26db0 | Make window.__test helpers async and use page.evaluate('async () =>') to reliably await full UI pipeline in Playwright — eliminates fragile waitForFunction polling | technique | 11/15 |
| GE-20260428-13d4ff | Maven child POM missing snapshotRepository causes SNAPSHOT deploy to parent's registry (403) | gotcha | 10/15 |
| GE-20260428-1ad5c4 | GitHub Actions fork CI deploys to upstream registry using GITHUB_TOKEN — unconditional mvn deploy fails | gotcha | 10/15 |
| GE-20260428-1cc51a | Parallel agent dispatch with worktree isolation completes independent cross-repo tasks simultaneously | technique | 11/15 |
| GE-20260428-222aa0 | Three-state incremental build (BUILD/TEST/SKIP) from SHA comparison across repos | technique | 12/15 |
| GE-20260428-49333e | Use -DaltDeploymentRepository to publish a fork without adding distributionManagement to the pom | technique | 11/15 |
| GE-20260428-5757e3 | Three.js WebGLRenderer preserveDrawingBuffer:false (default) makes canvas pixel sampling silently return black/transparent | gotcha | 11/15 |
| GE-20260428-74de4d | Visual pixel regression pattern for Three.js/WebGL: start real jar as subprocess, aim camera via window.__test, sample WebGL canvas pixel | technique | 13/15 |
| GE-20260428-7cfeab | Three.js transparent plane with depthTest:true (default) is invisible when rendered below an opaque plane at the same position | gotcha | 11/15 |
| GE-20260428-dc4232 | `gh issue create --label` silently fails with 'could not add label' if label doesn't exist in repo | gotcha | 10/15 |
| GE-20260428-f94886 | setup-java server-id only wires credentials for that exact repository id — different ids in pom get 401 | gotcha | 13/15 |
| GE-20260429-52be19 | Rewrite non-HEAD commit message without interactive rebase using git commit-tree | technique | 10/15 |
| GE-20260429-636ef1 | Cross-repo quality audit via parallel subagents after shipping an abstraction | technique | 9/15 |
| GE-20260429-63a862 | Claude Code subagent test result reports are unreliable — always verify independently | gotcha | 10/15 |
| GE-20260429-7d31f6 | `status` is a read-only variable in bash — silent failure when used as a function parameter | gotcha | 9/15 |
| GE-20260429-c455e1 | Agentic code review: Important findings silently dismissed by controller — user never sees them | gotcha | 10/15 |
| GE-20260429-d915d3 | Subagent-driven development: parallel subagents commit unrelated changes to shared branch | gotcha | 8/15 |
| GE-20260429-ef6bdb | git checkout <hash> -- files + stash for non-destructive pre-existing regression triage | technique | 10/15 |
| GE-20260429-f6905c | GitHub Projects v2 `updateProjectV2Field` silently returns null when updating single-select options on an existing field | undocumented | 11/15 |
| GE-20260430-01cc0c | Empty git commit as clean CI re-trigger | technique | 8/15 |
| GE-20260430-01fecd | Parallel agents with domain-split substitution tables for large-scale consistent project-wide renames | technique | 10/15 |
| GE-20260430-6b668c | Subagent-written code changes not committed leave published artifact stale | gotcha | 11/15 |
| GE-20260430-be991b | git worktree unlock/prune works on ghost worktrees whose paths no longer exist | technique | 10/15 |
| GE-20260501-04667c | GitHub Actions steps.outcome vs steps.conclusion — continue-on-error masks real failures | gotcha | 11/15 |
| GE-20260501-0a33bf | Use a Python regex script to safely insert XML blocks into pom.xml files when the target section may not exist | technique | 8/15 |
| GE-20260501-159207 | GitHub fine-grained PATs cannot delete org-level Maven packages even with delete:packages scope visible | gotcha | 12/15 |
| GE-20260501-1fbdc7 | GitHub Packages Maven: HTTP 400 when deleting the last version — must delete the whole package instead | gotcha | 11/15 |
| GE-20260501-28459b | Rebuilding only the Qhorus runtime Maven module leaves the testing module stale — E2E tests fail silently with timeouts, no compile error | gotcha | 11/15 |
| GE-20260501-3372e9 | Use javap + jar/strings on installed JARs and jandex.idx to diagnose API signature changes and tool registration at the bytecode level | technique | 12/15 |
| GE-20260501-4242d8 | Use github.event_name != 'pull_request' as universal GitHub Actions publish guard | technique | 10/15 |
| GE-20260501-66625a | git commit bundles other sessions' staged files — git add <file> does not limit what gets committed | gotcha | 13/15 |
| GE-20260501-71e164 | `gh api` exit code 4 means authentication failure specifically — not a generic error | undocumented | 9/15 |
| GE-20260501-743ff4 | Maven aggregator -pl flag selects only the top-level module — does not recurse into its submodules | gotcha | 12/15 |
| GE-20260501-7835fe | Use GIT_EDITOR=true to auto-accept commit message during non-interactive git rebase --continue | technique | 9/15 |
| GE-20260501-8320ae | GitHub org secret set with --org defaults to private repos — public repos silently get nothing | gotcha | 13/15 |
| GE-20260501-9e8490 | Playwright 1.52: <option> elements inside <select> are never 'visible' — waitFor() with default state times out even when option is in the DOM | gotcha | 13/15 |
| GE-20260501-bc4553 | Probe delete permission with a nonexistent resource ID — 404 means authorised, 403 means denied | technique | 11/15 |
| GE-20260501-c579bb | Chain CI/CD across repos using repository_dispatch — publish upstream, trigger downstream automatically | technique | 11/15 |
| GE-20260501-c836e1 | GitHub Packages org API returns ALL packages in the org — including external groupIds you don't own | gotcha | 12/15 |
| GE-20260501-d7eb0e | Aggressive pre-commit hook silently absorbs staged files into a concurrent commit | gotcha | 11/15 |
| GE-20260501-d9c2d7 | GITHUB_TOKEN returns 403 on cross-repo repository_dispatch — needs classic PAT | gotcha | 12/15 |
| GE-20260501-e6bf89 | GitHub Actions bash: set -e silently kills script on failed command substitution before error handler runs | gotcha | 13/15 |
| GE-20260501-fc1cc6 | GitHub Actions: workflow_dispatch trigger silently skips steps guarded by github.event_name == 'push' | gotcha | 11/15 |
| GE-20260504-209c28 | git push --all exits 0 even when some branches are rejected | gotcha | 10/15 |
| GE-20260504-ae76f6 | Squash-merged PR silently drops commits pushed after the PR was opened | gotcha | 13/15 |
| GE-20260504-b74000 | Doltgres GDPR Art.17 erasure: row deletion leaves PII in git history | gotcha | 11/15 |
| GE-20260504-ba71a8 | GitHub Actions cache/restore + cache/save as separate v4 actions enables failure-aware state persistence | technique | 10/15 |
| GE-20260504-c0c8dc | IntelliJ MCP session ties to IDE lifecycle — HTTP 404 on IDE restart kills in-flight Claude sessions | gotcha | 11/15 |
| GE-20260504-c51f9c | Disable squash/rebase merges across all org repos in one API loop | technique | 10/15 |
| GE-20260504-cb6206 | Split evaluation dimensions into purpose-specific tables to reveal candidate shape, not just rank | technique | 9/15 |
| GE-20260504-e61c56 | gh repo fork creates <name>-1 when name already exists with no warning | gotcha | 9/15 |
| GE-20260504-f5b84c | Use git filter-repo --invert-paths --prune-empty to remove workspace files from history | technique | 11/15 |
| GE-20260505-14159c | init_garden.py writes unbolded drift counter — validate_garden --dedupe-check regex silently reads 0 | gotcha | 12/15 |
| GE-20260505-2718d5 | Parallel bash tool calls share working directory — drift produces silent wrong-repo operations | gotcha | 10/15 |
| GE-20260505-47c2f0 | Counters incremented inside `while read <<< "$VAR"` are not visible to the parent shell in zsh | gotcha | 9/15 |
| GE-20260505-5601ef | `git reset --soft HEAD~1 && git commit --amend --no-edit` — non-interactive squash preserving message | technique | 10/15 |
| GE-20260505-6e554c | Populate GitHub Projects V2 cross-repo via GraphQL node IDs — `gh project item-add` is unreliable for bulk operations | technique | 13/15 |
| GE-20260505-9325a6 | `gh api graphql` returns GitHub HTML error page when mutation is written as a single compact line | gotcha | 10/15 |
| GE-20260505-953bd7 | Explore full ecosystem dependency graph before adding a cross-repo type dependency | technique | 9/15 |
| GE-20260505-9cf5c8 | git mv fails 'not under version control' for files copied but never git-added | gotcha | 10/15 |
| GE-20260505-adae54 | git add -u <dir> stages tracked deletions and triggers git's rename detection | technique | 10/15 |
| GE-20260505-c7db9d | Tile-centre Bresenham LOS passes but continuous movement at speed<1 crosses wall tiles | gotcha | 11/15 |
| GE-20260505-c93a61 | IntelliJ MCP session expires silently mid-session — tool calls return HTTP 404 | gotcha | 8/15 |
| GE-20260505-cc8247 | `git merge-base --is-ancestor` returns false for a merged PR when GitHub used a merge commit | gotcha | 10/15 |
| GE-20260505-d13335 | `gh project item-add --url` exits 0 with no output on both success and silent failure | gotcha | 12/15 |
| GE-20260505-d434ea | Claude Code doc subagents commit to wrong branch in fork model and make false branch state claims | gotcha | 10/15 |
| GE-20260505-d71db6 | ocraft ImageData.getData() returns byte[] directly — not ByteString | undocumented | 9/15 |
| GE-20260505-db8f1c | `git rebase --onto upstream/main <sha> branch` — drop a specific commit without interactive rebase | technique | 11/15 |
| GE-20260505-df6f1e | Sub-tile LOS sampling for path smoothing: step at 0.8× movement speed | technique | 11/15 |
| GE-20260505-ea8485 | `gh repo list --json isFork` returns `parent: null` for forks — field is unreliable for fork detection | gotcha | 8/15 |
| GE-20260505-ef9683 | PR branch silently carries unrelated commit when cut from local main ahead of upstream | gotcha | 11/15 |
| GE-20260505-f60bab | MCP StdioServerParameters command='python3' spawns wrong interpreter in pyenv/venv — McpError: Connection closed | gotcha | 12/15 |
| GE-20260505-f694a2 | sed inline header patch during cross-repo file copy — avoids copy-then-edit | technique | 8/15 |
| GE-20260506-01e78e | Playwright bounding_box() excludes CSS margins — margin-caused gaps invisible to bbox measurements | gotcha | 10/15 |
| GE-20260506-25d851 | Jekyll --incremental does not rebuild when layouts or includes change — only content files trigger rebuild | gotcha | 10/15 |
| GE-20260506-3096d9 | rustkyll serve does not support --incremental flag despite build supporting it | undocumented | 8/15 |
| GE-20260506-934502 | Two-pass Liquid sort for stable multi-key ordering: sort secondary first, then primary | technique | 10/15 |
| GE-20260508-a30558 | git rm -r silently leaves untracked files — only tracked files are staged for removal | gotcha | 10/15 |
| GE-20260510-cf4b9d | mvn -Dtest=ClassName -am fails on upstream modules that have no matching tests | gotcha | 11/15 |
| GE-20260511-044e40 | git rebase: `reword` silently becomes `pick` in non-interactive sessions | gotcha | 13/15 |
| GE-20260511-1b4fbc | git `squash` without GIT_EDITOR concatenates both commit messages and uses the first as subject | undocumented | 11/15 |
| GE-20260511-3495de | ide_find_class MCP tool returns kind:CLASS for interfaces — use get_symbol_info to confirm | gotcha | 9/15 |
| GE-20260511-3986e6 | `&&`-chained grep commands silently stop when any grep finds nothing (exit 1) | gotcha | 9/15 |
| GE-20260511-4e76ab | cc-praxis workspace hook false-negative — checks wrong CLAUDE.md for ## Session Start | gotcha | 9/15 |
| GE-20260511-88aede | IntelliJ build_project catches test-source compilation errors that Maven misreports as main-source failures | technique | 11/15 |
| GE-20260511-9c3c13 | Use `-F /tmp/msg.txt` not `-m "..."` for exec amends in non-interactive rebase — Unicode-safe and shell-escape-free | technique | 11/15 |
| GE-20260511-d8a359 | Check branch relationships in both directions — single-direction `git log A ^B` is ambiguous | technique | 12/15 |
| GE-20260511-db8f50 | git-squash on a fork+upstream repo silently operates on the stale fork, not the authoritative remote | gotcha | 9/15 |
| GE-20260512-0acffb | mvn validate verifies Maven reactor structure after directory renames without triggering compilation or IntelliJ cache | technique | 9/15 |
| GE-20260512-0dc5df | macOS sed -i '' silently empties a file when the working tree file is already empty | gotcha | 11/15 |
| GE-20260512-40d282 | IntelliJ build_project returns stale errors after Maven module directory renames until Maven is reimported | gotcha | 10/15 |
| GE-20260512-7f4aa4 | Use javap -verbose to inspect CDI/JPA annotations on dependency JAR classes without source access | technique | 9/15 |
| GE-20260512-8c282a | IntelliJ Move Package refactoring corrupts @Inject field declarations — merges annotation with next field's type name | gotcha | 12/15 |
| GE-20260512-a28ecc | Maven relative paths resolve to wrong worktree when shell cwd changes — use absolute paths | gotcha | 10/15 |
| GE-20260512-aa3873 | Orphaned git submodule entry without .gitmodules causes git rm -r to fail with 'could not lookup name' | gotcha | 10/15 |
| GE-20260512-deda31 | Use Python str.replace() over sed -i '' for safe multi-file text replacement on macOS | technique | 9/15 |
| GE-20260512-f3a464 | IntelliJ MCP ide_refactor_rename cannot do Move Package — only handles same-level renames | undocumented | 11/15 |
| GE-20260513-01e602 | Use 'git show <commit>:path > target' to recover file content from any point in git history without checkout | technique | 10/15 |
| GE-20260513-176ca1 | git mv fails with 'No such file or directory' when target directory doesn't exist — partially stages the deletion, data loss on follow-up git rm | gotcha | 10/15 |
| GE-20260513-3f8e53 | ide_find_references on an interface method confirms zero polymorphic callers — safe to remove | technique | 10/15 |
| GE-20260513-af85fa | publish-blog skill reads from docs/_posts/ but workspace blog entries live in blog/ — paths don't match | gotcha | 8/15 |
| GE-20260515-1f6274 | `mcp__intellij__search_file` requires `q` parameter — not `globPattern` like `find_files_by_glob` | gotcha | 9/15 |
| GE-20260516-42a11c | Git stash pop conflict markers inside a Java file cause 'cannot find symbol' for classes in the same package | gotcha | 11/15 |
| GE-20260516-4e5919 | Discovery test as permanent protocol constant coverage instrument | technique | 11/15 |
| GE-20260516-c6d441 | macOS sed -i '' silently wipes file when replacement pattern has no match | gotcha | 11/15 |
| GE-20260516-fba7b6 | git -C <path> is required in Claude Bash tool calls — cd state does not persist between calls | technique | 11/15 |
| GE-20260517-1ad615 | macOS keychain has GitHub credentials but git ignores them without credential.helper configured | gotcha | 10/15 |
| GE-20260517-3dddfa | Hortora garden pre-commit hook blocks all commits when untracked GE-*.md files exist | gotcha | 12/15 |
| GE-20260517-62b9db | Empty HTML <article> element causes html.parser to repeat surrounding content on re-serialisation | gotcha | 11/15 |
| GE-20260517-97d306 | shell mv + git add <newdir>/ leaves original tracked files as unstaged deletions | gotcha | 11/15 |
| GE-20260517-9d8cdf | Epic skill routes to close workflow only when on the epic branch — orphaned .meta on main has no close path | gotcha | 11/15 |
| GE-20260517-fc6be7 | JOURNAL.md plain prose is silently skipped at epic close — only §Section anchors are merged into DESIGN.md | gotcha | 12/15 |
| GE-20260521-fe44c0 | work-end skill silently targets the wrong repos when invoked from a different workspace session | gotcha | 10/15 |
| GE-20260521-d8d53f | Audit a stale issue table with a gh jq loop — O(N) issue state checks in one command | technique | 8/15 |
| GE-20260521-df2a10 | Python YAML frontmatter str.split('---') breaks when '---' appears in a quoted value | gotcha | 11/15 |
| GE-20260521-9bef0c | git rebase -i rejects pick on two-parent merge commits with 'invalid line' | gotcha | 10/15 |
| GE-20260521-753c20 | --rebase-merges squash conflicts on shared files when merge replays see squash-modified state | gotcha | 9/15 |
| GE-20260521-517bda | git rebase -i onto a backup/pre-squash branch immediately conflicts — backup is a sibling, not an ancestor | gotcha | 11/15 |
| GE-20260521-1d5032 | git rebase -i todo: 'pick' does not accept merge commits — use 'merge -C' or 'drop' | gotcha | 8/15 |
| GE-20260521-f4c128 | gh repo create defaults to SSH remote — fails silently on machines without SSH keys | gotcha | 9/15 |
| GE-20260522-ed1b72 | Protocol files written by cross-repo sessions accumulate silently as untracked | gotcha | 11/15 |
| GE-20260522-fee40e | Audit closed status of all branches without checkout using git show <branch>:path | technique | 10/15 |
| GE-20260522-cf54ad | `git branch --merged` silently misses squash-rebased branches — use `git log main --grep` to verify content | gotcha | 11/15 |
| GE-20260522-e062ba | Reordering commits in `git rebase -i` todo causes intermediate tree divergence — only final HEAD diff is authoritative | gotcha | 9/15 |
| GE-20260522-7159b4 | git log --oneline in pre-push hooks silently breaks ^-anchored grep patterns — SHA prefix defeats the anchor | gotcha | 11/15 |
| GE-20260522-5b1589 | git rebase -i with 'drop' on a merge commit exits 0 silently — rebase never runs | gotcha | 11/15 |
| GE-20260522-b341ae | GitHub transparently redirects git push after repo transfer — old origin URL still works | undocumented | 9/15 |
| GE-20260522-d6a1c9 | IntelliJ has three separate config files that must all be updated when a project repo is physically relocated | gotcha | 10/15 |
| GE-20260522-f8c1c3 | Workflow state dotfiles invisible to bare ls — design/.meta appears missing | gotcha | 8/15 |
| GE-20260522-76dc5b | Blog entries added to workspace main after branch creation are invisible from the epic branch | gotcha | 10/15 |
| GE-20260522-543863 | git checkout -b confirms success but repo silently reverts to main later in the same session | gotcha | 12/15 |
| GE-20260522-7c6ec7 | Bulk sed rename on markdown files garbles headers with parenthesized values | gotcha | 8/15 |
| GE-20260522-0d3a0d | git squash working branch shows stale commit range when main updated concurrently by another session | gotcha | 11/15 |
| GE-20260522-409183 | GIT_SEQUENCE_EDITOR rebase todo fails silently on SHA typo — generate from git log, not by hand | gotcha | 11/15 |
| GE-20260522-b9a6d4 | git push --force-with-lease always rejects on a freshly-created GitHub fork | gotcha | 10/15 |
| GE-20260523-5b3204 | git rebase -i: including a 'drop' for a merge commit in a custom todo causes BUG: sequencer.c unexpected todo_command | gotcha | 10/15 |
| GE-20260523-1b6250 | Build-order 'optionally' annotation does not register a cross-repo dep in the impact-analysis table | technique | 10/15 |
| GE-20260524-4bc41a | git filter-repo re-run fails with EOF when reading a line — delete .git/filter-repo/already_ran first | gotcha | 8/15 |
| GE-20260521-1d5032 | git rebase -i todo: 'pick' does not accept merge commits — use 'merge -C' or 'drop' | gotcha | 8/15 |
| GE-20260524-9ef9fa | GitHub Actions bash: missing associative map key returns empty string silently | gotcha | 9/15 |
| GE-20260524-e0aabf | Incremental CI: module missing from state-save step always rebuilds on next run | gotcha | 9/15 |
| GE-20260524-7de5c2 | git rebase -i exec commands cannot span multiple lines — parser treats each line as a separate command | gotcha | 9/15 |
| GE-20260524-2920b6 | SVG orient=auto marker path must point right (+x direction) not in the arrow's visual direction | gotcha | 8/15 |
| GE-20260524-2920b6 | SVG orient=auto marker path must point right (+x direction) not in the arrow's visual direction | gotcha | 8/15 |
| GE-20260524-1f0045 | git push <remote> <branch> from non-main branch silently pushes local <branch>, not current branch | gotcha | 10/15 |
| GE-20260524-c66b05 | Tutorial layer dependency labels can silently point at the wrong milestone | gotcha | 9/15 |
| GE-20260524-bc8f10 | git commit --amend without --allow-empty silently skips empty commits | gotcha | 13/15 |
| GE-20260524-ce0ad3 | git diff --name-only main..branch counts main's newer files as missing from old branches | gotcha | 9/15 |
| GE-20260524-8ba4ce | Piping Playwright output through `head -N` hangs the test process indefinitely | gotcha | 10/15 |
| GE-20260524-4c1400 | Verify browser-side JavaScript fixes in plain Node.js using diagnostic token data — no app launch needed | technique | 11/15 |
| GE-20260525-8e5b29 | git log branch ^main returns commits that are already on main when branch pointer is stale post-rebase | gotcha | 11/15 |
| GE-20260525-06327c | Setting core.hooksPath before committing the hook causes the hook to block its own installation commit | gotcha | 10/15 |
| GE-20260525-c0b5a4 | Write bulk git operations to /tmp/script.py to avoid shell permission-prompt triggers in Claude Code | technique | 10/15 |
| GE-20260525-db848c | Claude Code plugin hooks/hooks.json supports ${CLAUDE_PLUGIN_ROOT} for portable hook script paths | undocumented | 10/15 |
| GE-20260525-2833e9 | GitHub Actions dispatch chain does not mirror the dependency graph — always verify from workflow files | gotcha | 10/15 |
| GE-20260525-5cf881 | OpenClaw pluggable context engine — kind:context-engine delegates full context assembly to a plugin | undocumented | 10/15 |
| GE-20260525-a91e15 | OpenClaw /hooks/agent deliver:webhook — POSTs finished agent result to arbitrary HTTP URL | undocumented | 11/15 |
| GE-20260525-2833e9 | GitHub Actions dispatch chain does not mirror the dependency graph — always verify from workflow files | gotcha | 10/15 |
| GE-20260525-5cf881 | OpenClaw pluggable context engine — kind:context-engine delegates full context assembly to a plugin | undocumented | 10/15 |
| GE-20260525-a91e15 | OpenClaw /hooks/agent deliver:webhook — POSTs finished agent result to arbitrary HTTP URL | undocumented | 11/15 |
| GE-20260525-cc8321 | Pre-push hook that enforces /git-squash blocks the squash's own delivery push — requires --no-verify | gotcha | 9/15 |
| GE-20260526-4ac862 | Use branch switch to auto-remove branch-only tracked files without manual deletion | technique | 8/15 |
| GE-20260526-8b0676 | IntelliJ ide_diagnostics batch mode reports 100+ phantom errors when file is not open in editor | gotcha | 10/15 |
| GE-20260526-8c7f5f | mcp__intellij and mcp__intellij-index are separate MCP namespaces with different resolution capabilities | undocumented | 9/15 |
| GE-20260526-254c2c | Bash for loops with git commands inside eval fail with 'command not found: git' | gotcha | 9/15 |
| GE-20260526-27301b | OpenClaw WhatsApp uses Baileys (personal tier) not Meta Cloud API (business tier) | undocumented | 10/15 |
| GE-20260527-b00814 | git stash pop exits 1 after rebase modifies a stashed file — stash is preserved, not lost | gotcha | 11/15 |
| GE-20260527-e0f70d | Use exec git commit --amend in rebase todo to set a custom squash message in-place | technique | 10/15 |
| GE-20260528-99941f | "Vertical slice" as a delivery planning term collides with Vertical Slice Architecture (VSA) | gotcha | 11/15 |
| GE-20260528-de4fc4 | GitHub PR shows DIRTY/CONFLICTING with clean diff when base branch was pushed moments before feature branch | gotcha | 12/15 |
| GE-20260529-182916 | project-init fast-path grep silently misses bold-markdown formatted CLAUDE.md entries | gotcha | 8/15 |
| GE-20260529-5a82f1 | git rebase -i with partial plan silently drops branch commits beyond the listed range | gotcha | 14/15 |
| GE-20260529-4518ac | Mermaid sequence diagrams silently break on semicolons, em dashes, Unicode arrows, and curly braces | gotcha | 12/15 |
| GE-20260521-eaa1e1 | git rebase $BRANCH while on main replays main's commits onto the branch tip, not the other way | gotcha | 10/15 |
| GE-20260529-774b14 | Claude Code Agent dispatched without isolation:worktree can still create its own worktree internally | gotcha | 8/15 |
| GE-20260529-9727bb | OpenClaw before_prompt_build hook only exists in TypeScript Plugin SDK — Python App SDK has no hook registration | gotcha | 11/15 |
| GE-20260529-66bf53 | OpenClaw allowConversationAccess:true missing — before_prompt_build handler registered but never fires | gotcha | 11/15 |
| GE-20260529-71742a | OpenClaw plugin hooks registered in start() silently fail — registration must be synchronous in register() | gotcha | 9/15 |
| GE-20260529-ef1d8c | Bound a per-session cursor Map by keying on agentId only, storing sessionKey alongside | technique | 10/15 |
| GE-20260529-22b91b | Use Date.parse() === 0 to detect Java Instant.EPOCH across Jackson precision variants | technique | 8/15 |
| GE-20260530-9a5474 | gh auth token returns OAuth token lacking read:packages — Maven GitHub Packages silently fails | gotcha | 11/15 |
| GE-20260511-044e40 | git rebase: `reword` silently becomes `pick` in non-interactive sessions | gotcha | 13/15 |
| GE-20260530-e14065 | U+061C (Arabic Letter Mark) is a BiDi control character but sits outside the C0/C1 ranges — standard control-char filters miss it | undocumented | 13/15 |
| GE-20260422-ceb229 | git rebase --onto silently drops commits already present upstream — prints 'patch contents already upstream' | undocumented | 10/15 |
| GE-20260530-939013 | claude-skill sync-local --all does not delete removed skills from ~/.claude/skills/ | gotcha | 10/15 |
| GE-20260530-319607 | Python balanced-paren parser for mass Java method signature migration — handles multi-line calls where sed and regex fail | technique | 9/15 |
| GE-0166 | Dispatch parallel agents for exhaustive cross-codebase comparison | gotcha | 13/15 |
| GE-20260531-2f51fd | Git pre-push hook asymmetric: empty stamp commits blocked on existing-upstream branches, silently pass on new-to-remote branches | gotcha | 11/15 |
| GE-20260531-68222f | Use 'exec git commit --amend -F file' in git rebase -i todo to set commit messages non-interactively after fixup groups | technique | 9/15 |
| GE-20260531-b7c259 | Three.js samplePixel() returns stale pixel after camera repositioning — renderer.render() required before readback | gotcha | 12/15 |
| GE-20260531-050543 | macOS sed backreference substitution silently produces literal \1 when captured group contains quotes or parentheses | gotcha | 8/15 |
| GE-20260531-de42ae | AI agent auto-commit: use a per-turn flag, not a per-tool-call stack | technique | 9/15 |
| GE-20260531-efe09b | OpenClaw before_tool_call event payload includes toolName, agentId, sessionKey, toolCallId, params | undocumented | 9/15 |
| GE-20260531-c7f95a | git checkout 2>/dev/null in a loop silently continues on the wrong branch | gotcha | 10/15 |
| GE-20260601-8c9e4b | Stamp a git branch locked in a linked worktree using commit-tree + update-ref | technique | 10/15 |
| GE-20260601-350be3 | GitHub PR CONFLICTING/DIRTY when fork main diverged from upstream — no file conflicts | gotcha | 10/15 |
| GE-20260601-2e31ae | Use a shell script as GIT_SEQUENCE_EDITOR to write git rebase todo non-interactively when heredoc patterns are blocked | technique | 8/15 |
| GE-20260601-265cdc | IntelliJ background compilation silently installs fresh Maven SNAPSHOT JARs mid-session, causing unexpected binary incompatibilities | gotcha | 11/15 |
| GE-20260601-5a71f1 | update-claude-md silently skips modular routing when document_discovery.py is absent | gotcha | 11/15 |
| GE-20260601-53763c | gh run view --log-failed truncated by verbose framework logging — surefire XML is the reliable alternative | gotcha | 10/15 |
| GE-20260601-ad3154 | Parse JVM class bytecode constant pool with Python to extract string constants from a JAR without source | technique | 9/15 |
| GE-20260601-607fc9 | Pre-push hook that always blocks — not candidate-based | gotcha | 9/15 |
| GE-20260601-3fe99d | Java 'cannot find symbol' names the class FQCN — not which artifact is missing it | gotcha | 8/15 |
| GE-20260601-60efe8 | gh workflow run — manually trigger a repo's CI without a dummy commit | technique | 8/15 |
| GE-20260602-9c056b | Mode-first generation is the anti-slop fix — wrong mode is the root cause, banned words are a symptom | technique | 15/15 |
| GE-20260602-cd71e3 | Structural prescription locks documentation mode — narrative instruction alone causes prose drift | technique | 14/15 |
| GE-20260602-258bf9 | Label is the fact, body is the reasoning — resolves human scannability vs LLM precision tension simultaneously | technique | 14/15 |
| GE-20260602-1fb07b | Enumerate atomic facts before content migration — makes loss detectable, not just possible | technique | 13/15 |
| GE-20260602-73b303 | Superpowers brainstorming skill hardcodes docs/superpowers/specs/ — CLAUDE.md routing override has no effect without explicit instruction | gotcha | 9/15 |
| GE-20260602-fd2a31 | git rebase on backup/pre-squash-* base silently fails — commits already applied | gotcha | 9/15 |
| GE-20260529-182916 | project-init fast-path gives false negatives for two common workspace layouts | gotcha | 9/15 |
| GE-20260602-7e604f | Advisory references in LLM-facing specs are silently skipped — only explicit file-list gates enforce loading | technique | 13/15 |
| GE-20260603-ba54b8 | git rebase silently skips commits already in target — warns 'previously applied' but doesn't say if it's safe | gotcha | 11/15 |
| GE-20260521-cb1eea | git diff A...B (three-dot) shows branch's changes since divergence — not what's missing from main | gotcha | 10/15 |
| GE-20260603-fde412 | claude-code-sdk AsyncSpec.claudePath(String) sets the claude binary path — undocumented on the builder | undocumented | 9/15 |
| GE-20260603-ed7a17 | git update-ref moves a local branch to any ref without checking it out | technique | 9/15 |
| GE-20260603-f257ab | In a fork+upstream push workflow, squash must run before the fork push — not between the two pushes | gotcha | 9/15 |
| GE-20260522-cf54ad | `git branch --merged` silently misses squash-rebased branches — use `git log main --grep` to verify content | gotcha | 11/15 |
| GE-20260603-3b267a | mcp__intellij-index__ide_search_text uses `query` parameter, not `q` | gotcha | 11/15 |
| GE-20260603-1a45aa | mcp__intellij-index__ide_find_references requires file, line, AND column — omitting column errors | gotcha | 10/15 |
| GE-20260603-a4e92f | mcp__intellij-index__ide_read_file rejects Maven repo JAR paths even in the format the tool itself returns | gotcha | 12/15 |
| GE-20260603-cab7b9 | Parallel agents with mandatory IntelliJ MCP tools perform semantically-grounded codebase audits that grep cannot | technique | 12/15 |
| GE-20260603-7808c8 | ide_find_class with scope project_and_libraries navigates into Maven repo JARs and triggers on-demand decompilation | technique | 11/15 |
| GE-20260520-be8d9e | git filter-repo --force on a non-fresh clone rewrites all SHAs, breaking origin/branch..HEAD range | gotcha | 12/15 |
| GE-20260604-7e0560 | git rebase aborts with 'untracked working tree files would be overwritten' when a replayed commit would create a file that exists untracked | gotcha | 10/15 |
| GE-20260529-5a82f1 | git rebase -i with partial plan silently drops branch commits beyond the listed range | gotcha | 14/15 |
| GE-20260604-60e350 | Brief/Reference mode applied globally to a README strips load-bearing explanatory prose | gotcha | 11/15 |
| GE-20260604-037c42 | gh repo fork fails with HTTP 403 on empty repositories — push first commit before forking | gotcha | 10/15 |
| GE-20260604-4899e0 | Section-to-mode map prevents global mode application in multi-mode documents | technique | 10/15 |
| GE-20260602-fd2a31 | git rebase on backup/pre-squash-* base silently fails — commits already applied | gotcha | 9/15 |
| GE-20260604-eae751 | Linearise a merge commit by cherry-picking post-merge commits onto the feature branch tip — zero conflicts guaranteed when trees are identical | technique | 12/15 |
| GE-20260604-3aed8c | GitHub repo transfer leaves old remote URL silently redirecting — git push succeeds with a notice, not an error | gotcha | 11/15 |
| GE-20260604-55a371 | git rebase fails with hundreds of 'skipped previously applied' warnings after filter-repo prunes a commit from the branch base | gotcha | 11/15 |
| GE-20260605-d89e57 | Direct edits to ~/.claude/skills/<hortora-skill>/SKILL.md are overwritten on next Hortora soredium sync | gotcha | 10/15 |
| GE-20260605-1f6896 | work-end cherry-pick conflicts when session-wrap already committed branch artifacts to main | gotcha | 12/15 |
| GE-20260605-f11f8f | git rm silently succeeds on empty directories — rm -rf required | gotcha | 8/15 |
| GE-20260605-28eb88 | gh repo edit --visibility requires --accept-visibility-change-consequences flag | gotcha | 9/15 |
| GE-20260605-51b347 | pytest string assertions on SKILL.md files match frontmatter description, not routing logic; markdown bold markers break substring matching | gotcha | 8/15 |
| GE-20260606-7a29fb | REST Assured GPath `$.findAll {}` returns null (not []) when no elements match | gotcha | 10/15 |
| GE-20260607-321429 | Declaring a migration complete while the old destination still exists causes silent continued writes | gotcha | 10/15 |
| GE-20260601-2e31ae | Use GIT_SEQUENCE_EDITOR with a pre-written todo file to run git rebase non-interactively | technique | 8/15 |
| GE-20260520-7fb7a8 | Claude Code Edit replace_all corrupts variable definition when pattern appears in both definition and call sites | gotcha | 10/15 |
| GE-20260607-536227 | Manually written git rebase todo file with a wrong full-SHA character produces a cryptic 'cannot parse' error | gotcha | 9/15 |
| GE-20260522-409183 | GIT_SEQUENCE_EDITOR rebase todo fails silently on SHA typo — generate from git log, not by hand | gotcha | 11/15 |
| GE-20260608-cff231 | LLM tool JSON parameter converts \u0001 to invisible SOH byte — text tools cannot match it | gotcha | 12/15 |
| GE-20260609-3bb404 | Python regex \s* matches \n — table row parser merges separator row with next data row across newlines | gotcha | 9/15 |
| GE-20260609-9184e2 | git ls-tree shows ALL files in a branch including inherited from base — causes false conflicts when checking branch-unique content | gotcha | 9/15 |
| GE-20260603-7808c8 | ide_find_class with scope project_and_libraries navigates into Maven repo JARs and triggers on-demand decompilation | technique | 11/15 |
| GE-20260609-496817 | SOH byte (\u0001) in string constants is invisible to file Read tools — verify with binary inspection | gotcha | 12/15 |
| GE-20260610-414ec2 | IntelliJ MCP (intellij-index) requires .idea directory at project_path — monorepo subdirectories may need explicit targeting | gotcha | 9/15 |
| GE-20260501-c579bb | Chain CI/CD across repos using repository_dispatch — publish upstream, trigger downstream automatically | technique | 11/15 |
| GE-20260610-170b45 | git rebase stalls with 'previous cherry-pick is now empty' when rebasing onto a branch that already has squashed content | gotcha | 10/15 |
| GE-20260610-7b4ff5 | Use Python zipfile + javap to inspect SNAPSHOT jar API signatures when source is unavailable | technique | 9/15 |
| GE-20260612-56fb3d | Parameterized discriminated union tree for staged type resolution | technique | 11/15 |
| GE-20260529-182916 | project-init fast-path gives false negatives for three bold-markdown and workspace layout scenarios | gotcha | 9/15 |
| GE-20260614-1d2ccc | Node.js stdout block-buffers in detached Docker containers — logs invisible without TTY | gotcha | 12/15 |
| GE-20260614-bdce28 | Docker --internal network flag OOMKills Node.js containers in Podman applehv VM | gotcha | 12/15 |
| GE-20260614-328420 | OpenClaw /v1/chat/completions requires model='openclaw', not the upstream provider model ID | undocumented | 11/15 |
| GE-20260614-8c0371 | OpenClaw POST /api/sessions/main/messages does not exist — widely cited but returns 404 | undocumented | 13/15 |
| GE-20260614-052a39 | git cherry-pick --no-commit produces conflicts when multiple commits touch the same file — use reset --soft instead | gotcha | 9/15 |
| GE-20260615-9560b9 | Mandatory scope scan after rebase — git diff --name-only catches unrelated files before push | technique | 11/15 |
| GE-20260615-ffff65 | Published SNAPSHOT in GitHub Packages diverges from locally-installed SNAPSHOT — CI and local compile against different APIs | gotcha | 10/15 |
| GE-20260601-60efe8 | gh workflow run — manually trigger a repo's CI without a dummy commit | technique | 8/15 |
| GE-20260615-9560b9 | Mandatory scope scan after rebase — git diff --name-only catches unrelated files before push | technique | 11/15 |
| GE-20260615-9560b9 | Full pre-push PR QA — scope scan + deletion review catches unrelated inclusions and accidental removals | technique | 11/15 |
| GE-20260616-fa89ff | GitHub Actions repository_dispatch headSha is the upstream canonical HEAD, not the fork HEAD | gotcha | 10/15 |
| GE-20260616-06385b | git log --all --diff-filter=A finds where a file was first added, across every branch | technique | 10/15 |
| GE-20260616-90a867 | Scan Java class bytecode in a JAR for annotation presence using Python zipfile + constant-pool string search | technique | 10/15 |
| GE-20260601-8c9e4b | Stamp a git branch locked in a linked worktree using commit-tree + update-ref | technique | 10/15 |
| GE-20260617-f3ea4e | Claude self-judges factual fidelity at 1.88–2.13 on its own enriched renders; independent judge (Qwen 8B) scores same renders 5.00 | gotcha | 14/15 |
| GE-20260616-fa89ff | Fork model CI blind spots — org repo state is independent of your fork | gotcha | 10/15 |
| GE-20260617-cbe0f1 | IntelliJ ide_move_file MCP updates some references as FQN instead of adding imports | gotcha | 9/15 |
| GE-20260618-a4032c | Local files show the fix; CI fails with old code — fix commit only on feature branch, not merged to main | gotcha | 9/15 |
| GE-20260618-5e2828 | GIT_SEQUENCE_EDITOR cp command breaks silently on paths with spaces — quote the todo file path | gotcha | 10/15 |
| GE-20260619-31e6e4 | GitHub Packages Maven registry does not follow repo name redirects | gotcha | 11/15 |
| GE-20260619-103d3c | GitHub Packages Maven wildcard URL resolves across all org repos — one repository entry covers the entire org | undocumented | 11/15 |
| GE-20260619-839671 | Inline vendored source as CI fix for local-only forks — avoids GitHub repo + publish pipeline setup | technique | 10/15 |
| GE-20260620-29841a | GitHub Actions setup-java server-password is an env var name — every Maven step needs GITHUB_TOKEN | gotcha | 11/15 |
| GE-20260621-8c93d7 | git stash pop conflicts on HANDOFF.md when workspace branch and main have diverged | gotcha | 8/15 |
| GE-20260623-e02ce2 | GitHub issue body outlives the fix — use stateReason to distinguish completed vs deferred | technique | 10/15 |
| GE-20260623-aeda6f | CRLF test fixture files silently normalized by git — tests pass without the fix | gotcha | 10/15 |
| GE-20260623-d4c4f3 | lsof -d cwd -Fn returns all file descriptors on macOS, not just the CWD | gotcha | 10/15 |
| GE-20260623-95e1e6 | Map running process PID to last-activity time via conversation file mtimes in ~/.claude/projects/ | technique | 9/15 |
| GE-20260623-5cc402 | Podman VM on macOS shows 14GB in Activity Monitor (VSZ) — actual physical RAM is ~1.2GB | gotcha | 9/15 |
| GE-20260623-673dc8 | IntelliJ MCP returns empty indexes when project_path has .idea but Maven root is in a subdirectory | gotcha | 10/15 |
| GE-20260623-b460d4 | ide_refactor_rename on an import statement renames the class globally, not the import | gotcha | 10/15 |
| GE-20260625-6b49f5 | IntelliJ MCP ide_read_file with qualifiedName reads dependency source directly from Maven JARs | technique | 10/15 |
| GE-20260627-054768 | gh repo fork fails with HTTP 403 on empty GitHub repos — misleading permissions error | gotcha | 8/15 |
| GE-20260627-907be8 | GitHub Packages Maven wildcard URL silently fails to resolve artifacts from private repos | gotcha | 11/15 |
| GE-20260627-9661a2 | GitHub Packages Maven visibility is repo-inherited — no API to change it independently | undocumented | 8/15 |
| GE-20260609-496817 | SOH byte (\u0001) in string constants is invisible to file Read tools — verify with binary inspection | gotcha | 12/15 |
| GE-20260629-7fdee3 | Empty GitHub repos cannot be forked — gh repo fork returns 403 | gotcha | 9/15 |
| GE-20260629-3fa09c | git pull --rebase after rejected push silently drops commits when remote has overlapping changes | gotcha | 12/15 |
| GE-20260629-ba6ff8 | Cross-repo subagent inherits stale branch from another session's working tree | gotcha | 11/15 |
| GE-20260630-4ea132 | Sonnet subagents hallucinate sealed type variant names when writing documentation | gotcha | 11/15 |
| GE-20260701-f1c67f | IntelliJ MCP Index Plugin Returns Empty Results for TypeScript in Yarn Workspace Monorepos | gotcha | 9/15 |
| GE-20260701-30e901 | IntelliJ ide_move_file in workspace mode places files in wrong Maven module — nearest package match, not intended module | gotcha | 9/15 |
| GE-20260702-7c79fe | IntelliJ MCP ide_find_class Returns Phantom Entries from Stale Workspace Index | gotcha | 9/15 |
| GE-20260702-74d065 | ide_open_workspace for Cross-Repo Pattern Scanning Across 20+ Maven Repos | technique | 8/15 |
| GE-20260702-fc769a | Workspace repos use separate wsp-casehub-* GitHub repos — renaming the project fork breaks workspace remote | gotcha | 9/15 |
| GE-20260703-e32c1d | Claude Code MCP rejects type url — must use type sse with quarkus-mcp-server-http | gotcha | 9/15 |
| GE-20260704-99b8b0 | macOS /var/folders has two directory levels — single-glob rm silently matches nothing | gotcha | 8/15 |
| GE-20260705-e15dde | IntelliJ ide_refactor_rename corrupts @Inject annotations when field declarations have whitespace alignment padding | gotcha | 11/15 |
| GE-20260705-e8fa3c | IntelliJ MCP ide_refactor_rename with relatedRenamingStrategy propagates renames into unrelated class name substrings | gotcha | 11/15 |
| GE-20260705-381056 | sync-local deploys skills without verifying source is committed — uncommitted work is invisible and at risk | gotcha | 12/15 |
| GE-20260706-1fc043 | IntelliJ MCP ide_read_file with qualifiedName reads decompiled dependency bytecode | technique | 9/15 |
| GE-20260706-3cdc77 | ide_refactor_rename on a constructor parameter can rename the enclosing class when position is ambiguous | gotcha | 12/15 |
| GE-20260706-146e14 | Retrieval benchmark DOMAIN_ABSENCE diagnosis is usually wrong — verify with grep before assuming corpus gaps | gotcha | 11/15 |
| GE-20260706-915505 | Surefire forked JVM hangs on GitHub Packages 401 — use mvn -o for offline test runs | gotcha | 8/15 |
| GE-20260706-5a5d0c | GitHub Packages REST API silently truncates org package listing — no pagination indicator | gotcha | 12/15 |
| GE-20260707-a48ac6 | GitHub Packages version API updated_at reflects creation date, not latest SNAPSHOT upload — leads to wrong stale-artifact diagnosis | gotcha | 11/15 |
| GE-20260707-802a18 | GitHub Packages SNAPSHOT version updated_at is creation date, not last upload — misleads artifact staleness diagnosis | gotcha | 10/15 |
| GE-20260707-a48ac6 | GitHub Packages version API updated_at reflects creation date, not latest SNAPSHOT upload — leads to wrong stale-artifact diagnosis | gotcha | 11/15 |
| GE-20260707-93a328 | ide_search_text Uses Word Index — Multi-Word Queries Silently Return Zero Results | gotcha | 8/15 |
| GE-20260708-787b25 | IntelliJ MCP ide_move_file silently times out on cross-project moves | gotcha | 9/15 |
| GE-20260709-1d659b | Stale processes on a port serve wrong content — check Server response header before debugging the app | gotcha | 8/15 |
| GE-20260709-0dd4e2 | IntelliJ shows only External Libraries for TypeScript project opened via MCP — missing .iml/modules.xml | gotcha | 9/15 |
| GE-20260709-19a59a | Excluding unscored entries from retrieval precision silently inflates precision for noisier methods | gotcha | 12/15 |
| GE-20260710-0b8c2a | ide_edit_member fails on top-level record declarations without class parameter | gotcha | 9/15 |
| GE-20260710-0b8c2a | ide_edit_member with member=ClassName destroys file content — records and regular classes | gotcha | 9/15 |
| GE-20260711-40e102 | Bulk Java method signature migration: paren-depth-aware comma counter for 700+ call sites | technique | 9/15 |
| GE-20260711-190f40 | ide_edit_member cannot find top-level exported TypeScript functions — returns member_not_found | gotcha | 9/15 |
| GE-20260712-1a696a | IntelliJ Index MCP ide_replace_text_in_file duplicates entire file content | gotcha | 11/15 |
| GE-20260712-f68752 | IntelliJ MCP ide_optimize_imports does not add missing imports — only removes unused ones | gotcha | 8/15 |
| GE-20260712-b28cb0 | fabric8 CRUD mock server delivers Watch events on resource create/update/delete | technique | 8/15 |
| GE-20260712-44faae | IntelliJ ide_move_file bulk moves leave stale intra-package imports between co-moved classes | gotcha | 11/15 |
| GE-20260712-1a82c4 | ide_edit_member with member=className silently truncates Java interface/class files | gotcha | 13/15 |
| GE-20260712-4a8a3c | Java record field reorder with all-String types compiles silently with wrong positional arguments | gotcha | 12/15 |
| GE-20260712-70d60c | JetBrains Index MCP ide_edit_member with member=ClassName replaces entire class, not constructor | gotcha | 9/15 |
| GE-20260712-cc5b6c | ROADMAP.md workspace artifact — cross-repo phased delivery with foundation priority signals | convention | 8/15 |
| GE-20260713-8ea659 | Cross-repo commit silently regresses prior session's deliberate exception handling design | gotcha | 11/15 |
| GE-20260713-905e2e | IntelliJ MCP ide_create_file writes to VFS only — file does not exist on disk for Maven | gotcha | 10/15 |
| GE-20260713-905e2e | IntelliJ MCP ide_create_file writes to VFS only — file does not exist on disk for Maven | gotcha | 10/15 |
| GE-20260713-cfba6d | IntelliJ MCP structural editing tools silently reject Python — deadlocks with Edit hooks | gotcha | 11/15 |
| GE-20260713-2d1cad | ide_replace_member duplicates method signature when content includes annotations | gotcha | 9/15 |
| GE-20260713-2cfaaf | IntelliJ MCP Write Tools Can Time Out Yet Still Apply — Retry Causes Duplicate Content | gotcha | 12/15 |
| GE-20260713-db0a2c | IntelliJ MCP edit tools hang indefinitely during dumb/indexing mode — ide_replace_text_in_file may silently succeed | gotcha | 12/15 |
| GE-20260712-f68752 | IntelliJ MCP ide_optimize_imports does not add missing imports — only removes unused ones | gotcha | 13/15 |
| GE-20260713-2cfaaf | IntelliJ MCP Write Tools Can Time Out Yet Still Apply — Retry Causes Duplicate Content | gotcha | 12/15 |
| GE-20260714-2b8973 | ctx.py WORKSPACE/PROJECT naming inverts relative to CLAUDE.md in two-repo casehub projects | gotcha | 12/15 |
| GE-20260714-4ba57a | GitHub Packages npm private visibility returns 403 — looks like auth but is a visibility setting | gotcha | 12/15 |
| GE-20260714-00dfb0 | Yarn 4 npm publish ignores .yarnrc.yml npmScopes registry — defaults to yarnpkg.com | undocumented | 9/15 |
| GE-20260714-f54d2b | Conditional vitest aliases with existsSync for sibling repo resolution | technique | 8/15 |
| GE-20260712-f68752 | IntelliJ MCP ide_optimize_imports does not add missing imports — only removes unused ones | gotcha | 13/15 |
| GE-20260717-34ba5f | IntelliJ MCP lifecycle manager silently closes idle workspaces — ide_edit_member returns project_not_found | gotcha | 10/15 |
| GE-20260717-b31a92 | Claude Code Edit tool silently converts ASCII quotes to Unicode smart quotes in JS/TS files | gotcha | 11/15 |
| GE-20260717-074283 | GitHub Packages 422 on Maven SNAPSHOT deploy — ghost package from failed prior run blocks re-deploy | gotcha | 9/15 |
| GE-20260719-152534 | IntelliJ MCP structural edit tools (ide_edit_member, ide_replace_member, ide_insert_member) only support Java and Kotlin | gotcha | 9/15 |
| GE-20260719-6b534f | CLAUDE.md git remote labels can silently disagree with actual git config | gotcha | 10/15 |
| GE-20260719-8c18fa | SC2 strategy classification has structured external sources — TacticCraft, Spawning Tool, STARDATA, Liquipedia taxonomy | undocumented | 10/15 |
| GE-20260719-ded0f1 | IntelliJ MCP ide_replace_text_in_file hangs indefinitely on large replacement text (~2KB+) | gotcha | 13/15 |
| GE-20260719-2152c0 | IntelliJ MCP ide_replace_text_in_file matches and replaces ALL occurrences across the file by default | gotcha | 12/15 |
| GE-20260720-95f762 | Commits added to a branch after squash-to-main are silently orphaned by branch-closed stamp | gotcha | 11/15 |
| GE-20260720-3573ac | Git worktree with yarn workspaces: workspace symlinks resolve to main repo, not worktree — TypeScript sees stale dist | gotcha | 12/15 |
| GE-20260721-4c9cdb | git diff two-dot vs merge-base — inflated branch triage results | gotcha | 10/15 |
| GE-20260721-94263a | Squash-merge rewrites the SHA that branch-closed stamps point to | gotcha | 11/15 |
| GE-20260721-8e75bc | Merge-base content audit — line-level verification that branch changes landed on main | technique | 10/15 |
| GE-20260722-447c98 | IntelliJ MCP ide_create_file times out on freshly-opened git worktree projects during indexing | gotcha | 9/15 |
| GE-20260723-79f7b1 | IntelliJ MCP ide_refactor_rename targets wrong PSI element in TypeScript — renames adjacent symbol instead of intended target | gotcha | 8/15 |
| GE-20260723-30060e | IntelliJ MCP edits from parallel subagents silently fail to flush to disk | gotcha | 11/15 |
| GE-20260724-c35265 | IntelliJ MCP ide_refactor_safe_delete by line number targets wrong member after prior deletion in same file | gotcha | 9/15 |
| GE-20260725-cae3ad | Query/document expansion harms strong retrievers — don't expand when your baseline is already good | technique | 13/15 |
| GE-20260713-905e2e | IntelliJ MCP ide_create_file writes to VFS only — file does not exist on disk for Maven | gotcha | 10/15 |
| GE-20260725-9f2e4b | Structured warnings as LLM fallback signal when extracting mechanical scripts from LLM workflows | technique | 10/15 |
| GE-20260726-756909 | IntelliJ MCP ide_replace_text_in_file interprets \n as literal newlines in replacement strings | gotcha | 8/15 |
| GE-20260727-30c2a6 | Design review subagent before wiring catches structural bugs in new type systems | technique | 9/15 |
| GE-20260728-f0c9ec | Replace LLM skill routing with deterministic scripts when state detection is mechanical | technique | 13/15 |
| GE-20260729-201b0b | Tests that validate wrong assumptions pass forever — fixture shape must match production, not code | gotcha | 10/15 |
| GE-20260729-5c56d9 | Yarn 4 enforces immutable installs in CI even without --immutable flag | gotcha | 10/15 |
| GE-20260730-37faf4 | git worktree shared refs block checkout — git clone --shared as zero-cost alternative | technique | 13/15 |
| GE-20260730-e942d8 | macOS /tmp → /private/tmp symlink causes path lookup failures in SQLite | gotcha | 11/15 |
| GE-20260731-4d0718 | Compound silent failure — three independent error-handling shortcuts compose into silent data loss | gotcha | 12/15 |
| GE-20260731-ab5ec4 | .mvn/maven.config with custom maven.repo.local in git worktrees causes misleading 401 errors from GitHub Packages | gotcha | 9/15 |
| GE-20260731-e74510 | IntelliJ MCP ide_create_file and ide_edit_member target project_path, not session CWD — git worktree files land in wrong repo | gotcha | 10/15 |
| GE-20260731-e74510 | IntelliJ MCP ide_create_file and ide_edit_member target project_path, not session CWD — git worktree files land in wrong repo | gotcha | 10/15 |
| GE-20260731-6e7df6 | IntelliJ MCP ide_create_file doubles module prefix in multi-module Maven workspaces | gotcha | 9/15 |
| GE-20260801-8f01dd | shutil.move leaves ghost directories when a process has CWD anchored inside | gotcha | 12/15 |
| GE-20260801-dfadc9 | iterdir() with is_dir skip silently drops files in subdirectories | gotcha | 11/15 |
| GE-20260801-836d85 | Post-push verification with git cat-file catches silent promotion failures | technique | 9/15 |
| GE-20260801-e482fc | Separate skill sections create LLM bypass paths — merge mandatory gates into one section | gotcha | 10/15 |
| GE-20260801-2ad082 | @safe decorator silently swallows signature mismatches when installed lib copy diverges from source | gotcha | 11/15 |
| GE-20260802-f3b24b | Slot workspace promotion has three independent silent-skip bugs that produce identical symptoms | gotcha | 12/15 |
| GE-20260802-a3c094 | source-dir parameter lets git-based functions work across independent repos via filesystem copy | technique | 9/15 |
| GE-20260802-1d6cc3 | IntelliJ ide_optimize_imports silently skips newly created classes in unsynced worktrees | gotcha | 9/15 |
| GE-20260802-d370aa | Bash dirname resolves to symlink container, not target — use os.path.realpath for PYTHONPATH through symlinks | gotcha | 8/15 |
| GE-20260803-43adf7 | Git pre-push hook failure produces identical error message to GitHub auth failure — misdiagnosis trap | gotcha | 10/15 |
| GE-20260803-04c08f | epic_manager.status() safe_exit reports true mid-batch when a prior batch completed | gotcha | 10/15 |
| GE-20260803-24339b | jina-embeddings-v2-base-code 8192 context window causes 30-50x CPU inference slowdown | gotcha | 9/15 |
| GE-20260803-027005 | Batched ML model benchmarks with partial JSON saves to survive process timeouts | technique | 8/15 |
| GE-20260803-cc61b5 | IntelliJ MCP ide_open_project requires project_path from an already-open project as JSON-RPC context | gotcha | 8/15 |
| GE-20260803-756b3d | Yarn portal-resolved packages need manual dist copy — portal copies source not build output | gotcha | 8/15 |
| GE-20260803-a1674d | yaml npm Document.deleteIn() silently succeeds on non-existent paths | undocumented | 8/15 |
| GE-20260803-166db7 | ide_replace_member creates duplicate method signatures — use ide_edit_member for full declaration replacement | gotcha | 9/15 |
| GE-20260803-d58949 | Recover lost file content from Claude Code session JSONL transcripts by parsing Write tool calls | technique | 11/15 |
| GE-20260521-b6a1a7 | git merge --ff-only brings branch-only workflow markers (.meta, EPIC-CLOSED.md) to main | gotcha | 10/15 |
| GE-20260803-0c6c56 | IntelliJ MCP ide_change_signature fails silently on Java record constructors | gotcha | 9/15 |
| GE-20260803-30dcbb | ide_create_file doubles module path when project_path targets a Maven submodule | gotcha | 9/15 |
| GE-20260803-c93d62 | ide_change_signature threads new parameters through private call chains automatically | technique | 8/15 |
| GE-20260803-263c2c | Explicit state machine replaces multi-signal inference for lifecycle detection | technique | 10/15 |
| GE-20260803-293dd2 | Three-phase transition protocol for state machines that switch branches | technique | 9/15 |
| GE-20260804-2e5ca2 | Manual Qdrant reindex via REST API — bypass engine MCP when client can't connect | technique | 9/15 |
| GE-20260804-f694b3 | tmux new-session -c sets default-path but shell inherits parent process CWD | gotcha | 9/15 |
| GE-20260804-961272 | capture-pane without -e strips ANSI — replayed terminal display garbles | gotcha | 10/15 |
| GE-20260804-2cd3da | Split-model evaluation isolates judge bias from framework effectiveness | technique | 11/15 |
| GE-20260804-5e2650 | Qdrant scroll API filter with wrong key/match nesting silently returns 0 results | gotcha | 13/15 |
| GE-20260804-d5c610 | DBSCAN clustering on pre-computed cosine distance matrices in Java without external libraries | technique | 9/15 |
| GE-20260804-d6d68f | Qdrant scroll API with_vector accepts array of named vector names for selective fetch | undocumented | 8/15 |
| GE-20260804-09f3da | Workspace symlink pointing at wrong repo causes silent cross-repo context contamination | gotcha | 11/15 |
| GE-20260804-3521be | Claude Code sets process title to version string — breaks tmux pane_current_command detection | gotcha | 8/15 |
| GE-20260804-1b28f5 | pipe-pane + forceRedraw replaces capture-pane for TUI terminal proxying | technique | 10/15 |
| GE-20260804-d652bc | pkill -f with broad JVM patterns kills unintended Quarkus services sharing the same invocation | gotcha | 9/15 |
| GE-20260529-182916 | project-init fast-path gives false negatives for four bold-markdown, workspace layout, and CWD scenarios | gotcha | 9/15 |
| GE-20260805-533d77 | Design review subagents (claude -p) cannot access parent session MCP connections — reviews stall on IntelliJ-dependent code navigation | gotcha | 9/15 |
| GE-20260805-834e72 | Trace actual event flow through code to determine where new logic belongs — don't reason from architecture diagrams | technique | 9/15 |
| GE-20260805-1afb83 | IntelliJ ide_edit_member reformats entire method body on replacement | gotcha | 10/15 |
| GE-20260805-ffef3b | Maven 3.9.x .mvn/maven.config mangles -s/--settings path — prepends basedir with space separator | gotcha | 12/15 |
| GE-20260805-177cfa | Maven slot clones have their own .m2 — rebuilt SNAPSHOTs to ~/.m2 don't update the slot | gotcha | 12/15 |
| GE-20260805-1644d6 | Maven -nsu not -o for slot builds — offline fails on uncached plugins | technique | 9/15 |
| GE-20260806-ed860d | IntelliJ MCP ide_replace_text_in_file silently edits wrong clone when project_path points to main repo instead of slot | gotcha | 10/15 |
| GE-20260806-0c1c81 | Extract pure functions from UI components for TDD — test logic independently, test wiring via component | technique | 9/15 |
| GE-20260806-409764 | Raggable MCP — small tool surface with model-as-discovery for extensible control planes | technique | 11/15 |
| GE-20260806-a9d2fd | Maven .mvn/maven.config -s path breaks when cwd differs from project root | gotcha | 9/15 |
| GE-20260806-0edab1 | Claude Code PreToolUse hook categorically blocks lifecycle file edits — no per-issue override | gotcha | 9/15 |
| GE-20260806-c91577 | ClosureState priority ordering — worst state wins via max(), not min() | convention | 9/15 |
| GE-20260806-e9d1c2 | ide_optimize_imports removes valid wildcard imports in slot-cloned projects (IntelliJ language level '5') | gotcha | 10/15 |
| GE-20260806-60d8be | gitignore trailing-slash pattern silently fails to ignore symlinks to directories | gotcha | 12/15 |
| GE-20260806-f1e2c9 | git clone --shared silently drops gitignored build dependencies | gotcha | 11/15 |
| GE-20260522-543863 | git checkout -b confirms success but repo silently reverts to main later in the same session | gotcha | 12/15 |
| GE-20260808-769eef | Two-stage garden-wide vector clustering avoids O(n²) by clustering centroids first | technique | 9/15 |
| GE-20260808-3a0b09 | Tag synonym detection via vector similarity of entry sets without NLP | technique | 9/15 |
| GE-20260808-5713b7 | IntelliJ MCP ide_open_project does not link Maven — semantic tools return empty results | gotcha | 9/15 |
| GE-20260809-056ccb | File-system cursors with absolute paths break cross-machine distribution — delta detection re-processes entire corpus | gotcha | 10/15 |
| GE-20260809-903561 | GitHub Release 'latest' tag overwrite race — concurrent workflow runs mix artifacts from different builds | gotcha | 9/15 |
| GE-20260809-96d41c | .gitignore trailing-slash patterns silently skip symlinks | gotcha | 13/15 |
| GE-20260809-c952b1 | Guest/host framework bridging — run one framework's driver inside another's handler SPI | technique | 12/15 |
| GE-20260810-06aee1 | Decorating immutable Java records by reconstructing with all components | technique | 8/15 |
| GE-20260810-d93e91 | re.DOTALL with .*? crosses markdown section boundaries even with non-greedy matching | gotcha | 9/15 |
| GE-20260810-c45190 | Ordered dimensional reviews produce richer findings via cascading context | technique | 10/15 |
| GE-20260810-cc9129 | Decision review dispatches as a lifecycle MODE not a dimensional TYPE in design-review | convention | 8/15 |
| GE-20260810-47908e | Broad text replacement on closing-paren patterns hits unrelated method calls | gotcha | 8/15 |
| GE-20260810-71deb5 | Claude Code Write tool silently loses content when linter reverts file between write and verification | gotcha | 9/15 |
| GE-20260810-3fc4fe | Lifecycle self-transition pattern for observability-only events | technique | 8/15 |
| GE-20260810-8f1daa | work-slot cross-org workspace wiring fails silently for repos from different families | gotcha | 8/15 |
| GE-20260810-2bf7bc | Engine/backend split for third-party UI library integration | architectural | 9/15 |
| GE-20260810-829129 | Git rebase silently drops child branch commits after parent branch is squash-merged to main | gotcha | 12/15 |
| GE-20260810-a60036 | Gitignore trailing-slash patterns don't match symlinks to directories | gotcha | 9/15 |
| GE-20260810-99bf75 | Slot .m2 repo goes stale after rebase on origin/main — new dependencies not found | gotcha | 8/15 |
| GE-0137 | `git push` to a non-bare repo is rejected when the target branch is checked out | gotcha | 12/15 |
| GE-20260803-756b3d | Yarn portal-resolved packages need manual dist copy — portal copies source not build output | gotcha | 8/15 |
| GE-20260811-8d569b | git <rev>:<path> resolves from repo root even with -C <subdir> | gotcha | 13/15 |
| GE-20260811-90a15b | git ls-tree silently filters output by CWD prefix — cat-file does not | gotcha | 11/15 |
| GE-20260811-054ced | plan_manager.detect() hardcodes design/.plan path — slot-root .plan files invisible | gotcha | 10/15 |
| GE-20260811-7e119c | Slot .plan cross-repo issue numbers resolved against parent repo instead of epic child repos | gotcha | 10/15 |
| GE-20260813-f7d73e | merge-slot readiness gate requires .phase-a-complete marker that work-end never writes — slot landing cascade failure | gotcha | 11/15 |
| GE-20260813-687333 | Path-to-name encoding silently fails when input is relative — produces different encoding for same location | gotcha | 11/15 |
| GE-20260813-556494 | Authoritative reads with best-effort writes guarantees stale state — both paths must match | technique | 11/15 |
| GE-20260814-099511 | Slot .m2 isolation causes stale SNAPSHOT resolution — mvn install on host is invisible to slot | gotcha | 13/15 |
| GE-20260814-e76eca | Maven resolves timestamped remote SNAPSHOT over local mvn install — cached remote jar takes precedence | gotcha | 10/15 |
| GE-20260814-6b054e | Validation errors as schema reinjection — self-healing for hierarchical MCP models | technique | 12/15 |
| GE-20260814-d1b5dc | MCP tool selection accuracy degrades at ~20-30 tools — hierarchical model as scaling pattern | undocumented | 10/15 |
| GE-20260806-f1e2c9 | git clone --shared silently drops gitignored directories — breaks build deps and symlink automation | gotcha | 11/15 |
| GE-20260814-70c81b | plan_manager.advance() has no idempotency guard — second call advances two issues | gotcha | 10/15 |
| GE-20260814-772b91 | plan_manager.flatten_leaves() returns dataclass copies — mutations don't propagate to tree | gotcha | 9/15 |
| GE-20260815-10ed52 | Sandbox-first architecture validation — prove in isolation before migrating | technique | 12/15 |
| GE-20260816-642755 | Edit replace_all with prefix-matching strings replaces inside longer identifiers | gotcha | 8/15 |
| GE-20260816-8b9589 | Workspace symlink pointing to project repo subdirectory causes commits to land in wrong repo | gotcha | 11/15 |
| GE-20260816-2dddda | ctx.py topology.resolve() fails at slot root — slot directories are not git repos | gotcha | 9/15 |
| GE-20260816-bb680a | slot_manager add_repo() silently skips configure_slot_remotes() on project clone | gotcha | 10/15 |
| GE-20260816-396927 | Bypass missing CLI dispatch and lifecycle hooks by calling plan_manager/slot_manager functions via python3 -c | technique | 8/15 |
| GE-20260816-315875 | slot_manager.py add-repo subcommand not wired in CLI despite full implementation existing | undocumented | 8/15 |
| GE-20260817-50d796 | Nested git repos cause git -C child/ to resolve to parent — file paths become unreachable | gotcha | 10/15 |
| GE-20260817-649902 | Lifecycle .meta → .plan migration leaves phantom tracked files causing persistent dirty-tree failures | gotcha | 9/15 |
| GE-20260817-0ea5d5 | Maven .mvn/maven.config --settings relative path resolves from -f target, not repo root | gotcha | 8/15 |
| GE-20260818-f384e4 | Automated git rebase's clean-tree prerequisite silently destroys concurrent session's uncommitted work | gotcha | 10/15 |
| GE-20260818-c61c29 | topicSource adapter — bridging pages-push topic protocol to pages-data DataSource interface | technique | 9/15 |
| GE-20260818-33e72c | ARIA build validation ratchet — static analysis for web component accessibility compliance | technique | 9/15 |
| GE-20260818-71c639 | IntelliJ MCP ide_replace_text_in_file plain-text mode reports success on multi-line search but does not modify the file | gotcha | 10/15 |
| GE-20260818-77a06d | git commit --amend targets wrong branch when a script silently switches HEAD before the amend | gotcha | 9/15 |
| GE-20260818-5973e2 | IntelliJ MCP ide_open_project works for new repos; ide_open_workspace fails with multiple projects open | undocumented | 8/15 |
| GE-20260818-702f53 | Stale local Maven jar after adding classes to an upstream module — downstream compilation fails | gotcha | 8/15 |
| GE-20260818-6546f0 | Build DagNode dependency edges from GOAP precondition/effect graph via effectToNodeId map | technique | 10/15 |
| GE-20260819-e4a72a | Bulk Java record migration via compile-error-driven ide_replace_text_in_file | technique | 9/15 |
| GE-20260819-5af956 | Maven local repo isolation breaks cross-build SNAPSHOT resolution | gotcha | 9/15 |
| GE-20260819-8f1dde | JSONL vs JSON for append-heavy persistence — eliminates concurrent write races | technique | 10/15 |
| GE-20260819-35aac5 | LLM-generated detail text breaks dedup — use stable location anchors | gotcha | 11/15 |
| GE-20260819-55bffe | Per-boundary verification and per-close forcing functions are different scopes | gotcha | 9/15 |
| GE-20260819-bec581 | Design-review lifecycle points as fillable slots for different execution models | technique | 9/15 |
| GE-20260819-c06848 | Dual-maintenance anti-pattern: two apps composing same shared components diverge silently | gotcha | 10/15 |
| GE-20260820-433248 | Use IntelliJ ide_diagnostics per-file to verify compilation when Maven can't build the full module | technique | 9/15 |
| GE-20260820-19b08c | Parent-first .git check resolves nested child repos to wrong parent | gotcha | 11/15 |
| GE-20260820-be630e | git format-patch --relative extracts subdirectory-scoped commits for replay into standalone repos | technique | 9/15 |
| GE-20260820-807538 | Workspace clones named by git remote URL stem avoid work- prefix collisions | convention | 8/15 |
| GE-20260820-8b6bd3 | Google Drive virus-scan confirmation bypass with &confirm=t for programmatic large file downloads | technique | 9/15 |
| GE-20260820-a5469a | Maven install in worktree/slot with .mvn/maven.config targets isolated .m2 — consuming projects don't see updated SNAPSHOT | gotcha | 11/15 |
| GE-20260820-49b388 | git clone --shared alternates break silently when source repo directory is moved | gotcha | 10/15 |
| GE-20260821-17fb09 | IntelliJ MCP ide_insert_member does not auto-add missing imports even with reformat=true | gotcha | 9/15 |
| GE-20260821-04e9e3 | git stash -u captures IntelliJ MCP tool edits — unstaged disk writes are indistinguishable from prior session changes | gotcha | 11/15 |
| GE-20260821-ef71ba | IntelliJ MCP ide_structural_search_replace for bulk API migration — short class name required for replace pattern | technique | 10/15 |
| GE-20260821-8383e6 | Claude CLI --max-budget-usd silently kills subprocesses mid-output — exit code 1, $0.00 cost, no stderr | gotcha | 11/15 |
| GE-20260821-7509e8 | ide_edit_member with member=className replaces the entire class body, not just the declaration | gotcha | 11/15 |
| GE-20260821-2b783c | Maven reads .mvn/ config from CWD, not from -f target directory | gotcha | 8/15 |
| GE-20260821-ebba3b | work-end can stamp a branch closed and close a GitHub issue without merging code to main | gotcha | 12/15 |
| GE-20260821-e9c59e | Query hortora worklog.db to audit slot lifecycle state — more reliable than branch stamps or issue state | technique | 9/15 |
| GE-20260822-e3e28d | Slot .m2 as a deliberate workaround — use stale cache to unblock compilation when an unrelated module drifts | technique | 9/15 |
| GE-20260822-abd492 | ide_edit_member destroys class when member name matches class name | gotcha | 11/15 |
| GE-20260823-b3c657 | IntelliJ MCP ide_replace_text_in_file treats \n as literal text, not newline | gotcha | 9/15 |
| GE-20260823-68f909 | Untracked .plan files on workspace main survive branch switches and block work-start with stale state | gotcha | 8/15 |
| GE-20260824-c09677 | Stateless re-entrant script as coroutine pattern for Claude Code — Python drives, LLM assists | technique | 12/15 |
| GE-20260825-2cc3e8 | Orchestrator stubs pass sequence tests — tests verify action order but not script invocations | gotcha | 12/15 |
| GE-20260825-0eb28c | Continuation spec references prior spec's decisions — avoids patching reviewed documents | technique | 9/15 |
| GE-20260825-4c2efb | lifecycle.py commit-transition expects evidence as single JSON argument | undocumented | 8/15 |
| GE-20260825-1ca259 | Evidence-based reconciliation checks mechanical steps only — judgment steps are not independently verifiable | convention | 8/15 |
| GE-20260825-8d52f0 | Delegation-first refactoring for large structural type extractions | technique | 8/15 |
| GE-20260825-f0a9f2 | IntelliJ MCP workspace with 11+ Maven modules causes persistent tool timeouts | undocumented | 9/15 |
| GE-20260825-4fdd5b | Python set iteration order breaks state tracking when multiple transitions fire atomically | gotcha | 12/15 |
| GE-20260825-a3468e | sync-local deploys skill files to all sessions before backing scripts reach main | gotcha | 10/15 |
| GE-20260826-4410e5 | SQLite FK constraint silently blocks record deletion when except-pass swallows IntegrityError | gotcha | 10/15 |
| GE-20260826-2a58fa | CLAUDE_CODE_CHILD_SESSION inherited by terminal app silently kills transcript saving | gotcha | 12/15 |
| GE-20260826-cbcebc | IntelliJ MCP ide_replace_text_in_file treats \n as literal two characters, not newline | gotcha | 8/15 |
| GE-20260826-bb23d3 | Orchestrator skip_step parameter accepts any step name — bypasses inversion of control | gotcha | 12/15 |
| GE-20260826-d26944 | LLM can force-complete mechanical steps via step_done — advances lifecycle past failures | gotcha | 13/15 |
| GE-20260826-f95e6b | last_yielded tracking enforces inversion of control in yield-based orchestrators | technique | 10/15 |
| GE-20260827-a41dce | ide_replace_text_in_file edits IntelliJ document buffer not disk — git rebase commits stale conflict markers | gotcha | 10/15 |
| GE-20260827-b928ab | Per-repo judgment steps return empty dict causing silent orchestrator deadlock | gotcha | 12/15 |
| GE-20260827-b5cd7d | sync-main rebases already-pushed fork commits, rewriting SHAs and orphaning branches | gotcha | 11/15 |
| GE-20260827-84598e | Postcondition verification on state machine judgment steps — verify artifacts not claims | technique | 12/15 |
| GE-20260827-2f2d4f | Lazy handler loading in skill files prevents LLM shortcutting to concrete actions | technique | 13/15 |
| GE-20260827-22594f | Hook-based enforcement of orchestrator completion — the LLM cannot skip what a hook blocks | technique | 11/15 |
| GE-20260827-c8adba | LLMs read full SKILL.md upfront and latch onto concrete handlers, skipping abstract control flow | undocumented | 12/15 |
| GE-20260827-5a54de | IntelliJ MCP ide_replace_member silently decodes HTML entities in content parameter | gotcha | 9/15 |
| GE-20260827-2220a2 | Streaming ASR needs silence padding before finalResult to flush decoder chunk buffer | technique | 9/15 |
| GE-20260828-07529b | SC2 replay tracker events use 2x coordinate scale vs game events | undocumented | 12/15 |
| GE-20260831-437590 | GIT_SEQUENCE_EDITOR for programmatic interactive rebase commit dropping | technique | 9/15 |
| GE-20260831-251f7d | Cherry-pick between repos sharing bare ancestry produces identical SHAs when histories haven't diverged | gotcha | 9/15 |
| GE-20260903-8b7e26 | Inline regex parsers silently drop items on format evolution — causing false positives in downstream checks | gotcha | 12/15 |
| GE-20260903-8608a6 | Track unparsed lines as a format-evolution signal in structured text parsers | technique | 9/15 |
| GE-20260904-7d2da5 | Kokoro multi-lang v1.1 is Chinese-specialized despite the version number — v1.0 is the English model | gotcha | 9/15 |
| GE-20260904-ebed3c | sherpa-onnx Kokoro v1.0 requires kokoro-lexicon field — NULL crashes the TTS engine | gotcha | 8/15 |
| GE-20260905-ca5783 | IntelliJ structural search/replace for bulk Java record constructor migration | technique | 9/15 |
| GE-20260905-33a3ef | ide_move_file cross-module extraction strips consumer imports — split-package Maven dependency not auto-wired | gotcha | 9/15 |
| GE-20260907-81361f | ide_edit_member with member=ClassName replaces entire class, not just the constructor | gotcha | 10/15 |
| GE-20260907-46c0ed | IntelliJ MCP edits target the IDE's open project, not the shell CWD or slot clone | gotcha | 8/15 |
| GE-20260525-cc8321 | Pre-push hook that enforces /git-squash blocks the squash's own delivery push — requires --no-verify | gotcha | 9/15 |
| GE-20260907-ba00ac | Tests silently pollute production SQLite DB when connect() defaults to a fixed path — env var + autouse fixture prevents it | technique | 8/15 |
| GE-20260909-bb550e | IntelliJ MCP ide_create_file writes to main repo clone when slot directory shares project name | gotcha | 12/15 |
| GE-20260910-4498ea | Scelight ID_UNIT_POSITIONS tracker event has no typed interface — flat Integer[] with delta-encoded triplets | undocumented | 10/15 |
| GE-20260911-fe606c | Sticky-until-contradicted: retract cached state only when the location is re-observed without the entity | technique | 8/15 |
| GE-20260913-f2c4cf | DTW significance testing requires circular shift surrogates — random permutation destroys autocorrelation | technique | 12/15 |
| GE-20260914-e3cb03 | Profile data over prose directives for LLM cognitive state injection | technique | 12/15 |
| GE-20260914-22a1c0 | Stateful orchestrators: mechanical steps need auto-skip, not user escalation — treating all failures identically creates unresolvable dead ends | technique | 9/15 |
| GE-20260915-258f3b | Proving WebSocket connection stability via second heartbeat count | technique | 9/15 |
| GE-20260915-2b5e80 | Comparative cognitive data needs perception-level translation — raw metrics are not self-contained data | technique | 12/15 |
| GE-20260914-e3cb03 | Profile data over prose directives for LLM cognitive state injection | technique | 12/15 |
| GE-20260918-73e964 | Maven BOM-within-BOM: explicit dependency overrides in a parent BOM don't propagate when the parent is itself imported | gotcha | 10/15 |
| GE-20260919-3f610d | Numeric values for LLM reasoning, qualitative labels for LLM embodiment — same data, different presentation by consumption mode | technique | 11/15 |
| GE-20260921-b6cf8e | IntelliJ MCP ide_replace_text_in_file with DOTALL (?s) regex silently eats across Java method boundaries | gotcha | 10/15 |
| GE-20260921-f1139b | Additive eviction scoring outperforms multiplicative for heterogeneous-cost resource caches | technique | 11/15 |
| GE-20260922-0ef292 | Slot-local .m2 cache shadows global Maven repository — SNAPSHOT plugins resolve stale artifacts silently | gotcha | 10/15 |
| GE-20260923-e7ccdc | Progressive resolution for cognitive knowledge graphs — LOD applied to goal/intention tracking | technique | 10/15 |
| GE-20260923-3afc13 | Binary fog-of-war masking for spatial ML features — continuous scaling produces nonsensical positions | technique | 12/15 |
| GE-20260923-1d03d4 | ide_replace_text_in_file substring corruption — blanket replacement matches within longer identifiers | gotcha | 9/15 |
| GE-20260927-c61fa5 | Blizzard SC2 API ladder replays use stripped .backup MPQ format — SC2 returns MissingReplay without PySC2 run_configs | gotcha | 12/15 |
| GE-20260927-57b782 | SC2 record_replay restores tracker events in stripped Blizzard API replays — requires Docker + Linux headless + PySC2 | technique | 13/15 |
| GE-20260928-1bbdb9 | IntelliJ MCP ide_move_file creates copy instead of move in multi-module Maven projects — source file persists on disk | gotcha | 10/15 |
| GE-20260928-bba8b1 | Paired state probes with control — isolating LLM behavioral emergence from random variation | technique | 10/15 |
| GE-20260929-d722ce | Concurrent git add/commit in a shared repo from parallel processes causes index.lock failures | gotcha | 9/15 |
| GE-20260929-d783cc | Kahn's algorithm BFS levels are natural concurrent execution layers — stop discarding them | technique | 10/15 |
| GE-20260929-f51b43 | Cross-repo Java migration requires ordered-prefix package replacement and two-pass import fixing | technique | 8/15 |
| GE-20260930-b8ebec | YAML mapping multiple keys eliminates wrapper ceremony in DSL design — sibling keys replace container keywords | technique | 10/15 |
| GE-20261001-5fb8a1 | IntelliJ MCP search index empty for TypeScript projects despite successful file structure queries | gotcha | 9/15 |
| GE-20261001-4ffac0 | IntelliJ MCP ide_move_file resolves ambiguous module paths to wrong project in multi-project workspace | gotcha | 10/15 |
| GE-20261002-6253d2 | LLM character voice: style-directive beats prescribed catchphrases for regional archetypes | technique | 9/15 |
| GE-20261004-d738a8 | Single-instance temporal filter recovers signals masked by aggregate correlation noise | technique | 10/15 |
| GE-20261005-06a70d | Version-delta offset normalizes catalog-indexed dispatch across schema versions | technique | 10/15 |
| GE-20261006-b571d2 | Greedy bigram compound term detection via the normalizer itself | technique | 9/15 |
| GE-20261006-0d6e98 | IntelliJ MCP ide_replace_text_in_file reports success but doesn't flush to disk — build tools see stale content | gotcha | 10/15 |
| GE-20261006-d4303a | JQ uses 'or' keyword not '||' for logical OR — || is the pipe-alternative operator | gotcha | 9/15 |
| GE-20261007-7134d5 | Break circular pipeline phase dependencies by decomposing composite reads into primitive inputs | technique | 10/15 |
| GE-20261009-cb8cc4 | Classify Early Act Late — eliminate runtime-probing fragility in multi-entity pipelines | technique | 10/15 |
| GE-20261011-12e241 | Per-repo progress keys break naive step dependency checks in orchestrator engines | gotcha | 10/15 |
| GE-20261011-304c98 | Orchestrator ctx.progress is a startup snapshot — within-loop dependency checks see stale state | gotcha | 9/15 |
| GE-20261011-c3f3e9 | Mode-filtered step dependencies auto-satisfy via active_step_names set | technique | 9/15 |
| GE-20261011-41d857 | LLM structured output drifts from requested schema — format, vocabulary, and field omission | gotcha | 11/15 |
| GE-20261011-e9aa0f | Two-guard entity dedup: Jaro-Winkler + Jaccard word overlap for precision-first pre-filtering | technique | 9/15 |
| GE-20261011-195c0c | Coverage gate per-field threshold for heterogeneous entity graphs | technique | 8/15 |
| GE-20261011-a0bf0a | Config classes as self-documenting architecture — Javadoc with literature citations replaces design docs | technique | 9/15 |
| GE-20261013-91990c | Recursive pre-extraction via catalog-gated mutual recursion for nested concurrent branches | technique | 9/15 |
| GE-20261014-53d2da | Raw dict passed to dataclass expecting typed wrapper silently breaks — AttributeError surfaces deep in call chain | gotcha | 10/15 |
| GE-20261014-9a906f | git pull --rebase after checkout leaves repo in detached rebase state — subsequent checkouts fail | gotcha | 9/15 |
| GE-20261029-9ef9e2 | LLM prompt register degradation: three-layer diagnosis for multi-section prompts with competing style instructions | technique | 11/15 |
| GE-20261030-78be7e | Step-based workflow engines can orchestrate binary data pipelines via typed step contracts | technique | 11/15 |
| GE-20261101-0dd962 | Design review coherence dimension must check platform-level concept maps, not just sibling packages | technique | 9/15 |
| GE-20261102-9e22ed | Mode flag set at entry point but not propagated to downstream code paths — happy path silently bypassed | technique | 12/15 |
| GE-20261110-7add2c | Cross-repo code extraction via copy leaves silent duplication — use IDE refactor-move | technique | 12/15 |
| GE-20261113-ca1b56 | SC2 randomizes event processing order per game loop — root cause of mining cycle variance in simulations | technique | 13/15 |
| GE-20261113-ad6e9e | Array-index tracking produces phantom transitions when observation arrays are reordered between samples | gotcha | 13/15 |
| GE-20261116-1915e7 | EMA compensation masking — switching to theoretically correct algorithm regresses accuracy when input noise was absorbed by the previous algorithm | gotcha | 10/15 |
| GE-20261116-3381a1 | Modular residue fingerprinting — identifying sliding window sizes and algorithm type from quantised output | technique | 9/15 |
| GE-20261116-7898c9 | Composite simulation constant — a constant absorbing two independent physical effects calibrates for one scenario and breaks in others | technique | 8/15 |
| GE-20261120-a6ca53 | git cherry-pick onto the commit's own parent can produce the identical SHA, so no second commit exists | gotcha | 10/15 |
| GE-20261120-90c2e3 | git commit with a pathspec reports 'nothing added to commit but untracked files present', not 'nothing to commit' | gotcha | 9/15 |
| GE-20261120-0b226f | A state file tracked in a repo is copied into every clone, so each clone silently has its own diverging copy | gotcha | 9/15 |
| GE-20261120-e8581e | A test that hands the code the right input passes with the rule deleted: break the rule on purpose before trusting it | technique | 8/15 |
| GE-20261206-fd1013 | Slot main divergence from feature branch reset — same commit messages, different SHAs | gotcha | 8/15 |
| GE-20261207-f22251 | YAML library source range extraction via keepSourceTokens + getIn(path, true) | technique | 9/15 |
| GE-20261207-afc07a | Per-loop trace comparison reveals geometric errors hidden by matching aggregate statistics | technique | 10/15 |
| GE-20261207-c82ebb | Timing-aware agent reroute: estimate arrival vs resource availability before committing to detour | technique | 8/15 |
| GE-20261212-c3cf7c | SC2 API recordings: start base varies between launches and the two bases are not behavioural mirror images | gotcha | 9/15 |
| GE-20261213-50cf32 | 'commit' as column name fails silently in libSQL pipeline — CREATE TABLE succeeds at HTTP level, writes nothing | gotcha | 13/15 |
| GE-20261213-29c18b | Direct fetch() between same-account Cloudflare Workers returns error 1042 — must use Service Bindings | gotcha | 12/15 |
| GE-20261213-648c6a | Cloudflare Service Binding: env.BINDING.fetch() ignores the URL hostname — routing by binding name only | undocumented | 10/15 |
| GE-20261213-ce2087 | Module-level tablesCreated flag + silent libSQL CREATE TABLE failure = permanent data loss in Cloudflare Worker | gotcha | 10/15 |
| GE-20261213-753951 | wrangler v4 kv key get --remote outputs empty content for existing keys | gotcha | 8/15 |
| GE-20261219-aded74 | Physics emulation: snap-to-target on final movement step masks arrival overshoot | gotcha | 10/15 |
| GE-20261222-2a22e6 | Axis-aligned recordings isolate speed model from direction decomposition in physics emulators | technique | 9/15 |
| GE-20261224-5a2d23 | SC2 unit steps are exactly reproducible: one integer normalise with a bit-serial multiply, no angles | undocumented | 14/15 |
| GE-20261224-092d43 | SC2 debug kill leaves the opponent alive: the API only lists units in sight, and the hidden base later changes your own units' paths | gotcha | 12/15 |
| GE-20261224-b15278 | SC2 ground paths: triangles between the plain footprint corners, corner points 0.3125 tiles along the mesh edge | undocumented | 12/15 |
| GE-20261224-f1b98e | Find the rule inside a closed engine: restart the model from the recorded state on every step | technique | 11/15 |
| GE-20261225-d14fdd | Maven aggregator XML outside main reactor breaks SNAPSHOT BOM resolution | gotcha | 13/15 |
| GE-20261225-0096c3 | GitHub Actions env: block treats ~ as literal character, not home directory | gotcha | 11/15 |
| GE-20261225-fc181a | Bash word-splitting breaks VAR='value with spaces' prefix stored in a variable | gotcha | 10/15 |
| GE-20261225-0d9870 | Use main reactor pom.xml -pl for CI module slicing, not aggregator XMLs | technique | 12/15 |
| GE-20261225-155abf | Separate Maven warm-cache exclude group from artifact collection sweep path for multi-group projects | technique | 10/15 |
| GE-20261229-5a6de3 | git mv of a tracked file that an ignore rule matches: a new file at the old path is silently never committed | gotcha | 11/15 |
| GE-20261229-2539dc | Move a production constant by its smallest step to find tests that carry their own copy of it | technique | 9/15 |
| GE-20261229-237a66 | Pin what a data reader leaves out, with a reason for each case, not only the score | technique | 10/15 |
| GE-20260721-8e75bc | Merge-base content audit — line-level verification that branch changes landed on main | technique | 10/15 |
| GE-20260721-94263a | Squash-merge rewrites the SHA that branch-closed stamps point to | gotcha | 11/15 |
| GE-20261231-0011db | Overunity custom build-cmd silently drops slice filter flags — all slices build everything | gotcha | 13/15 |
| GE-20270102-842221 | macOS Spotlight finds no apps for weeks and mdutil says 'Index is read-only' — no reboot or rebuild needed | gotcha | 10/15 |
