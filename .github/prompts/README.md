# `/task` — VS Code Setup & Use

You have one command. You use it for everything. This is the setup and use guide.

## What's in this repo (the only 4 files that matter)

| File | Purpose |
|---|---|
| `.github/copilot-instructions.md` | The always-on bootstrap. Defines identity, invariant principles, and points non-trivial work to `/task` without creating a competing workflow. |
| `.github/prompts/task.prompt.md` | The single slash command. Codifies the full Phase 0 → Phase 8 workflow with live Codebase Index, linkage tracing, and a strict low-level code quality bar. |
| `.github/prompts/exemplars.md` | 11 worked solutions to hard problems across SDE, AI engineering, data science, LLM engineering, and framework migration. Knowledge-transfer canon — `task.prompt.md` references this for matching patterns. |
| `AGENTS.md` (symlink) | Same as `copilot-instructions.md`; gives other agents (Copilot Cloud Agents, Cursor) the same instructions. Optional but harmless. |

That's it. No specialist commands. No fragmentation. **One workflow, one command, one set of exemplars.**

`task.prompt.md` contains Markdown links to both `copilot-instructions.md` and `exemplars.md`, so VS Code/Copilot can pull the required context automatically. You should not need to manually attach `exemplars.md` when the files are in the expected repo-root locations.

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

In VS Code 1.108+, prompt files are **on by default** — you don't need to enable them. You only need a reasonable agent request ceiling so `/task` has enough room for real work without encouraging waste.

Open `settings.json` (`Cmd+Shift+P` → **Preferences: Open User Settings (JSON)**) and add just these:

```json
{
  "chat.agent.maxRequests": 25,
  "github.copilot.chat.codeGeneration.useInstructionFiles": true,
  "chat.useAgentsMdFile": true
}
```

- **`chat.agent.maxRequests: 25`** — balanced default. Enough for most feature, refactor, UI, and bug-fix tasks while limiting runaway loops.
- Use **50 only for large migrations / production incidents / deep cross-module refactors** where many files must be read and verified.
- `github.copilot.chat.codeGeneration.useInstructionFiles: true` — loads `.github/copilot-instructions.md` on every turn. Default is on, but explicit is safer across versions.
- `chat.useAgentsMdFile: true` — loads `AGENTS.md` too. Default is on; explicit for safety.

You can ignore any older guides telling you to set `chat.promptFiles: true` — that setting was retired; prompt files are always enabled now.

### Step 4. Verify it's loaded — using the diagnostic commands (not by typing `/`)

The slash-menu UI is the worst place to verify because it's affected by mode, focus, version-quirks, and timing. Use the explicit command palette commands instead — they are deterministic:

1. **Reload the window** (`Cmd+Shift+P` → **Developer: Reload Window**). Mandatory after editing `settings.json`.

2. **Run** `Cmd+Shift+P` → **Chat: Configure Prompt Files**.

   This opens a picker listing **every prompt file VS Code has discovered**, regardless of mode or chat state.
   - If `task` is in the list → the file is loaded correctly. Skip to Step 5.
   - If `task` is **not** in the list → the file isn't being discovered. Go to the diagnostic checklist below.

3. **For parse errors**, right-click anywhere in the **Chat view** → **Diagnostics**.
   This shows a panel with every customization (prompt files, instructions files, agents) and any parse / load errors. If `task.prompt.md` has a YAML frontmatter issue, this is where it shows up.

4. **To actually run /task without using the slash menu** (this works regardless of mode and slash discoverability):
   `Cmd+Shift+P` → **Chat: Run Prompt** → pick `task` → type your request when prompted.

   This is the bulletproof invocation. Use it if the slash menu is misbehaving.

5. **Once you've confirmed `task` is discovered**, *then* try the slash menu: open Copilot Chat, switch to **Agent** mode (top of the chat panel — Ask / Edit / Agent dropdown), type `/ta` in the input. `task` should autocomplete.

### Diagnostic checklist — if `Chat: Configure Prompt Files` doesn't list `task`

Walk these in order; stop at the first one that's wrong:

1. **Does `Chat: Configure Prompt Files` exist as a command at all?** If `Cmd+Shift+P` shows no such command, your Copilot Chat extension is too old. Update it: Extensions panel → GitHub Copilot Chat → Update. Restart.

