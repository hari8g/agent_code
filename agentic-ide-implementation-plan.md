# Agentic IDE Implementation Plan
## `src/vs/workbench/contrib/agentic/`

> Based on Void editor (voideditor/void), inspired by `contrib/void`, and architecturally grounded in
> **"Dive into Claude Code: The Design Space of Today's and Future AI Agent Systems"** (arXiv:2604.14228)

---

## Part I — How Void Works Today

### 1.1 Repository Structure & Layer Model

Void is a fork of VSCode with a `contrib/void` module that adds AI-native IDE features. Its architecture mirrors VSCode's own layering:

```
src/vs/workbench/contrib/void/
├── browser/          ← Workbench UI layer (runs in renderer process)
├── common/           ← Shared types, interfaces, services (env-agnostic)
└── electron-main/    ← Node.js layer (LLM API calls, MCP channels)
```

Services are registered through VSCode's dependency injection system (`createDecorator` / `registerSingleton`) and wired together via `void.contribution.ts`. React components are compiled separately via `tsup` and mounted into VSCode's webview host.

---

### 1.2 The Core Agent Loop (What Exists Today)

**File:** `browser/chatThreadService.ts` (~1,884 lines)

The loop lives inside `_runAgentLoop()`:

```typescript
// Simplified from chatThreadService.ts
while (shouldSendAnotherMessage) {
  // 1. LLM call — stream tokens from the model
  const { toolCall, text } = await streamFromLLM(context)

  // 2. If no tool call → agent is done
  if (!toolCall) { shouldSendAnotherMessage = false; break }

  // 3. Permission check — auto-approve or pause for user
  const approvalType = approvalTypeOfBuiltinToolName[toolCall.name]
  if (approvalType && !autoApprove[approvalType]) {
    await awaitUserApproval()  // blocks loop until user clicks
  }

  // 4. Execute tool and collect result
  const { result, interruptTool } = await toolsService.callTool[toolCall.name](params)

  // 5. Add result to thread → loop again
  addMessageToThread({ role: 'tool', result })
}
```

**What makes it work:**
- **Retry logic:** 3 retries with 2,500ms delay on LLM errors
- **Interrupt system:** A `Promise<() => void>` cancel token passed at each stage
- **Checkpoint system:** File snapshots stored before every LLM turn and before every `edit_file`/`rewrite_file` call, enabling rollback
- **Thread state machine:** `isRunning: 'LLM' | 'tool' | 'awaiting_user' | 'idle' | undefined`

---

### 1.3 Tools Available Today (14 built-in)

| Category | Tool | Description |
|---|---|---|
| **Read** | `read_file` | Full or ranged file content (paginated) |
| **Read** | `ls_dir` | Directory listing (paginated) |
| **Read** | `get_dir_tree` | Recursive directory tree |
| **Search** | `search_pathnames_only` | File-name fuzzy search |
| **Search** | `search_for_files` | Full-text / regex search across workspace |
| **Search** | `search_in_file` | Line-number search within a file |
| **Read** | `read_lint_errors` | Current TypeScript/ESLint diagnostics |
| **Write** | `edit_file` | SEARCH/REPLACE block editing |
| **Write** | `rewrite_file` | Full file replacement |
| **Write** | `create_file_or_folder` | Create new paths |
| **Write** | `delete_file_or_folder` | Delete paths |
| **Shell** | `run_command` | One-shot terminal (auto-killed on inactivity) |
| **Shell** | `open_persistent_terminal` | Create long-lived terminal |
| **Shell** | `run_persistent_command` | Run in named persistent terminal |
| **Shell** | `kill_persistent_terminal` | Terminate a persistent terminal |

Plus **MCP tools** registered dynamically from any MCP server.

---

### 1.4 Services Beyond the Loop

| Service | File | Purpose |
|---|---|---|
| `ToolsService` | `toolsService.ts` | Validate params → call tool → stringify result |
| `TerminalToolService` | `terminalToolService.ts` | Manage terminal lifecycles |
| `EditCodeService` | `editCodeService.ts` | Apply diffs to Monaco models |
| `ContextGatheringService` | `contextGatheringService.ts` | Nearby symbol snippets for autocomplete |
| `AutocompleteService` | `autocompleteService.ts` | Tab completion via ghost text |
| `ConvertToLLMMessageService` | `convertToLLMMessageService.ts` | Serialize thread → LLM message array |
| `VoidModelService` | `common/voidModelService.ts` | Monaco model management |
| `VoidSettingsService` | `common/voidSettingsService.ts` | All user settings (persisted) |
| `MCPService` | `common/mcpService.ts` | MCP server connections |
| `SendLLMMessageService` | `common/sendLLMMessageService.ts` | LLM API abstraction |

---

### 1.5 Chat Modes & Settings Today

```typescript
// voidSettingsTypes.ts
export type ChatMode = 'agent' | 'gather' | 'normal'

export type GlobalSettings = {
  chatMode: ChatMode;
  autoApprove: {
    edits?: boolean;      // auto-approve edit_file / rewrite_file
    terminal?: boolean;   // auto-approve run_command
    'MCP tools'?: boolean;
  };
  aiInstructions: string; // global system prompt injection
  includeToolLintErrors: boolean;
  autoAcceptLLMChanges: boolean;
}
```

**Gaps vs. the paper's architecture:**
- No graduated trust modes (just binary on/off toggles)
- No context compaction pipeline (no session memory management)
- No subagent delegation (single-thread loop only)
- No hook pipeline (no Pre/PostToolUse interception)
- No session persistence (JSONL transcripts, resume, fork, rewind)
- No file-based memory hierarchy (no `.agent.md` equivalent)
- No deny-first default posture (missing-tool not blocked by default)

