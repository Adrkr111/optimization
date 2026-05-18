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

Open `settings.json` (`Cmd+Shift+P` → **Preferences: Open User Settings (JSON)**) and add:

```json
{
  "chat.promptFiles": true,
  "chat.promptFilesRecommendations": {},
  "github.copilot.chat.codeGeneration.useInstructionFiles": true,
  "chat.instructionsFilesLocations": {
    ".github/instructions": true,
    ".github": true
  },
  "chat.useAgentsMdFile": true,
  "chat.agent.maxRequests": 50,
  "chat.tools.autoApprove": false
}
```

What each setting does — **`chat.promptFiles: true` is non-negotiable; without it nothing else matters**:

- **`chat.promptFiles: true`** — the master switch. Turns on the *prompt files* feature, which is what makes `.prompt.md` files appear as `/<name>` slash commands. **If `/task` doesn't show up, this is why 95% of the time.**
- `chat.promptFilesRecommendations: {}` — silences the "we recommend these prompt files" popup; harmless.
- `github.copilot.chat.codeGeneration.useInstructionFiles: true` — loads `.github/copilot-instructions.md` on every chat turn.
- `chat.instructionsFilesLocations` — extra hint to VS Code about where the Operating Manual lives. Belt-and-suspenders with the above.
- `chat.useAgentsMdFile: true` — also loads `AGENTS.md` (defense in depth across Copilot variants).
- `chat.agent.maxRequests: 50` — **critical for /task to finish**. `/task` does many internal file reads, searches, and command runs. The default ceiling (15) cuts it off mid-task. 50 is comfortable; 100 if you're feeling generous.
- `chat.tools.autoApprove: false` — you stay in control of destructive operations the agent might attempt.

### Step 4. Verify it's loaded

1. Reload VS Code (`Cmd+Shift+P` → **Developer: Reload Window**).
2. Open Copilot Chat (`Ctrl/Cmd + Alt + I`).
3. Switch to **Agent** mode (mode picker at the top of the chat panel — must be **Agent**, not Ask or Edit; this is the most common reason `/task` doesn't appear).
4. Type `/` in the chat input — you should see `task` in the suggestion list.
5. Run any small request via `/task` (e.g., `/task explain what this repo does`). In the response, expand the **References** section. You should see:
   - `copilot-instructions.md`
   - `task.prompt.md`

If both are listed → setup is correct.

### If Step 4 fails — run this diagnostic checklist in order

The setup has *no fewer* than 6 moving parts. Walk them top to bottom:

1. **Are you in Agent mode?** Mode picker is at the top of the Copilot Chat panel. Choices are typically **Ask** / **Edit** / **Agent**. Prompt files only attach as slash commands in **Agent** mode. This is the #1 reason `/task` doesn't show up.

2. **Is `chat.promptFiles: true` actually in your settings?** Open `Cmd+Shift+P` → **Preferences: Open Settings (UI)** → search `prompt files` → confirm the checkbox is **on**. If it's not listed at all, your VS Code is too old (see #6 below).

3. **Did you reload the window** after editing settings? VS Code does NOT auto-pick-up new settings for chat features. `Cmd+Shift+P` → **Developer: Reload Window**.

4. **Is the file at the exact path `.github/prompts/task.prompt.md` *in the workspace root*?**
   ```bash
   # in the repo root:
   ls -la .github/prompts/task.prompt.md
   ```
   Common mistakes:
   - File is at `prompts/task.prompt.md` (missing `.github/` prefix).
   - File is at `.github/copilot-prompts/task.prompt.md` (wrong subfolder name — must be exactly `prompts`).
   - You opened a *subfolder* of the repo in VS Code instead of the repo root, so `.github/` is not at the workspace root from VS Code's point of view.
   - File is named `task.md` instead of `task.prompt.md` (the `.prompt.md` extension is required).

5. **Is the YAML frontmatter intact?** The file must start with:
   ```
   ---
   description: '...'
   argument-hint: '...'
   agent: agent
   ---
   ```
   If you opened it and lost the frontmatter while editing — Copilot won't recognize it as a prompt file.

6. **Are your VS Code and Copilot Chat extension versions recent enough?**
   - VS Code: 1.95+ (released Oct 2024). Check `Code → About Visual Studio Code`. If older, run **Update Visual Studio Code**.
   - GitHub Copilot Chat extension: 0.22+ (custom slash commands feature). Check the Extensions panel → GitHub Copilot Chat → version number. Update if older.
   - If your org pins extension versions, you may need to ask IT to allow a newer Copilot Chat.

7. **Are prompt files enabled by your org's Copilot policy?** Some orgs disable custom prompt files at the org level. Try:
   - `Cmd+Shift+P` → **Chat: Create Prompt File** — if this command doesn't exist or errors out, the feature is disabled (either by version or policy).
   - Test with a trivial prompt file: create `.github/prompts/hello.prompt.md` with content:
     ```
     ---
     description: 'test'
     ---
     Say hello.
     ```
     If `/hello` doesn't show either, the issue is the feature itself (version or policy), not the file. If `/hello` shows but `/task` doesn't — it's specific to `task.prompt.md` (re-check its frontmatter).

8. **As a last resort**, run `Cmd+Shift+P` → **Chat: List Prompt Files** (if available in your version) or **Developer: Open Webview Developer Tools** in the chat panel and check the console for errors.

### If none of the above works — fallback path: reference the prompt directly

If your VS Code / Copilot Chat version doesn't support the `/task` slash command yet, you can still use the same prompt as a manual attachment:

1. Open Copilot Chat in **Agent** mode.
2. Click the paperclip / attach icon → pick **Add Files** → attach `.github/prompts/task.prompt.md`.
3. Type your request as plain text (the request the `/task` would have received).
4. Send.

The model reads the attached prompt file as instructions and behaves the same way. Less ergonomic — but functionally identical.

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
→ See the full diagnostic checklist at the end of Step 4 above. The #1 cause is *not being in Agent mode*; the #2 cause is missing `chat.promptFiles: true` in settings.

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