2. **Is the file at the exact path `.github/prompts/task.prompt.md` in the workspace root?** Open a terminal in VS Code (`` Ctrl+` ``) and run:
   ```bash
   ls -la .github/prompts/task.prompt.md
   ```
   The path matters precisely:
   - Must be `.github/` (with the leading dot, lowercase).
   - Must be `prompts/` (plural, lowercase, *not* `prompt/` or `copilot-prompts/`).
   - Must be `.prompt.md` (the double extension is required; `task.md` won't work).
   - The folder you opened in VS Code must be the **repo root**. If you opened a subfolder, `.github/` is invisible from the workspace's perspective. Check: `File → Open Recent` — confirm the open folder is the repo root, not a subdir.

3. **Try a trivial test file** to isolate whether the issue is the feature or `task.prompt.md` specifically. Create `.github/prompts/hello.prompt.md` with exactly:
   ```
   ---
   description: 'test'
   agent: 'agent'
   ---
   Say hello.
   ```
   Reload window. Re-run `Chat: Configure Prompt Files`.
   - If `hello` shows but `task` doesn't → it's a parse error specific to `task.prompt.md`. Open it and verify the first 5 lines are exactly:
     ```
     ---
     description: '...'
     argument-hint: '...'
     agent: 'agent'
     ---
     ```
     Pay attention to: real ASCII dashes (`---`, not em-dashes), straight quotes (`'`, not curly `'`), no leading whitespace before `---`.
   - If `hello` *also* doesn't show → the feature itself isn't discovering anything. Check the workspace folder (#2 above) or whether your org disabled customizations.

4. **Org policy lock-out.** Some Copilot Business / Enterprise orgs disable customizations. Test: `Cmd+Shift+P` → **Chat: New Prompt File**. If that command errors with a policy message or is missing, your org has blocked it. You'd need IT to enable customizations, or use the manual-attach fallback below.

5. **Settings conflict.** If you previously set `chat.promptFilesLocations` to something invalid, it can poison the discovery. Open Settings JSON and **remove** any `chat.promptFilesLocations` entry — the default `.github/prompts/` works without it.

### Emergency fallback only — manual attach

You should **not** need this in a normal VS Code setup. Use this only if your Copilot extension version or organization policy prevents prompt files from loading at all:

1. Copilot Chat → **Agent** mode.
2. Click the paperclip / **Add Context** icon in the chat input.
3. Pick **Files & Folders** → select `.github/prompts/task.prompt.md`.
4. *Also* attach `.github/copilot-instructions.md` (so the Operating Manual is in scope).
5. Type your task description as plain English.
6. Send.

The model reads the attached files as system context. Behavior is identical to `/task`; you just lose the slash-command sugar.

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
  • Detected framework/dependency versions and compatible APIs
  • Naming/import/docstring/logging/config/style conventions to match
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
          ENGAGING style mimicry visible: it cites nearby repo examples
          and follows their naming, imports, NumPy docstrings, config,
          SOLID boundaries, logging, domain errors, UI/backend patterns.
          For app work: runnable application surface before broad tests.
          Non-empty diff proof captured after every claimed edit.
          Actual command outputs captured.

Phase 7 — 8-pass self-review (correctness, hallucination, completeness,
          regression, tests, performance, security, conventions)

Phase 8 — Terse hand-off (route, summary, final fresh index, changes,
          diff proof, verification with command outputs, risks, follow-ups)
```

Skim the early phases for sanity-check. Read the **Diff proof** section carefully. If it claims files changed but shows no concrete changed snippet, treat the response as failed. Verify the captured command outputs are real (you'll see actual `pnpm test` / `pytest` stdout, not just "tests pass").

---

## What's *not* in this setup (intentionally)

- **No specialist commands** (`/plan`, `/debug`, `/perf`, etc.). `/task` self-classifies and runs the appropriate phases internally.
- **No external scripts, no MCP, no plugins.** Just Markdown files Copilot reads natively.
- **No magic.** The whole system is the Operating Manual + the prompt file + the exemplars. You can read every line. You can edit any line.

---

## Common issues

**`/task` not showing in the slash menu.**
→ See the full diagnostic checklist at the end of Step 4 above. The #1 cause is *not being in Agent mode*; the #2 cause is missing `chat.promptFiles: true` in settings.

**The response stops mid-task.**
→ You hit `chat.agent.maxRequests`. Raise from 25 to 50 only for genuinely large tasks. If a small task hits the limit, the model is looping wastefully — tell it to apply the adaptive budget and produce the smallest verified change.

**The codebase index looks shallow / hallucinated.**
→ The model didn't actually read enough files. Push back: "go back to Phase 2 — your File Index doesn't quote the actual files. Re-read." Or attach the files explicitly with `#file:`.

**The verification step lists "tests: pass" with no command output.**
→ The model is bluffing. Push back: "show me the actual stdout of the test command you ran." Or run the tests yourself.

**It produced placeholder code (`# ... rest unchanged`, `// TODO`).**
→ The Operating Manual forbids this; the prompt forbids this. If it slips through, push back: "the operating manual forbids placeholders. Produce the complete file."

**It said it changed a file, but the file did not change.**
→ This is now explicitly forbidden by the `No diff, no change, no claim` rule. Push back: "NO-OP EDIT DETECTED. Re-run Phase 6, verify a non-empty diff, and do not claim completion until the workspace diff proves the change."

**It starts writing tests/CI before the app exists.**
→ Push back: "Follow Rule 11. Complete the requested runnable app surface first, then run app-start/navigation/style verification, then targeted tests."

**It uses framework APIs that don't exist in your installed version.**
→ Push back: "Re-run Phase 2. Detect dependency versions from manifests/lock files and use only APIs compatible with those versions."

**It ignores your ENGAGING code style.**
→ Push back: "Re-run Phase 2 §H and Phase 6. First cite nearby repo examples, then mimic the ENGAGING style: snake_case functions, PascalCase classes, UPPER_CASE constants, NumPy docstrings, grouped imports, externalized config, SOLID boundaries, domain errors, repo logger, UI/backend patterns, and anti-vibe-coding verification."

---

## When to add or modify exemplars

Add a new exemplar to `exemplars.md` when:

- You repeatedly do a kind of task that none of the 11 cover well.
- You hit a class of bug or design problem in your work whose senior reasoning would transfer.

Edit existing exemplars when:

- The model produces output that misses a subtlety the exemplar should have taught.
- A teaching point feels generic — replace with the *specific* move that catches the bug.

Treat `exemplars.md` as a living team artifact. Every "I wish the model had done X" is a candidate teaching point.