---

## Part II — The Paper's Architecture (arXiv:2604.14228)

### 2.1 Five Human Values

| Value | What It Means Architecturally |
|---|---|
| **Human Decision Authority** | Principal hierarchy; per-action approval dialogs; audit trail |
| **Safety, Security, Privacy** | Deny-first defaults; sandboxing; ML threat classifier |
| **Reliable Execution** | Context management; graceful recovery; coherence across turns |
| **Capability Amplification** | Minimal scaffolding; rich tool harness; subagent delegation |
| **Contextual Adaptability** | File-based memory; composable extensibility; graduated trust |

### 2.2 Thirteen Design Principles

1. **Deny-first with human escalation** — Unknown actions blocked, not allowed silently
2. **Graduated trust spectrum** — Trust increases as auto-approve rates rise over time
3. **Defense in depth with layered mechanisms** — Permission → hook → sandbox, any can block
4. **Externalized programmable policy** — Config files + lifecycle hooks, not hardcoded rules
5. **Context as scarce resource** — 5-layer progressive compaction pipeline
6. **Append-only durable state** — JSONL transcripts; mutable in-session, immutable on disk
7. **Minimal scaffolding, maximal operational harness** — Model reasons freely; harness executes safely
8. **Values over rules** — Contextual judgment backed by deterministic guardrails
9. **Composable multi-mechanism extensibility** — Skills, MCP, hooks, plugins (not one unified API)
10. **Reversibility-weighted risk assessment** — Read-only < reversible-write < irreversible-write < shell
11. **Transparent file-based memory** — Version-controllable `.agent.md` files, not opaque DBs
12. **Isolated subagent boundaries** — Child agents get isolated context + summary-only returns
13. **Graceful recovery and resilience** — Recover silently; reserve human interruption for truly unrecoverable states

### 2.3 The 7-Component System Map

```
User
 │
 ▼
Interfaces (CLI / IDE / SDK)
 │
 ▼
Agent Loop ◄──────────────────────────────────────────────────────┐
 │ tool_use blocks                                                  │
 ▼                                                                  │
Permission System                                                   │
 │ approved actions                                                  │
 ▼                                                                  │
Tools (built-in + MCP)  ─── Execution Environment (shell/fs/web)   │
 │ tool_result                                                       │
 └──────────────────────────────────────────────────────────────────┘
         ▲▼
    State & Persistence
    (JSONL transcripts, context assembly, memory hierarchy)
```

### 2.4 The 5-Layer Compaction Pipeline

Run **before every model call**, cheapest-first:

```
1. Budget Reduction    → truncate individual tool outputs that exceed size limit
2. Snip               → remove tool results older than a recency window
3. Microcompact       → compress repeated similar messages
4. Context Collapse   → summarize long conversation spans into a single message
5. Auto-compact       → semantic LLM-based compression of entire history (last resort)
```

### 2.5 Subagent Delegation Model

```
Parent Agent (orchestrator)
├── Context window: full project context + task spec
├── Spawns: AgentTool (built-in tool that creates a child)
│
└── Child Agent (worker)
    ├── Isolated context window (starts fresh, inherits only task spec)
    ├── Same tool pool (or restricted subset)
    ├── Sidechain transcript (stored in separate JSONL file)
    └── Returns: summary string only (not full transcript)
         → injected into parent as tool_result
```

### 2.6 The Permission Mode Spectrum

```
deny-all ───────────────────────────────────── auto-all
   │           │              │             │      │
deny all   ask every     ask dangerous   auto     auto
 actions    action        actions only  reversible  all
```

---

## Part III — Gap Analysis: Void vs. Paper

| Dimension | Void Today | Paper (Claude Code) | Gap |
|---|---|---|---|
| Agent loop | `while` + tool dispatch | `queryLoop()` async generator | Loop needs state machine, not just boolean |
| Context management | None | 5-layer compaction pipeline | Entire layer missing |
| Permission system | Binary toggles | 7-mode graduated trust + deny-first | No deny-first, no spectrum, no ML classifier |
| Hook pipeline | None | 27 event types, 5 safety-related | Entire layer missing |
| Subagents | None | Isolated spawning + sidechain | Entire capability missing |
| Session storage | In-memory only (storage keys) | Append-only JSONL + resume/fork/rewind | No disk persistence |
| Memory hierarchy | `aiInstructions` string | 4-level `.agent.md` hierarchy | No file-based memory |
| Reversibility scoring | Not classified | `read-only < reversible < irreversible < shell` | No risk tiering |
| Extensibility | MCP only | Skills + plugins + hooks + MCP | Missing 3 of 4 mechanisms |

---

## Part IV — Implementation Plan

### 4.0 Folder Structure

