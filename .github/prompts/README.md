# `/task` — VS Code Setup & Use

You have one command. You use it for everything. This is the setup and use guide.

## What's in this repo (the only 4 files that matter)

| File | Purpose |
|---|---|
| `.github/copilot-instructions.md` | The Operating Manual. Always-on. Defines the senior-engineer principles, workflow, and quality bar. Loaded by Copilot automatically. |
| `.github/prompts/task.prompt.md` | The single slash command. Codifies the full Phase 0 → Phase 8 workflow with live Codebase Index, linkage tracing, and a strict low-level code quality bar. |
| `.github/prompts/exemplars.md` | 10 worked solutions to hard problems across SDE, AI engineering, data science, and LLM engineering. Knowledge-transfer canon — `task.prompt.md` references this for matching patterns. |
| `AGENTS.md` (symlink) | Same as `copilot-instructions.md`; gives other agents (Copilot Cloud Agents, Cursor) the same instructions. Optional but harmless. |

That's it. No specialist commands. No fragmentation. **One workflow, one command, one set of exemplars.**

---

## VS Code setup (one-time, ~5 minutes)

### Step 1. Confirm Copilot Chat is installed and signed in

- Install the **GitHub Copilot** + **GitHub Copilot Chat** extensions from the VS Code marketplace.
- Sign in with your organization's Copilot account.
- Confirm the chat panel opens with `Ctrl/Cmd + Alt + I`.

### Step 2. Drop the `.github/` folder into your repo

Copy the `.github/copilot-instructions.md` and the entire `.github/prompts/` folder into the root of any repo where you want `/task` to work.

If you want it available **globally** across every repo without copying:

1. Save `task.prompt.md` and `exemplars.md` somewhere persistent, e.g. `~/.copilot/prompts/`.
2. Save `copilot-instructions.md` as `~/.copilot/instructions/senior-engineer.instructions.md` and prepend YAML frontmatter so it applies everywhere:
   ```markdown
   ---
   applyTo: "**"
   ---
   ```
3. Open VS Code → `Cmd+Shift+P` → **Preferences: Open User Settings (JSON)** — add:
   ```json
   {
     "chat.promptFilesLocations": {
       "/Users/aindrilkar/.copilot/prompts": true
     },
     "chat.instructionsFilesLocations": {
       "/Users/aindrilkar/.copilot/instructions": true
     }
   }
   ```
4. Reload VS Code. `/task` now appears in every workspace.

### Step 3. Add the required settings

Open `settings.json` (`Cmd+Shift+P` → Preferences: Open User Settings (JSON)) and add:

```json
{
  "github.copilot.chat.codeGeneration.useInstructionFiles": true,
  "chat.useAgentsMdFile": true,
  "chat.includeApplyingInstructions": true,
  "chat.includeReferencedInstructions": true,
  "chat.agent.maxRequests": 50,
  "chat.tools.autoApprove": false
}
```

- `useInstructionFiles` / `useAgentsMdFile` / `includeApplyingInstructions` — make sure the Operating Manual loads on every chat turn.
- `includeReferencedInstructions` — lets `task.prompt.md` pull in `exemplars.md` when referenced.
- `chat.agent.maxRequests: 50` — **critical**. `/task` does many internal file reads, searches, and command runs during its loop. Without this raised, the loop hits the per-turn ceiling and stops mid-task.
- `autoApprove: false` — you stay in control of destructive operations the agent might attempt.

### Step 4. Verify it's loaded

1. Reload VS Code (`Cmd+Shift+P` → "Reload Window").
2. Open Copilot Chat.
3. Switch to **Agent** mode (mode picker at the top of the chat panel — must be Agent, not Ask or Edit).
4. Type `/` — you should see `task` in the suggestions.
5. Run any small request via `/task`. In the response, expand the **References** section. You should see:
   - `copilot-instructions.md`
   - `task.prompt.md`

If both are listed → setup is correct. If not, double-check file paths and the settings above.

---

## How to use `/task`

### The shape of every invocation

```
/task <plain-English description of what you want done>
```

Attach context where helpful — Copilot supports:

- `#file:path/to/file` — pin a specific file.
- `#selection` — the currently selected code.
- `#codebase` — semantic search across the workspace.
- `#changes` — staged / recent git changes.
- `#symbol:Name` — a named function / class / type.
- `#problems` — the current diagnostics.
- `#testFailure` — recent failing tests.

### Real examples

```
/task add a partial-refunds endpoint to the payments service. should support refunding any
amount up to the original order total, only for orders in the last 90 days. must be idempotent
across client retries.
```

