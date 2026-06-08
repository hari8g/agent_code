# State-of-the-Art Agentic Coding: Gap Analysis & Roadmap
## Current Implementation → Cursor Parity → Beyond Cursor

> Based on Cursor 3.5 (May 2026), Background Agents, BugBot Autofix, Composer 2.5,
> Canvases, Shadow Workspace, and the /multitask parallel agent architecture.

---

## Quick Summary: Where You Stand

| Domain | You Have | Cursor Has | Gap |
|---|---|---|---|
| Agent loop | ✅ queryLoop state machine | ✅ Agent + Background Agent | Async/cloud execution missing |
| Context compaction | ✅ 5-stage pipeline | ✅ Similar | ✅ Roughly at parity |
| Permissions | ✅ 5 trust modes | ✅ Similar | ✅ Roughly at parity |
| Session storage | ✅ JSONL + rewind | ✅ Similar | ✅ Roughly at parity |
| Codebase indexing | ❌ Keyword search only | ✅ AST + embeddings + vector DB | **CRITICAL GAP** |
| Shadow workspace | ❌ Not implemented | ✅ Hidden LSP validation window | **CRITICAL GAP** |
| @-mention context | ❌ Not implemented | ✅ @file @web @docs @codebase | High priority |
| Plan Mode | ❌ Not implemented | ✅ Plan → review → build | High priority |
| Parallel agents (worktrees) | ❌ Not implemented | ✅ Up to 8, git worktrees | High priority |
| Model router | ❌ Single model per session | ✅ Per-task model selection | Medium priority |
| BugBot (PR review) | ❌ Not implemented | ✅ GitHub PR review + autofix | Medium priority |
| Canvases | ❌ Not implemented | ✅ Interactive artifacts inline | Medium priority |
| Automations (scheduled) | ❌ Not implemented | ✅ Scheduled + event-triggered | Medium priority |
| Tab v2 (multi-line FIM) | ⚠️ Basic autocomplete | ✅ 72% acceptance, multi-file | Improve quality |
| Notepads | ❌ Not implemented | ✅ Reusable @-mentionable docs | Lower priority |
| Cloud/background agents | ❌ Local only | ✅ Cloud VM, fully async | Longer term |
| Cross-repo context | ❌ Single workspace | ✅ Multi-root, cross-repo | Longer term |

---

## Priority 1 — Critical Gaps (Fix First)

### Gap 1: Semantic Codebase Indexing

**Why this matters:** This is the single most impactful missing feature. Cursor's semantic search combining embeddings with grep shows 12.5% higher accuracy on codebases with 1,000+ files vs. grep alone. Without it, your agent only "knows" what it has explicitly read — with it, the agent navigates an unfamiliar million-line codebase like an expert.

**What Cursor does:** AST-based chunking → custom embedding model → vector store (Turbopuffer) → nearest-neighbor retrieval at inference time. A Merkle tree of file hashes detects changes and re-indexes incrementally every 10 minutes. Embeddings are generated without storing plaintext; only encrypted chunks + obfuscated metadata live server-side.

**What to build:**

```
src/vs/workbench/contrib/agentic/
├── indexing/
│   ├── agenticIndexService.ts          # IAgenticIndexService + impl
│   ├── chunker/
│   │   ├── astChunker.ts               # tree-sitter AST-aware chunking
│   │   ├── chunkTypes.ts               # ICodeChunk {file, startLine, endLine, text, lang}
│   │   └── fallbackChunker.ts          # Line-count fallback for unsupported langs
│   ├── embedder/
│   │   ├── embeddingService.ts         # IEmbeddingService — provider-agnostic
│   │   ├── providers/
│   │   │   ├── voyageEmbedder.ts       # voyage-code-3 (best for code, local)
│   │   │   ├── openaiEmbedder.ts       # text-embedding-3-small (cloud fallback)
│   │   │   └── ollamaEmbedder.ts       # nomic-embed-text (fully local)
│   │   └── embeddingTypes.ts
│   ├── vectorStore/
│   │   ├── vectorStoreService.ts       # IVectorStoreService — local HNSW index
│   │   ├── hnswIndex.ts                # hnswlib-node (pure local, no server)
│   │   ├── merkleTracker.ts            # SHA-256 Merkle tree for incremental re-index
│   │   └── vectorStoreTypes.ts        # IVectorEntry, ISearchResult
│   └── semanticSearch/
│       ├── semanticSearchService.ts    # ISemanticSearchService
│       ├── hybridSearch.ts             # Combine BM25 (keyword) + vector (semantic)
│       └── reranker.ts                 # Cross-encoder reranking of top-K results
```