```
src/vs/workbench/contrib/agentic/
├── browser/
│   ├── agentic.contribution.ts           # Service registrations + contributions
│   ├── agentLoopService.ts               # Phase 1: Core queryLoop()
│   ├── agentLoopServiceInterface.ts
│   ├── permissionGateService.ts          # Phase 2: Deny-first permission system
│   ├── permissionGateServiceInterface.ts
│   ├── subAgentService.ts                # Phase 4: Subagent orchestration
│   ├── subAgentServiceInterface.ts
│   ├── hookPipelineService.ts            # Phase 7: Pre/PostToolUse hooks
│   ├── hookPipelineServiceInterface.ts
│   ├── agentPanelService.ts              # Panel registration
│   ├── agentPanelPane.ts                 # Sidebar pane host
│   └── react/
│       └── src/
│           ├── agent-panel/
│           │   ├── AgentPanel.tsx        # Main UI shell
│           │   ├── AgentLoopVisualizer.tsx  # Real-time loop state
│           │   ├── SubAgentTree.tsx      # Subagent delegation tree
│           │   ├── PermissionDialog.tsx  # Approval dialogs
│           │   ├── ContextBudgetBar.tsx  # Context window usage
│           │   ├── CheckpointTimeline.tsx
│           │   └── index.tsx
│           └── util/
│               └── agentServices.tsx
├── common/
│   ├── agentLoopTypes.ts                 # Phase 1 types
│   ├── permissionTypes.ts                # Phase 2 types
│   ├── contextCompactionService.ts       # Phase 3: 5-layer pipeline
│   ├── contextCompactionTypes.ts
│   ├── subAgentTypes.ts                  # Phase 4 types
│   ├── sessionStorageService.ts          # Phase 5: JSONL persistence
│   ├── sessionStorageTypes.ts
│   ├── agentMemoryService.ts             # Phase 6: .agent.md hierarchy
│   ├── agentMemoryTypes.ts
│   ├── hookTypes.ts                      # Phase 7 types
│   ├── agentExtensibilityService.ts      # Phase 8: Skills + plugins
│   └── prompt/
│       └── agentSystemPrompts.ts
└── electron-main/
    └── agentSandboxChannel.ts            # Sandboxed shell execution
```

---

### Phase 1 — Core Agent Loop Service

**Goal:** Replace the `while (shouldSendAnotherMessage)` boolean in `chatThreadService.ts` with a proper state-machine `queryLoop()` that maps 1:1 to the paper's architecture.

**File:** `browser/agentLoopService.ts`

#### 1.1 State Machine

```typescript
// agentLoopTypes.ts
export type AgentLoopState =
  | { phase: 'idle' }
  | { phase: 'assembling_context'; sessionId: string }
  | { phase: 'calling_model'; sessionId: string; iterationCount: number }
  | { phase: 'compacting_context'; sessionId: string; strategy: CompactionStrategy }
  | { phase: 'awaiting_tool_approval'; sessionId: string; toolCall: PendingToolCall }
  | { phase: 'executing_tool'; sessionId: string; toolCall: ActiveToolCall }
  | { phase: 'awaiting_user_reply'; sessionId: string }  // agent asked a question
  | { phase: 'delegating_to_subagent'; sessionId: string; childSessionId: string }
  | { phase: 'recovering'; sessionId: string; error: Error; attempt: number }
  | { phase: 'complete'; sessionId: string; summary: string }
  | { phase: 'error'; sessionId: string; error: Error }
```

#### 1.2 The Loop Itself

```typescript
// browser/agentLoopService.ts (sketch)
export class AgentLoopService implements IAgentLoopService {
  async *queryLoop(sessionId: string): AsyncGenerator<AgentLoopEvent> {
    let shouldContinue = true

    while (shouldContinue) {
      // ── Step 1: Assemble context ────────────────────────────────────
      const context = await this._contextCompaction.assemble(sessionId)
      yield { type: 'context_assembled', tokenCount: context.tokenCount }

      // ── Step 2: Call model ──────────────────────────────────────────
      const modelResponse = await this._callModel(sessionId, context)

      if (!modelResponse.toolUse) {
        // Agent is done — no tool call means natural completion
        shouldContinue = false
        yield { type: 'agent_complete', text: modelResponse.text }
        break
      }

      // ── Step 3: Route through permission gate ───────────────────────
      const permissionResult = await this._permissionGate.evaluate({
        sessionId,
        tool: modelResponse.toolUse,
        reversibility: this._classifyReversibility(modelResponse.toolUse.name),
      })

      if (permissionResult.verdict === 'deny') {
        yield { type: 'tool_denied', reason: permissionResult.reason }
        // Inject denial feedback into context and loop again
        this._sessionStorage.appendDenialFeedback(sessionId, permissionResult)
        continue
      }

      if (permissionResult.verdict === 'ask') {
        yield { type: 'awaiting_approval', toolCall: modelResponse.toolUse }
        const userDecision = await permissionResult.awaitUserDecision()
        if (userDecision === 'deny') continue
      }

      // ── Step 4: Run hooks (PreToolUse) ──────────────────────────────
      const hookedTool = await this._hookPipeline.runPreToolUse(modelResponse.toolUse)
      if (hookedTool.blocked) { continue }

      // ── Step 5: Execute tool ────────────────────────────────────────
      const toolResult = await this._executeTool(sessionId, hookedTool.tool)
      yield { type: 'tool_complete', result: toolResult }

      // ── Step 6: Run hooks (PostToolUse) ─────────────────────────────
      await this._hookPipeline.runPostToolUse(hookedTool.tool, toolResult)

      // ── Step 7: Persist to session ──────────────────────────────────
      this._sessionStorage.appendToolResult(sessionId, hookedTool.tool, toolResult)
    }
  }
}
```

#### 1.3 Reversibility Classification

```typescript
// common/agentLoopTypes.ts
export type ReversibilityClass =
  | 'read_only'        // read_file, ls_dir, search_* — zero risk
  | 'reversible_write' // edit_file, rewrite_file — git-recoverable
  | 'irreversible_write' // delete_file_or_folder — harder to undo
  | 'shell_execution'  // run_command — arbitrary side effects

// Reversibility determines default permission mode for each tool:
// read_only         → always auto-allow
// reversible_write  → auto-allow if checkpoint exists, ask otherwise
// irreversible_write → ask always unless user explicitly unlocks
// shell_execution   → deny-first unless auto-terminal is enabled
```