```
/task customers report ~50 double-charges in the last 24h. find and fix. last deploy was 36h ago.
production is bleeding. #file:src/services/payment.ts #changes
```

```
/task refactor OrderService.calculateDiscount into a DiscountStrategy interface with
implementations for the existing rule set. zero behavior change.
#file:src/services/OrderService.ts
```

```
/task /checkout p99 is 3.2s, slo is 500ms. find the dominant cost and fix it.
peak load 200 qps. #codebase
```

```
/task split the users table into users (auth) + user_profiles (everything else). 200M rows,
zero downtime, rolling deploy, each step reversible.
```

```
/task build a code-review assistant trained on our 5 years of merged PRs. decide whether to
fine-tune, use rag, or both. build the eval first.
```

### Pick the model

In the chat panel's model picker:

- **GPT-5 mini** — preferred. Has reasoning. Counts as unlimited on most Copilot tiers. Set reasoning effort to **high** if exposed.
- **GPT-4o** — fallback. Older but still works.
- A premium model (Sonnet, Opus, GPT-5 full) — use only for genuinely hard reasoning moments when mini visibly struggles. Save your premium budget.

`/task` works on any of them. The harder the model, the better the output — but the workflow + exemplars + Operating Manual close most of the gap when only mini is available.

---

## What to expect on a typical `/task` response

The response will be **long**. That's by design. You will see, roughly in this order:

```
Route: [the classification + matching exemplar(s)]

Phase 1 — Problem
  • Restated goal, sub-problems, assumptions
  • Clarifying questions (only if material — at most 3)

Phase 2 — Codebase Index (live, with quoted evidence)
  • File Index | Symbol Index | Type Index | Call Graph | Data Flow |
    Ownership | Invariants | Conventions
  • Linkage Trace for every symbol it intends to touch
  • Evidence pack (quoted snippets from real files)

Phase 3 — Contract, data model, failure modes (≥5), blast radius

Phase 4 — ≥2 alternatives, chosen approach + rationale,
          implementation sketch with complexity targets

Phase 5 — Multi-persona critique (reviewer / on-call / next-maintainer /
          security / perf) + adversarial probes + pre-mortem.
          Plan revised and re-critiqued if needed.

Phase 6 — Atomic implementation steps with verify-as-you-go.
          §6.4 quality bar visible (complexity, concurrency,
          cancellation, idempotency, errors, observability annotated).
          Actual command outputs captured.

Phase 7 — 8-pass self-review (correctness, hallucination, completeness,
          regression, tests, performance, security, conventions)

Phase 8 — Terse hand-off (route, summary, final fresh index, changes,
          verification with command outputs, risks, follow-ups)
```

Skim the early phases for sanity-check. Read the diff carefully. Verify the captured command outputs are real (you'll see actual `pnpm test` / `pytest` stdout, not just "tests pass").

---

## What's *not* in this setup (intentionally)

- **No specialist commands** (`/plan`, `/debug`, `/perf`, etc.). `/task` self-classifies and runs the appropriate phases internally.
- **No external scripts, no MCP, no plugins.** Just Markdown files Copilot reads natively.
- **No magic.** The whole system is the Operating Manual + the prompt file + the exemplars. You can read every line. You can edit any line.

---

## Common issues

**`/task` not showing in the slash menu.**
→ Check that you're in **Agent** mode (not Ask or Edit). Check the file is at `.github/prompts/task.prompt.md` in the repo root (or that the global path is configured per Step 2). Reload VS Code.

**The response stops mid-task.**
→ You hit `chat.agent.maxRequests`. Raise the limit further; `/task` is heavy by design.

**The codebase index looks shallow / hallucinated.**
→ The model didn't actually read enough files. Push back: "go back to Phase 2 — your File Index doesn't quote the actual files. Re-read." Or attach the files explicitly with `#file:`.

**The verification step lists "tests: pass" with no command output.**
→ The model is bluffing. Push back: "show me the actual stdout of the test command you ran." Or run the tests yourself.

**It produced placeholder code (`# ... rest unchanged`, `// TODO`).**
→ The Operating Manual forbids this; the prompt forbids this. If it slips through, push back: "the operating manual forbids placeholders. Produce the complete file."

---

## When to add or modify exemplars

Add a new exemplar to `exemplars.md` when:

- You repeatedly do a kind of task that none of the 10 cover well.
- You hit a class of bug or design problem in your work whose senior reasoning would transfer.

Edit existing exemplars when:

- The model produces output that misses a subtlety the exemplar should have taught.
- A teaching point feels generic — replace with the *specific* move that catches the bug.

Treat `exemplars.md` as a living team artifact. Every "I wish the model had done X" is a candidate teaching point.