**Implementation steps:**

1. **Chunking**: Use `tree-sitter` (already in VS Code's ecosystem) to parse each file into an AST. Walk the tree and group adjacent leaf nodes into chunks of ~200–400 tokens, respecting function/class boundaries. Never split a function body across two chunks.

2. **Embedding**: On first open, scan the workspace and embed every chunk. Use `voyage-code-3` locally via electron-main (it runs as an ONNX model — no server required). Store `{chunkId, embedding, filePath, startLine, endLine}` in an HNSW index on disk.

3. **Incremental updates**: Compute a Merkle tree of file hashes. On workspace re-open or file save, diff the Merkle tree to find changed files. Only re-embed the affected chunks. This means a 100k-file codebase only re-embeds the 3 files you changed.

4. **Hybrid search** (`search_codebase` tool overhaul): At query time, compute the query embedding, run `hnswlib.searchKnn(embedding, 50)`, then re-rank results with BM25 keyword scores. The hybrid score `alpha * vector_score + (1-alpha) * bm25_score` (alpha=0.6) consistently outperforms either alone.

5. **Status bar widget**: Show `⚡ Indexing (1,234 / 8,492 files)` → `✓ Indexed` in the VS Code status bar. This is table-stakes UX.

**New tool to add:**
```typescript
// Replaces old search_for_files tool
search_codebase: {
    description: 'Semantic search across the entire indexed codebase. Returns the most relevant code chunks even if exact keywords are absent.',
    parameters: {
        query: { type: 'string' },
        topK: { type: 'number', default: 10 },
        fileFilter: { type: 'string', description: 'glob pattern to restrict results' },
    }
}
```

**Estimated effort:** 3–4 weeks. `hnswlib-node` and `tree-sitter` have existing Node.js bindings; the hardest part is the embedding provider abstraction and the incremental Merkle update logic.

---

### Gap 2: Shadow Workspace (LSP Self-Validation)

**Why this matters:** This is Cursor's "secret" for code that usually just works. The agent edits code in a hidden VS Code window, waits for LSP to report diagnostics, self-corrects until the code is clean, and only *then* presents it to the user. You never see the broken intermediate states.

**What Cursor does (from their published blog post):** Spawn a hidden Electron window (`show: false`) for the current workspace. Apply the AI's proposed edit inside this shadow window. The shadow window's extension host runs the full language server. Diagnostics come back via the same IPC channel. If there are errors, the AI self-corrects in the shadow window. The user's window is completely unaffected. The shadow window is reused (not re-spawned) between requests.

**What to build:**

```
src/vs/workbench/contrib/agentic/
├── shadowWorkspace/
│   ├── shadowWorkspaceService.ts       # IShadowWorkspaceService + impl
│   ├── shadowWindow.ts                 # Spawns + manages the hidden window
│   ├── lspValidator.ts                 # Collects diagnostics from shadow LSP
│   ├── selfCorrector.ts               # Edit → validate → correct loop (max 3 rounds)
│   └── shadowTypes.ts                  # IShadowEditResult, ILspDiagnostic
```

**Implementation approach:**

```typescript
// shadowWorkspaceService.ts
export class ShadowWorkspaceService implements IShadowWorkspaceService {
    private shadowWindow: BrowserWindow | null = null;

    async validateAndCorrect(
        filePath: string,
        proposedContent: string,
        model: string,
        maxRounds = 3,
    ): Promise<IShadowEditResult> {
        const shadow = this.ensureShadowWindow();

        for (let round = 0; round < maxRounds; round++) {
            // 1. Apply edit in shadow window (does not touch real files)
            await shadow.applyEdit(filePath, proposedContent);

            // 2. Wait for LSP to stabilize (TypeScript LSP typically < 500ms)
            await this.waitForLspIdle(shadow, 800);

            // 3. Collect diagnostics
            const diagnostics = await shadow.getDiagnostics(filePath);
            const errors = diagnostics.filter(d => d.severity === DiagnosticSeverity.Error);

            if (errors.length === 0) {
                return { content: proposedContent, roundsNeeded: round + 1, clean: true };
            }

            // 4. Feed errors back to LLM for self-correction
            const correction = await this.requestCorrection(proposedContent, errors, model);
            proposedContent = correction;
        }

        // Still has errors after maxRounds — surface to user with diagnostics attached
        return { content: proposedContent, roundsNeeded: maxRounds, clean: false, residualErrors };
    }
}
```

**How to wire it into the loop:** After `edit_file` executes (real file write), immediately run `shadowWorkspaceService.validateAndCorrect()`. If it comes back clean, proceed. If not, the correction runs silently before the next loop iteration. Only if `maxRounds` exhausts without clean state does the user see a warning.

**Estimated effort:** 2–3 weeks. The hardest part is the IPC channel between the real window and the shadow window extension host — but VS Code already has well-documented patterns for this.

---

## Priority 2 — Competitive Parity

### Gap 3: @-mention Rich Context System

**The missing piece:** Users cannot currently point the agent to specific resources mid-conversation. Cursor's @-mention system is how power users precisely control what the agent knows.

**What to implement:**

| @-mention | Resolution | Context it adds |
|---|---|---|
| `@file path/to/x.ts` | Opens + reads the file | Full file content |
| `@folder src/auth/` | Lists + reads all files in folder | Directory contents |
| `@symbol MyClass.method` | LSP `go-to-definition` → reads location | Function/class body |
| `@codebase find auth logic` | Runs semantic search | Top-10 relevant chunks |
| `@web https://docs.example.com` | Fetches URL, strips to text | Documentation content |
| `@docs react hooks` | Searches pre-indexed doc sources | Curated API reference |
| `@git last-commit` | `git log -1 --stat` | Recent change summary |
| `@terminal` | Last N lines of terminal output | Build errors, test output |
| `@notepad my-template` | Loads named notepad file | Reusable context block |

**Implementation sketch:**

```
src/vs/workbench/contrib/agentic/
├── mentions/
│   ├── mentionResolver.ts              # IMentionResolver + impl
│   ├── resolvers/
│   │   ├── fileResolver.ts             # @file → IToolResult via read_file
│   │   ├── folderResolver.ts           # @folder → recursive read
│   │   ├── symbolResolver.ts           # @symbol → LSP textDocument/definition
│   │   ├── codebaseResolver.ts         # @codebase → semantic search
│   │   ├── webResolver.ts              # @web → web_fetch
│   │   ├── docsResolver.ts             # @docs → pre-indexed doc corpus
│   │   ├── gitResolver.ts              # @git → shell git commands
│   │   ├── terminalResolver.ts         # @terminal → last N terminal lines
│   │   └── notepadResolver.ts          # @notepad → .agent-notepads/ files
│   └── mentionParser.ts               # Parse @-mentions from user messages
```

**UI changes needed in AgenticPanel:**
- Autocomplete popup when user types `@` — shows available files, symbols, notepads
- Resolved @-mentions render as chips/pills with the resource name
- Each chip is expandable to show the injected content

**Notepads** are `.agent-notepads/` directory at the workspace root — plain `.md` files the user creates and @-mentions by name. They're the reusable context blocks Cursor calls Notepads.

**Estimated effort:** 2 weeks.

---

### Gap 4: Plan Mode (Explicit Plan-Before-Execute)

**Why it matters:** The single biggest failure mode for agentic coding is the agent misunderstanding scope and doing a lot of wrong work. Plan Mode surfaces the agent's plan for human review before a single file is touched. This also makes large refactors auditable.

**What Cursor does:** The agent generates a structured Markdown plan file saved to `.cursor/plans/<task-name>.md`. User reviews it, potentially edits it, then clicks "Build" to execute. The plan becomes the ground truth that the agent consults throughout execution.

**What to build:**

```typescript
// New agent mode alongside existing Agent/Gather/Normal
type AgentMode = 'agent' | 'gather' | 'normal' | 'plan';

// Plan structure
interface IAgentPlan {
    id: string;
    title: string;
    createdAt: number;
    task: string;
    steps: IPlanStep[];
    filesToModify: string[];
    estimatedToolCalls: number;
    status: 'pending_review' | 'approved' | 'executing' | 'complete';
}

interface IPlanStep {
    id: string;
    title: string;
    description: string;
    toolsRequired: string[];
    filesAffected: string[];
    completed: boolean;
}
```

**Flow:**
1. In Plan Mode, the loop runs a **planning-only** first pass: the model receives the task + full context assembly but the tool pool is restricted to read-only tools (`read_file`, `search_codebase`, etc.).
2. The model's final response is a structured plan in JSON, parsed into `IAgentPlan`.
3. The plan is saved to `.void-agents/plans/<id>.md` (human-readable) and `.void-agents/plans/<id>.json` (machine-readable).
4. The AgenticPanel renders the `PlanReviewCard` — a step-by-step checklist with files affected, estimated tool calls, a risk assessment (any irreversible tools?).
5. User reviews, optionally edits step descriptions, then clicks "Execute Plan."
6. The loop re-enters with the approved plan injected into the system prompt as the authoritative task specification. Each completed step gets a `✓` in the PlanReviewCard.

**Estimated effort:** 1.5 weeks.

---

### Gap 5: Parallel Agents on Git Worktrees

**Why this matters:** The dominant cost in agentic work was never the model's quality — it was serial waiting. `/multitask` is the first Cursor feature that attacks that directly. Before it, queued requests ran serially; task one blocked task two. With git worktrees, each parallel agent works on its own isolated branch. No conflicts during execution; conflicts only surface at merge time.

**What Cursor does:** `/multitask` spawns up to 8 async parallel subagents, each on its own git worktree. Each agent has its own working set, model selection, approval policy, and conversation history. Results are presented as PRs to merge back.

**What to build:**

```
src/vs/workbench/contrib/agentic/
├── parallelAgents/
│   ├── parallelAgentService.ts         # IParallelAgentService + impl
│   ├── worktreeManager.ts              # git worktree create/delete/list
│   ├── agentOrchestrator.ts            # Spawns N agents, collects results
│   ├── mergeEngine.ts                  # Three-way merge of parallel results
│   └── parallelTypes.ts               # IParallelTask, IWorktreeAgent, IMergeResult
```

**Key implementation choices:**

1. **Worktree isolation**: Each parallel agent gets `git worktree add .void-agents/worktrees/<agent-id> -b agent/<task-slug>-<timestamp>`. The agent's tools operate on files in this worktree, not the main workspace. On completion, the worktree branch is proposed as a merge candidate.

2. **Parallel orchestration**: Use VS Code's `IProgressService` to show N concurrent background progress bars. Each agent is a separate invocation of `agenticLoopService.startLoop()` with `{ worktreePath, autoApproveMode: 'all' }` — background agents auto-approve because the worktree is the safety boundary.

3. **Merge review**: Present a custom diff view comparing each agent's branch to `HEAD`. Highlight conflicts. Let user cherry-pick changes at the file level or hunk level before committing.

4. **Command**: `/multitask [task description]` → opens a dialog to decompose into subtasks, assigns each to an agent, starts the parallel run.

**Estimated effort:** 3–4 weeks (worktree management is the hard part).

---

### Gap 6: Smart Model Router (Per-Task Model Selection)

**Why it matters:** Cursor has the deepest model selection in any single editor. Claude Sonnet 4.7, Claude Opus 4.7, GPT-5.5, Gemini 2.5 Pro, plus Cursor's own Composer-1 (a fast multi-file edit specialist) and Sonic (its low-latency Tab model). You pick per task; no one model has to be good at everything.

The insight: different tasks have different optimal model/cost tradeoffs. Using Opus for `ls_dir` is wasteful; using Haiku for a complex multi-file refactor is risky.

**What to build:**

```typescript
// common/agenticSettings.ts extension
interface IModelRoutingPolicy {
    compactionModel: string;         // Cheap + fast (Haiku/Sonnet) for summarization
    planningModel: string;           // Best available (Opus) for Plan Mode
    executionModel: string;          // Default for tool dispatch loop
    classifierModel: string;         // Fast for permission ML classifier
    embeddingModel: string;          // Local embedding model for indexing
    autocompleteModel: string;       // Lowest latency (Sonic/FIM-specialized)
    reviewModel: string;             // For PR review / BugBot equivalent
}

// In agenticLoopService.ts
private selectModelForPhase(phase: LoopPhase): string {
    const policy = this.settingsService.get('agentic.modelRouter');
    switch (phase) {
        case LoopPhase.Compacting:    return policy.compactionModel;
        case LoopPhase.Planning:      return policy.planningModel;
        case LoopPhase.Thinking:      return policy.executionModel;
    }
}
```

**Auto routing rule**: When the task description is short and contains `read`, `find`, `search`, or `explain` — use the compaction model. When it contains `refactor`, `rewrite`, `implement`, or `design` — use the planning model. Let users override per session.

**Estimated effort:** 1 week.

---

### Gap 7: LSP-Native Diagnostic Feedback Loop (Debug Mode)

**What Cursor calls Debug Mode:** When the agent's edits produce TypeScript/ESLint errors, those diagnostics are automatically collected and injected as structured context into the next model call. The agent doesn't wait for the user to paste the error — it sees it automatically.

**What to build:** A `diagnosticFeedbackHook` that runs as a `PostToolUse` hook on `edit_file` and `rewrite_file`:

```typescript
// browser/hooks/builtinHooks/diagnosticFeedbackHook.ts
export const diagnosticFeedbackHook: IHook = {
    id: 'diagnostic-feedback',
    events: [HookEvent.PostToolUse],
    priority: 10,
    async handler(event, payload: { toolCall: IToolCall; result: IToolResult }, session) {
        if (!['edit_file', 'rewrite_file', 'create_file_or_folder'].includes(payload.toolCall.name)) {
            return { action: 'pass' };
        }

        const filePath = payload.toolCall.args.path as string;

        // Wait for LSP to process the change (debounced ~800ms)
        await delay(800);

        const diagnostics = await vscode.languages.getDiagnostics(vscode.Uri.file(filePath));
        const errors = diagnostics.filter(d => d.severity === vscode.DiagnosticSeverity.Error);

        if (errors.length === 0) return { action: 'pass' };

        // Annotate the tool result with the error context
        const errorSummary = errors.map(e =>
            `Line ${e.range.start.line + 1}: [${e.source}] ${e.message}`
        ).join('\n');

        return {
            action: 'annotate',
            annotation: `\n\n⚠️ LSP reported ${errors.length} error(s) after this edit:\n${errorSummary}\nPlease fix these before continuing.`
        };
    }
};
```

This turns the existing hook infrastructure into an automatic LSP feedback loop. The agent sees compile errors as part of the tool result — it doesn't need to be told to re-check.

**Estimated effort:** 3 days.

---

## Priority 3 — Beyond Current Cursor (Frontier Features)

### Feature A: Test-Driven Agent Loop (TDD Mode)

The agent automatically runs the test suite after each edit milestone. If tests fail, it feeds the failure output back into the loop and continues until green. This is more powerful than manual `run_command("npm test")` because:
- The agent knows the test command from package.json / pyproject.toml / build system detection
- Test failure output is parsed into structured `ITestFailure[]` and prioritized (most-related failures first)
- A `maxTestCycles` guard prevents infinite loops

```typescript
// New tool + hook combination
PostToolUse edit_file:
  → run relevant test files (detected by proximity to changed file)
  → if failures: annotate result with structured failure context
  → loop continues until tests pass or maxTestCycles exceeded
```

**New setting:** `agentic.tddMode: boolean`. When enabled, `PostToolUse` hook auto-runs tests after any write tool.

---

### Feature B: Canvases (Interactive Artifacts in Panel)

Canvases let the agent respond by creating interactive dashboards and visual interfaces directly inside the editor. Tables, diagrams, charts, and diffs all render inline in the side panel alongside the terminal, browser, and source control. Instead of an agent describing what it found, it can now show you — a grouped diff review, a failure cluster visualization, or a live research progress chart while it runs experiments.

**What to build:** The `AgenticPanel` gains a `CanvasPane` slot alongside the message stream. When the agent emits a `canvas` tool call (instead of a text response), the panel renders an interactive widget:

```typescript
// New tool: create_canvas
create_canvas: {
    description: 'Create an interactive visual artifact in the agent panel. Use for grouped diffs, data tables, dependency graphs, progress dashboards.',
    parameters: {
        type: { type: 'string', enum: ['diff_review', 'table', 'dependency_graph', 'progress', 'custom_html'] },
        title: { type: 'string' },
        data: { type: 'object' },  // type-specific payload
    }
}
```

Canvas types to implement first:
1. `diff_review` — multi-file diff viewer with accept/reject per file/hunk (replaces the current flat diff stream)
2. `table` — structured data table (test results, lint summary, dependency list)
3. `dependency_graph` — D3-rendered import/export graph for a given module
4. `progress` — live progress board for multi-step plans (step statuses update as the loop runs)

---

### Feature C: BugBot (Automated PR Review + Autofix)

BugBot graduated to fixer in February 2026. When BugBot identifies a problem, it spins up a cloud agent, tests a fix, and proposes it directly on the PR. Resolution rate is now around 80%, meaningfully ahead of competing review bots.

For your implementation (GitHub webhook → local agent, not cloud):

```
src/vs/workbench/contrib/agentic/
├── bugbot/
│   ├── bugbotService.ts               # IBugbotService — polls GitHub for PRs
│   ├── prReviewer.ts                  # Runs gather-mode agent on PR diff
│   ├── fixProposer.ts                 # Spawns agent to fix identified issues
│   ├── githubClient.ts                # GitHub API: list PRs, post comments, create PRs
│   └── bugbotTypes.ts                 # IBugReport, IFixProposal
```

**Flow:**
1. Background service polls configured GitHub repos for new/updated PRs
2. For each unreviewed PR, fetch the diff and run a `gather`-mode agent (read-only) to produce a structured bug report
3. For issues above a severity threshold, spawn a full `agent`-mode subagent on a worktree of the PR branch to produce a fix
4. Post review comments + fix as a new commit on the PR branch
5. Show all BugBot activity in a new `BugBot` panel in the sidebar

---

### Feature D: AST-Aware Editing (Semantic, Not Text Diff)

The current `edit_file` tool uses SEARCH/REPLACE block matching — it fails on whitespace differences, breaks when the model hallucinates slightly different surrounding code. Replace the text-diff approach with **AST-level patches** using tree-sitter:

```typescript
// Instead of: "Find this exact string in the file and replace it"
// Do: "Find the function named X, replace its body with Y"
edit_symbol: {
    description: 'Edit a named symbol (function, class, method, variable) by name. Semantic — does not require exact surrounding code.',
    parameters: {
        filePath: { type: 'string' },
        symbolName: { type: 'string' },
        symbolKind: { type: 'string', enum: ['function', 'class', 'method', 'variable', 'interface'] },
        newContent: { type: 'string' },
    }
}
```

The tool uses tree-sitter to find the exact byte range of the named symbol, replaces that range, and re-parses to validate syntax before writing. This eliminates an entire class of "agent made a slight change but couldn't find the right line" failures.

---

### Feature E: Long-Term Cross-Session Memory with Embeddings

The current `write_memory` tool stores flat key-value pairs in JSONL. This doesn't scale past ~50 entries — injection into every session becomes expensive. Replace with a semantic memory store:

```
src/vs/workbench/contrib/agentic/memory/
├── semanticMemoryService.ts           # ISemanticMemoryService
├── memoryEmbedder.ts                  # Embeds memory entries on write
├── memoryRetriever.ts                 # Nearest-neighbor retrieval at session start
└── memoryPruner.ts                    # Periodic deduplication + consolidation
```

**Flow:** When the agent calls `write_memory`, the entry is embedded and stored in the vector store alongside code chunks (separate namespace). At session start, instead of injecting all 50 entries, run a semantic query against the session task to retrieve only the top-10 most relevant memories. This scales to thousands of memory entries across months of use.

---

### Feature F: Automations (Scheduled + Event-Triggered Agents)

Cursor Automations let you run prompts on a schedule until a goal is met or stopped.

Build an `IAgenticAutomationService` that:
- Stores automation definitions in `.void-agents/automations.json`
- Uses VS Code's `setInterval`-equivalent to fire agents on a schedule
- Supports trigger types: `schedule` (cron), `on_file_save`, `on_git_push`, `on_test_failure`
- Each automation is a full agent task with its own permission mode and model selection

Example automation:
```json
{
  "id": "auto-001",
  "name": "Nightly dependency audit",
  "trigger": { "type": "schedule", "cron": "0 2 * * *" },
  "task": "Run npm audit. If HIGH or CRITICAL vulnerabilities found, fix them and commit.",
  "permissionMode": "auto_reversible",
  "model": "claude-sonnet-4-6"
}
```

---

## Implementation Order (Recommended Sequence)

```
Week 1–2:   Gap 7 — LSP Diagnostic Feedback Hook (3 days, highest ROI/effort ratio)
Week 2–4:   Gap 3 — @-mention Context System (2 weeks)
Week 4–5:   Gap 4 — Plan Mode (1.5 weeks)
Week 5–6:   Gap 6 — Smart Model Router (1 week)
Week 6–10:  Gap 1 — Semantic Codebase Indexing (4 weeks — the big one)
Week 10–13: Gap 2 — Shadow Workspace (3 weeks)
Week 13–17: Gap 5 — Parallel Agents on Git Worktrees (4 weeks)
Week 17–19: Feature A — TDD Mode (2 weeks)
Week 19–21: Feature B — Canvases (2 weeks)
Week 21–24: Feature C — BugBot (3 weeks)
Week 24–26: Feature D — AST-Aware Editing (2 weeks)
Week 26–28: Feature E — Semantic Long-term Memory (2 weeks)
Week 28–30: Feature F — Automations (2 weeks)
```

---

## The One Architecture Decision That Changes Everything

The most important architectural insight from Cursor 3.5 vs. your current build:

**Cursor stopped being an IDE with an agent. It became an agent runtime with an IDE surface.**

The evidence: Cursor 3.2 is the release where Cursor stops being an AI-assisted editor and starts being an agent execution runtime. Two features carry that claim: /multitask spawns async parallel subagents, and Canvases replace the chat-wall output with a live dashboard you interact with.

Your current architecture puts `ChatThreadService` as the orchestrator with `queryLoop` inside it. To reach true state-of-the-art, invert this:

```
                CURRENT                              TARGET
                
  ChatThreadService                        AgentRuntimeService
       └─ queryLoop                              ├─ AgentsWindow (N sessions)
            └─ tools                            ├─ queryLoop × N (parallel)
                                                ├─ PlanMode
                                                ├─ Automations
                                                └─ BugBot
                                           ChatThreadService (just a view)
```

The `AgentRuntimeService` becomes the new top-level singleton — a persistent agent execution substrate that manages multiple simultaneous sessions, worktrees, and background tasks. `ChatThreadService` subscribes to events from it and renders them, but it is purely a view, not an orchestrator.

This architectural change unlocks parallel agents, background execution, automations, and BugBot naturally — because they are all just different clients of the same runtime.

---

## Competitive Position After Completing This Roadmap

| Capability | Cursor 3.5 | Your Build After Roadmap |
|---|---|---|
| Semantic codebase search | ✅ Cloud vector DB | ✅ Local HNSW (private by default) |
| Shadow workspace | ✅ Hidden Electron window | ✅ Same architecture |
| Parallel agents | ✅ Up to 8, cloud or local | ✅ Git worktrees, local first |
| Plan Mode | ✅ .cursor/plans/ | ✅ .void-agents/plans/ |
| @-mentions | ✅ Full suite | ✅ Full suite |
| BugBot | ✅ GitHub only, paid add-on | ✅ GitHub + GitLab, open |
| Canvases | ✅ Full | ✅ diff_review + table + graph |
| AST-aware editing | ❌ Text diff only | ✅ tree-sitter semantic edit |
| Local-first privacy | ❌ Embeddings in cloud | ✅ HNSW local, code never leaves |
| TDD mode | ❌ Manual | ✅ Automatic test loop |
| Semantic long-term memory | ❌ Not implemented | ✅ Embedding-based retrieval |
| Automations | ✅ Schedule + events | ✅ Full cron + event triggers |
| Open source, bring your model | ❌ Proprietary | ✅ All 16 providers |

Your build's moat vs. Cursor: **local-first privacy** (code and embeddings never leave the machine), **open model choice** (any provider), and **open source** (fully auditable and forkable). The AST-aware editing and semantic long-term memory are features Cursor doesn't yet have at all.

---

*Roadmap compiled June 2026. Feature data from Cursor 3.5 (May 2026), Cursor Background Agents GA, BugBot Autofix, and Canvases.*