**Bridged from paper:** Principle 10 (reversibility-weighted risk assessment), Principle 1 (deny-first with human escalation), and the "three-phase loop: gather context → take action → verify results" from Anthropic's product docs.

---

### Phase 2 — Permission Gate Service

**Goal:** Implement the paper's deny-first, layered permission system with a graduated trust spectrum. This is architecturally the largest departure from Void's current binary toggles.

**File:** `browser/permissionGateService.ts`

#### 2.1 Permission Modes (5 levels)

```typescript
// common/permissionTypes.ts
export type PermissionMode =
  | 'deny_all'              // Sandbox mode — nothing runs without explicit OK
  | 'ask_always'            // Confirm every tool call
  | 'ask_dangerous'         // Auto-allow read-only, ask for writes/shell
  | 'auto_reversible'       // Auto-allow read + reversible writes; ask irreversible + shell
  | 'auto_all'              // Yolo mode — everything runs

// Per-tool overrides can raise or lower from the global mode
export type PermissionRule = {
  toolName: string;               // or '*' for global
  verdict: 'allow' | 'ask' | 'deny';
  reason?: string;
}

// Evaluation order: deny rules > ask rules > allow rules
// Any deny rule wins. This is the "deny-first" principle.
```

#### 2.2 Graduated Trust Over Time

The paper finds auto-approve rates increase from ~20% at <50 sessions to >40% at 750+ sessions. We implement this as a trust trajectory:

```typescript
export type TrustProfile = {
  sessionCount: number;
  approvalHistory: {          // last N decisions per tool category
    totalRequests: number;
    autoApproved: number;
    userApproved: number;
    userDenied: number;
  }[];
  suggestedModeUpgrade?: PermissionMode;  // surfaced in UI as a suggestion
}
```

#### 2.3 Defense in Depth (3 independent layers)

```
Incoming tool_use
    │
    ▼
[Layer 1] Permission Rule Engine
    ├── Evaluate deny/ask/allow rules
    ├── Apply reversibility class
    └── Consult trust profile
    │
    ▼ (if allowed)
[Layer 2] Hook Pipeline
    ├── Run PreToolUse hooks (user scripts)
    └── Any hook can block
    │
    ▼ (if allowed)
[Layer 3] Shell Sandbox (electron-main)
    ├── Filesystem restrictions
    └── Network allowlist/denylist
```

**Bridged from paper:** Principles 1, 2, 3, 4, 10. The paper's seven modes → we implement five (excluding internal `bubble` and feature-gated `auto` modes not relevant to the IDE context).

---

### Phase 3 — Context Compaction Pipeline

**Goal:** Implement the 5-layer progressive compaction pipeline. This is the most technically complex phase and the one with the highest correctness impact — context overflow is the primary cause of agentic loop degradation.

**File:** `common/contextCompactionService.ts`

#### 3.1 Pipeline Stages

```typescript
// Each shaper receives the current context and returns a (possibly smaller) context

type ContextShaper = (context: AssembledContext) => Promise<AssembledContext>

const compactionPipeline: ContextShaper[] = [
  budgetReductionShaper,    // Stage 1: cheapest, runs first
  snipShaper,               // Stage 2
  microcompactShaper,       // Stage 3
  contextCollapseShaper,    // Stage 4
  autoCompactShaper,        // Stage 5: most expensive, last resort
]
```

#### 3.2 Stage Details

**Stage 1 — Budget Reduction**
```typescript
// Truncate any single tool result that exceeds MAX_TOOL_OUTPUT_TOKENS
// Uses the same pagination approach as void's MAX_FILE_CHARS_PAGE
async function budgetReductionShaper(ctx: AssembledContext): Promise<AssembledContext> {
  return ctx.map(message => {
    if (message.role !== 'tool') return message
    if (estimateTokens(message.content) > MAX_TOOL_OUTPUT_TOKENS) {
      return { ...message, content: message.content.slice(0, MAX_TOOL_OUTPUT_CHARS) + '\n...[truncated]' }
    }
    return message
  })
}
```

**Stage 2 — Snip (Temporal)**
```typescript
// Remove tool results that are older than RECENCY_WINDOW turns
// Keep: user messages, assistant text, recent tool results
// Drop: old tool_result messages (the model already acted on them)
async function snipShaper(ctx: AssembledContext): Promise<AssembledContext> {
  const recentBoundary = ctx.length - RECENCY_WINDOW
  return ctx.filter((message, idx) => {
    if (message.role !== 'tool_result') return true
    return idx >= recentBoundary
  })
}
```

**Stage 3 — Microcompact**
```typescript
// Detect and compress repeated similar tool calls
// e.g., 5 sequential read_file calls → inline summaries
async function microcompactShaper(ctx: AssembledContext): Promise<AssembledContext> {
  // Identify runs of same-tool results; replace with compact summary
  return collapseRepeatedToolRuns(ctx)
}
```

**Stage 4 — Context Collapse**
```typescript
// Summarize entire conversation spans that are far from the current focus
// Target: messages older than COLLAPSE_HORIZON turns
// Method: inject a [SUMMARY] message replacing N messages
async function contextCollapseShaper(ctx: AssembledContext): Promise<AssembledContext> {
  if (ctx.length < COLLAPSE_HORIZON) return ctx
  const olderMessages = ctx.slice(0, ctx.length - COLLAPSE_HORIZON)
  const summary = await summarizeSpan(olderMessages)   // cheap LLM call
  const recentMessages = ctx.slice(ctx.length - COLLAPSE_HORIZON)
  return [{ role: 'system', content: `[PREVIOUS CONTEXT SUMMARY]\n${summary}` }, ...recentMessages]
}
```

**Stage 5 — Auto-Compact (Semantic)**
```typescript
// Full semantic compression of entire history
// Triggered only when context is near the model's limit
// Uses a separate LLM call with a compaction system prompt
async function autoCompactShaper(ctx: AssembledContext): Promise<AssembledContext> {
  if (estimateTokens(ctx) < AUTOCOMPACT_THRESHOLD) return ctx
  const compressed = await this._llmMessageService.compress(ctx, COMPACTION_SYSTEM_PROMPT)
  return compressed
}
```

**Pipeline trigger logic:**
```typescript
// Run cheapest layers first, stop when context is small enough
async assemble(sessionId: string): Promise<AssembledContext> {
  let ctx = await this._loadRawContext(sessionId)
  for (const shaper of compactionPipeline) {
    if (estimateTokens(ctx) <= TARGET_TOKEN_BUDGET) break
    ctx = await shaper(ctx)
  }
  return ctx
}
```

**Bridged from paper:** Principle 5, Section 4.3 and 7.3 of the paper, and the direct quote: "The five-layer pipeline exists because no single compaction strategy addresses all types of context pressure."

---

### Phase 4 — Subagent System

**Goal:** Enable the orchestrator agent to delegate subtasks to isolated child agents. This unlocks long-horizon tasks that exceed a single context window.

**File:** `browser/subAgentService.ts`

#### 4.1 The AgentTool — Agent as a Tool

```typescript
// The key insight from the paper: subagents are dispatched through the
// SAME buildTool() factory as all other tools. There's no special path.
// A subagent is just a tool that happens to re-enter the queryLoop().

export const agentTool: InternalToolInfo = {
  name: 'delegate_to_agent',
  description: `Spawn a sub-agent to complete a well-defined, isolated subtask.
    The sub-agent runs with its own context window and returns only a summary.
    Use this when: (a) a task is large enough to overflow context, (b) a task
    is clearly separable from the current work, (c) parallel exploration is needed.`,
  params: {
    task: { description: 'Clear description of the task for the sub-agent.' },
    context: { description: 'Relevant context to pass to the sub-agent (be concise).' },
    tool_restrictions: { description: 'Optional. Comma-separated list of tools to restrict to.' }
  }
}
```

#### 4.2 Subagent Execution Protocol

```typescript
export class SubAgentService implements ISubAgentService {
  async spawnSubAgent(params: SubAgentParams): Promise<SubAgentResult> {
    const childSessionId = generateUuid()

    // 1. Create isolated context — child does NOT inherit parent context
    await this._sessionStorage.createChildSession(childSessionId, {
      parentSessionId: params.parentSessionId,
      taskSpec: params.task,
      inheritedContext: params.context,     // ONLY what parent explicitly passes
      toolRestrictions: params.toolRestrictions,
    })

    // 2. Run the queryLoop() for the child
    const childLoop = this._agentLoopService.queryLoop(childSessionId)
    for await (const event of childLoop) {
      // Stream child events to parent UI (shown in SubAgentTree)
      this._emitChildEvent(params.parentSessionId, childSessionId, event)
    }

    // 3. Generate summary — child transcript NEVER enters parent context
    const summary = await this._generateChildSummary(childSessionId)

    // 4. Store sidechain transcript
    await this._sessionStorage.finalizeChildSession(childSessionId)

    // 5. Return only the summary to parent
    return { summary, childSessionId }  // childSessionId for audit/drill-down
  }
}
```

#### 4.3 Sidechain Transcript Storage

```
sessions/
├── {parentSessionId}.jsonl          ← parent's full transcript
└── sidechains/
    ├── {childSessionId}.jsonl       ← child's full transcript (NOT in parent context)
    └── {childSessionId}.summary.md  ← what parent sees
```

**Bridged from paper:** Principle 12 (isolated subagent boundaries), Section 8 (subagent spawning), and the key constraint: "subagent spawning... re-entering the queryLoop() with an isolated context window and returning only a summary to the parent."

---

### Phase 5 — Session Storage Service

**Goal:** Give the agent persistent memory across IDE restarts. Enable resume, fork, and rewind operations.

**File:** `common/sessionStorageService.ts`

#### 5.1 JSONL Append-Only Format

```typescript
// Each line is one event — never modified, only appended
type TranscriptEntry =
  | { type: 'session_start'; sessionId: string; timestamp: string; workspaceUri: string }
  | { type: 'user_message'; messageId: string; content: string; timestamp: string }
  | { type: 'assistant_message'; messageId: string; content: string; reasoning?: string }
  | { type: 'tool_use'; toolCallId: string; name: string; params: RawToolParamsObj }
  | { type: 'tool_result'; toolCallId: string; result: string; durationMs: number }
  | { type: 'tool_denied'; toolCallId: string; reason: string }
  | { type: 'checkpoint'; checkpointId: string; fileSnapshots: FileSnapshot[] }
  | { type: 'compaction_event'; strategy: CompactionStrategy; tokensBefore: number; tokensAfter: number }
  | { type: 'subagent_delegation'; parentCallId: string; childSessionId: string; task: string }
  | { type: 'session_end'; reason: 'complete' | 'interrupted' | 'error'; summary?: string }
```

#### 5.2 Operations

```typescript
export interface ISessionStorageService {
  // Write
  append(sessionId: string, entry: TranscriptEntry): Promise<void>

  // Read
  loadSession(sessionId: string): Promise<TranscriptEntry[]>
  listSessions(workspaceUri: URI): Promise<SessionMeta[]>

  // Resume — reconstruct state from transcript
  resumeSession(sessionId: string): Promise<ReconstructedSession>

  // Fork — branch from any point (creates new sessionId)
  forkSession(sessionId: string, fromEntryIdx: number): Promise<string>

  // Rewind — return to last checkpoint
  rewindToCheckpoint(sessionId: string, checkpointId: string): Promise<void>
}
```

**Storage path pattern:** `{workspaceStoragePath}/agent/sessions/{sessionId}.jsonl`
**Sidechain path:** `{workspaceStoragePath}/agent/sessions/sidechains/{childSessionId}.jsonl`

**Bridged from paper:** Principle 6 (append-only durable state), Section 9 (session persistence), and the operations: "Resume and fork operations reconstruct session state from transcripts (conversationRecovery.ts)."

---

### Phase 6 — Agent Memory Service

**Goal:** File-based, version-controllable memory that the agent can read (and optionally write) to maintain context across sessions.

**File:** `common/agentMemoryService.ts`

#### 6.1 Four-Level Instruction Hierarchy

```
Priority (highest first):
┌─────────────────────────────────────────────────────────┐
│ Level 1: Managed Settings (in-IDE UI)                    │
│ GlobalSettings.aiInstructions + agentSettings            │
├─────────────────────────────────────────────────────────┤
│ Level 2: Workspace Root  .agent.md                       │
│ Project-wide agent instructions (commit to git)          │
├─────────────────────────────────────────────────────────┤
│ Level 3: Directory  {dir}/.agent.md                      │
│ Per-package or per-domain instructions                   │
├─────────────────────────────────────────────────────────┤
│ Level 4: Auto-Memory  .agent.memory.jsonl                │
│ Entries the agent writes itself during sessions          │
└─────────────────────────────────────────────────────────┘
```

#### 6.2 Auto-Memory Write Tool

```typescript
// The agent can write to its own memory using a dedicated tool
export const agentMemoryTool: InternalToolInfo = {
  name: 'write_memory',
  description: `Write a persistent memory entry that will be injected into future sessions.
    Use this to remember: project conventions, user preferences, architectural decisions,
    or anything that would be useful to recall without re-discovery.`,
  params: {
    key: { description: 'Short identifier for this memory.' },
    content: { description: 'The memory content (concise, <200 chars).' },
    scope: { description: '"workspace" | "directory" — where to store.' }
  }
}
```

#### 6.3 Memory Loading in Context Assembly

```typescript
async loadMemoryHierarchy(currentFileUri?: URI): Promise<string> {
  const entries: string[] = []

  // Level 1: IDE settings
  entries.push(this._settingsService.state.globalSettings.aiInstructions)

  // Level 2: Workspace .agent.md
  const workspaceRoot = this._workspaceService.getWorkspace().folders[0]?.uri
  const rootMd = await this._safeReadFile(URI.joinPath(workspaceRoot, '.agent.md'))
  if (rootMd) entries.push(rootMd)

  // Level 3: Directory .agent.md files (walk up from current file)
  if (currentFileUri) {
    const dirEntries = await this._walkDirectoryMemory(currentFileUri)
    entries.push(...dirEntries)
  }

  // Level 4: Auto-memory entries
  const autoMemory = await this._loadAutoMemoryEntries(workspaceRoot)
  entries.push(...autoMemory)

  return entries.filter(Boolean).join('\n\n---\n\n')
}
```

**Bridged from paper:** Principle 11 (transparent file-based configuration and memory), Section 7.2 (CLAUDE.md + memory subsystem): "four-level instruction hierarchy... plus auto-memory entries that Claude writes during conversations."

---

### Phase 7 — Hook Pipeline Service

**Goal:** Allow external scripts and IDE extensions to intercept the agent loop at well-defined lifecycle points.

**File:** `browser/hookPipelineService.ts`

#### 7.1 Hook Event Types (14 events, 5 safety-focused)

```typescript
// common/hookTypes.ts
export type HookEventType =
  // ── Safety hooks (5) — can block ──────────────────────────────
  | 'PreToolUse'          // Before tool validation — can block or rewrite params
  | 'PostToolUse'         // After tool result — can annotate or transform result
  | 'OnDeniedAction'      // When permission gate denies — can escalate
  | 'OnContextCompact'    // Before compaction — can veto or inject
  | 'PreShellExecution'   // Before shell command — last safety gate

  // ── Lifecycle hooks (9) — observational + orchestration ───────
  | 'OnSessionStart'
  | 'OnSessionEnd'
  | 'OnModelCall'          // Before LLM API call — can modify system prompt
  | 'OnModelResponse'      // After LLM response — can inspect/log
  | 'OnSubAgentSpawn'      // Before child agent creation
  | 'OnSubAgentComplete'   // After child agent returns
  | 'OnCheckpoint'         // After checkpoint is written
  | 'OnError'              // On any unrecoverable error
  | 'OnLoopIteration'      // Once per loop cycle — for monitoring
```

#### 7.2 Hook Registration

```typescript
export interface IHookPipelineService {
  // Register a hook handler
  register(event: HookEventType, handler: HookHandler): IDisposable

  // Run PreToolUse — returns possibly-modified tool or block decision
  runPreToolUse(tool: ToolCall): Promise<HookResult<ToolCall>>

  // Run PostToolUse — returns possibly-annotated result
  runPostToolUse(tool: ToolCall, result: ToolResult): Promise<HookResult<ToolResult>>
}

type HookResult<T> =
  | { action: 'allow'; value: T }
  | { action: 'block'; reason: string }
  | { action: 'rewrite'; value: T; annotation?: string }
```

#### 7.3 Example Hook: Auto-test-runner

```typescript
// Run tests automatically after any file edit
hookPipelineService.register('PostToolUse', async (tool, result) => {
  if (tool.name !== 'edit_file' && tool.name !== 'rewrite_file') {
    return { action: 'allow', value: result }
  }
  const testResult = await runRelatedTests(tool.params.uri)
  return {
    action: 'rewrite',
    value: { ...result, content: result.content + `\n\n[Test results: ${testResult}]` },
    annotation: 'test_runner_hook'
  }
})
```

**Bridged from paper:** Principle 4 (externalized programmable policy), Section 6 hook pipeline — "A hook pipeline spanning 27 event types can block, rewrite, or annotate tool requests; of these, 5 are safety-related while the remaining 22 serve lifecycle and orchestration purposes."

---

### Phase 8 — Extensibility Layer

**Goal:** Four composable extension mechanisms at different context costs.

#### 8.1 Four Mechanisms

| Mechanism | Context Cost | Who Registers | Purpose |
|---|---|---|---|
| **Skills** | Low (system prompt) | `.agent-skills.md` file | Predefined task templates ("write a test", "refactor to SOLID") |
| **Hooks** | Near-zero | `hookPipelineService.register()` | Intercept lifecycle events (Phase 7) |
| **MCP** | Medium (tool schemas) | MCP server | External tool providers (already in Void) |
| **Plugins** | Variable | `agentExtensibilityService.registerPlugin()` | First-class tool + hook bundles |

#### 8.2 Skills System

```markdown
<!-- .agent-skills.md in workspace root -->

## write-test
When asked to write a test, always:
1. Read the source file first
2. Check for an existing test file at `{src}.test.ts`
3. Follow the patterns in CONTRIBUTING.md#testing
4. Run `npm test -- --testPathPattern={filename}` to verify

## refactor-to-solid
When refactoring, apply SOLID principles:
1. Single responsibility: each class/function does one thing
2. Always add a JSDoc comment explaining the change
3. Update all call sites in the same session
```

#### 8.3 Plugin API

```typescript
export interface AgentPlugin {
  name: string;
  version: string;
  tools?: InternalToolInfo[];           // Additional tools to register
  hooks?: {
    event: HookEventType;
    handler: HookHandler;
  }[];
  systemPromptAddition?: string;        // Appended to system prompt
  contextCost: 'low' | 'medium' | 'high';  // Guides lazy loading
}

// Registration
agentExtensibilityService.registerPlugin(myPlugin)
```

**Bridged from paper:** Principle 9 (composable multi-mechanism extensibility), Section 6 — "The extension architecture provides configurability at multiple levels of context cost."

---

### Phase 9 — Agent Panel UI

**Goal:** A React-based sidebar panel that makes the agent loop's internal state visible and controllable.

**File:** `browser/react/src/agent-panel/AgentPanel.tsx`

#### 9.1 UI Components

**AgentLoopVisualizer** — Real-time loop state rendering:
```
● Assembling context...        [650 / 200,000 tokens]
● Calling claude-sonnet-4-6...  [streaming]
● Tool call: edit_file
  └─ src/auth/login.ts          [awaiting approval]
    [✓ Approve]  [✗ Deny]  [○ View diff]
● Tool result: ✓ Change applied, 0 lint errors
● Tool call: run_command
  └─ npm test -- login.test.ts  [auto-approved]
● Test output: ✓ 3 passed
```

**SubAgentTree** — Delegation hierarchy:
```
▼ Main agent  [iteration 12]
  ├─ ✓ Sub-agent: "Refactor auth module"  [complete, 8 iterations]
  └─ ● Sub-agent: "Update all call sites"  [running, iter 3]
```

**ContextBudgetBar** — Token usage with compaction indicators:
```
Context: ████████████████░░░░  82% (164k / 200k tokens)
                        ^ Autocompact will trigger here
```

**CheckpointTimeline** — Visual rollback UI:
```
◉─────◉─────◉─────◉─────●
│     │     │     │      current
│     │     │     └── edit_file: login.ts (5 min ago)
│     │     └──────── rewrite_file: session.ts (12 min ago)
│     └────────────── user: "fix the auth bug" (20 min ago)
└──────────────────── session start (25 min ago)
        [Rewind to here]
```

---

## Part V — Integration with Void's Existing Infrastructure

The `agentic` module deliberately reuses Void's existing services rather than duplicating them:

| Void Service | How `agentic` Uses It |
|---|---|
| `IToolsService` | `AgentLoopService` calls `toolsService.callTool` exactly as `chatThreadService` does today |
| `ITerminalToolService` | Reused directly; `agentSandboxChannel` wraps it with restrictions |
| `ILLMMessageService` | `AgentLoopService` calls this for model calls + compaction LLM calls |
| `IMCPService` | MCP tools registered into the same `assembleToolPool()` at session start |
| `IVoidSettingsService` | `PermissionGateService` reads `autoApprove` settings as initial trust profile |
| `IEditCodeService` | `PostToolUse` hook can trigger diff review via existing edit service |
| `IVoidModelService` | Context gathering reuses Monaco model cache |
| `IVoidSCMService` | Checkpoints can trigger git operations via existing SCM service |

**Registration pattern** (mirrors `void.contribution.ts`):

```typescript
// agentic.contribution.ts
import './agentLoopService.js'
import './permissionGateService.js'
import './subAgentService.js'
import './hookPipelineService.js'
import './agentPanelService.js'

// Register agentic panel as a workbench view
Registry.as<IViewsRegistry>(ViewExtensions.ViewsRegistry).registerViews([{
  id: AGENTIC_PANEL_VIEW_ID,
  name: localize('agentic.panel', 'Agent'),
  ctorDescriptor: new SyncDescriptor(AgentPanelPane),
  containerIcon: agentIcon,
}], VIEW_CONTAINER)
```

---

## Part VI — Implementation Phasing & Priority

### Recommended Execution Order

| Phase | Module | Effort | Value | Dependency |
|---|---|---|---|---|
| 1 | Core Agent Loop (state machine) | 2 weeks | Critical | None |
| 2 | Permission Gate (5 modes + deny-first) | 1.5 weeks | Critical | Phase 1 |
| 5 | Session Storage (JSONL + resume) | 1 week | High | Phase 1 |
| 3 | Context Compaction (5 stages) | 2 weeks | High | Phase 1, 5 |
| 6 | Agent Memory (.agent.md hierarchy) | 0.5 weeks | Medium | Phase 5 |
| 7 | Hook Pipeline (14 event types) | 1 week | Medium | Phase 1, 2 |
| 4 | Subagent System (delegation + sidechains) | 2 weeks | High | Phases 1–7 |
| 9 | Agent Panel UI | 2 weeks | High | All phases |
| 8 | Extensibility (skills + plugins) | 1 week | Medium | Phases 6, 7 |

**Total estimate: ~13 weeks for full implementation**

**MVP (Phases 1 + 2 + 5):** 4.5 weeks to a production-grade, safely bounded, persistent agent loop.

---

## Part VII — Key Architectural Decisions

### Decision 1: Model reasons freely, harness enforces rigidly

The paper's most important insight: "only about 1.6% of Claude Code's codebase constitutes AI decision logic, with the remaining 98.4% being operational infrastructure." In `agentic`, this means:

- The LLM never directly calls filesystem/shell/network functions
- Every `tool_use` block the model emits is parsed, validated, permission-checked, hook-intercepted, and sandboxed by the harness before any side effect occurs
- The model's only interface to the outside world is the structured `tool_use` protocol

### Decision 2: Single queryLoop() regardless of surface

The `AgentLoopService.queryLoop()` runs identically whether triggered from:
- The Agent Panel sidebar
- A keyboard shortcut (`Ctrl+Shift+A`)
- A programmatic API call (for testing/scripting)
- A subagent delegation

Only rendering and interaction vary per surface.

### Decision 3: Append-only everything

Session transcripts are never modified after writing. All "rollback" operations work by forking from a prior checkpoint, not by deleting entries. This gives a complete audit trail and supports the agent's own recovery ("what did I do that led here?").

### Decision 4: Context is the binding constraint

Every architectural decision is subordinate to context window management. Lazy-load tool schemas. Return summaries from subagents, not transcripts. Compact aggressively. The 5-layer pipeline runs before every single model call, not just when overflow is imminent.

### Decision 5: No explicit planning graph

Consistent with the paper's "minimal scaffolding" principle, `agentic` does not implement LangGraph-style state machines, explicit task trackers, or planning nodes. The model plans inside its reasoning. The harness provides a rich operational environment for that reasoning to act on safely.

---

## Appendix — File-by-File Reference

### `browser/agentLoopService.ts`
- `IAgentLoopService` interface
- `queryLoop(sessionId): AsyncGenerator<AgentLoopEvent>` — the while-loop
- `startSession(task, opts): Promise<string>` — creates session, kicks off loop
- `pauseSession(sessionId)` / `resumeSession(sessionId)` / `cancelSession(sessionId)`

### `browser/permissionGateService.ts`
- `IPermissionGateService` interface
- `evaluate(request): Promise<PermissionDecision>` — deny/ask/allow
- `updateTrustProfile(sessionId, decision)` — tracks trust trajectory
- `suggestModeUpgrade(sessionId): PermissionMode | null`

### `common/contextCompactionService.ts`
- `IContextCompactionService` interface
- `assemble(sessionId): Promise<AssembledContext>` — runs 5-stage pipeline
- `estimateTokens(context): number` — fast token estimation
- `forceCompact(sessionId, strategy): Promise<void>` — manual trigger

### `browser/subAgentService.ts`
- `ISubAgentService` interface
- `spawnSubAgent(params): Promise<SubAgentResult>` — creates child, runs, returns summary
- `getChildSessions(parentSessionId): ChildSessionMeta[]`

### `common/sessionStorageService.ts`
- `ISessionStorageService` interface
- `append(sessionId, entry): Promise<void>`
- `loadSession(sessionId): Promise<TranscriptEntry[]>`
- `resumeSession(sessionId): Promise<ReconstructedSession>`
- `forkSession(sessionId, fromIdx): Promise<string>`
- `rewindToCheckpoint(sessionId, checkpointId): Promise<void>`

### `common/agentMemoryService.ts`
- `IAgentMemoryService` interface
- `loadMemoryHierarchy(currentFileUri?): Promise<string>` — merged hierarchy
- `writeAutoMemory(key, content, scope): Promise<void>`
- `listAutoMemoryEntries(scope): Promise<MemoryEntry[]>`

### `browser/hookPipelineService.ts`
- `IHookPipelineService` interface
- `register(event, handler): IDisposable`
- `runPreToolUse(tool): Promise<HookResult<ToolCall>>`
- `runPostToolUse(tool, result): Promise<HookResult<ToolResult>>`
- `emit(event, payload): Promise<void>`

### `common/agentExtensibilityService.ts`
- `IAgentExtensibilityService` interface
- `registerPlugin(plugin): IDisposable`
- `loadSkills(workspaceUri): Promise<Skill[]>`
- `getRegisteredTools(): InternalToolInfo[]`

---

*This document was generated from live analysis of the Void codebase (voideditor/void @ HEAD) and the
architectural analysis in arXiv:2604.14228 — "Dive into Claude Code: The Design Space of Today's and Future AI Agent Systems."*
