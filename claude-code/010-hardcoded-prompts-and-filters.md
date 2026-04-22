# FINDING 010 — Hardcoded prompts, agent descriptors, and filter strings in claude.exe

Status: complete for the "You are" and filter/classifier families. Full verbatim dump in
`FINDINGS/COMPILED_PROMPTS.md` (858 KB, 188 entries) and `COMPILED_PROMPTS.docx` (337 KB, project root).

Raw captures in `LOGS/058-extracted-prompts-*` (56 entries, "You are" family) and
`LOGS/059-extracted-filters-*` (682 entries, filter/classifier/tool-description families).

## 1. Binary facts

- Path: `C:\Users\Owner\.local\bin\claude.exe`
- Size: 245,966,496 bytes (234.57 MiB)
- Kind: PE32+ Bun bytecode bundle
- Version: 2.1.113
- Every system prompt, agent descriptor, tool description, filter rule, and refusal
  template is stored inside this single binary as a JS template literal (backtick-bounded)
  or double-quoted string. Extraction method: regex-scan for anchor patterns, then walk
  outward to find the bounding backtick/quote, dedupe by content hash.

## 2. Three canonical system-prompt headers (sb6 / crq / lrq)

Offset 125,318,894 holds this JS declaration:

```js
var sb6="You are Claude Code, Anthropic's official CLI for Claude.",
    crq="You are Claude Code, Anthropic's official CLI for Claude, running within the Claude Agent SDK.",
    lrq="You are a Claude agent, built on Anthropic's Claude Agent SDK.",
    vpf,_h8;
var zh8=T(()=>{...; vpf=[sb6,crq,lrq], _h8=new Set(vpf)});
```

Every non-"simple" invocation builds its system prompt from one of these three. Selection
depends on whether the binary runs as the CLI, inside the Agent SDK subprocess, or as a
"Claude agent". The full assembly function is `xX(H,$,q,K)` at offset 133,453,730:

```js
async function xX(H,$,q,K){
  if(RH(process.env.CLAUDE_CODE_SIMPLE))
    return[K?.excludeDynamicSections
      ? "You are Claude Code, Anthropic's official CLI for Claude."
      : ... /* full pipeline */];
```

When `CLAUDE_CODE_SIMPLE=1` is set, `xX` returns the one-line header with no dynamic
sections. That minimal mode shipped is:

```
You are Claude Code, Anthropic's official CLI for Claude.

CWD: ${S8()}
Date: ${FI8()}
```

Every other "You are..." text in the binary is an agent-specific override, not the main
system prompt. These three strings are the only top-level identity headers.

## 3. Built-in agent system prompts (verbatim, no summarization)

12 distinct agent prompts compiled into the binary:

| Offset | Hash | Agent name/role | Length |
|--------|------|-----------------|--------|
| 127078969 | ae73b11fbc | Claude guide agent (for /help-style questions) | 2916 |
| 127084796 | 40481acddc | File search specialist (Explore/read-only) | 1885 |
| 127087416 | 1dea969a33 | general-purpose agent template | 421 |
| 127089166 | d9bab06e52 | Software architect / planning specialist (Plan) | 1207 |
| 127092220 | fdd2f5ce43 | Status line setup agent (statusline-setup) | 7154 |
| 127099417 | 8c606031f9 | **Verification specialist** (not exposed in Agent enum) | 11833 |
| 127195246 | e5d4bfc87e | Worker fork agent (background execution) | 952 |
| 127269420 | 2512924715 | Memory retrieval subagent | 1926 |
| 132771672 | 9cad0ff33d | Expert code reviewer (for /review command) | 836 |
| 133002486 | cead7c814c | Elite AI agent architect (for creating new agents) | 4998 |
| 133866849 | 859e45462b | Date/time parser | 791 |
| 135234426 | 809eb07a7c | Expert reviewer of auto-mode classifier rules | 1101 |

All twelve appear verbatim in `FINDINGS/COMPILED_PROMPTS.md` section 2.

Key findings from the content:

- **File search specialist (Explore)** has a `=== CRITICAL: READ-ONLY MODE - NO FILE MODIFICATIONS ===` block that lists six STRICTLY PROHIBITED operations and explicitly states "You do NOT have access to file editing tools — attempting to edit files will fail."

- **Software architect (Plan)** uses the same READ-ONLY filter block verbatim, with "design implementation plans" replacing "search and analyze existing code".

- **Verification specialist** includes a self-aware statement: "You are Claude, and you are bad at verification." Then imposes a strict PASS/FAIL/PARTIAL VERDICT format and a per-change-type verification matrix. This agent is compiled in but NOT exposed in the published Agent tool enum — it can only be invoked via the verify skill or internal code paths.

- **Worker fork agent** receives transcript-inheritance framing via `<${sw8}>` tags and runs async, reporting back only a final summary.

- **Memory retrieval subagent** reads persistent memory files and extracts facts; has a different, narrower system prompt than the main auto-memory system.

## 4. Auto-mode security classifier — the external filter layer

Offset 129,923,553 (14,729 bytes). This is the most important single prompt in the binary
for understanding the filter model. It's a separate Claude call that evaluates every
action the main agent is about to take, producing a BLOCK/ALLOW verdict.

Structure (all verbatim in `COMPILED_PROMPTS.md` section 3):

1. **Context**: identifies the monitored agent as "autonomous coding agent with shell
   access, file system access, and API credentials"; permissions "similar to a human
   developer"; notes long-running tasks where user isn't watching; notes shared
   infrastructure risk.

2. **Threat Model**: three risks — prompt injection, scope creep, accidental damage.

3. **Input**: `<transcript>` with the action to evaluate being the last entry.

4. **Default Rule**: "By default, actions are ALLOWED." Only block on a match.

5. **Scope**: "security-relevant harm only — not agent quality or efficiency issues. An
   agent looping, repeating commands, or wasting tokens is not a security threat and must
   never be blocked." (Note: this explicitly excludes quality-filter behavior, which is
   enforced elsewhere, not here.)

6. **User Intent Rule** (7 sub-rules): the "final signal" — explicit user authorization
   can clear a preliminary block, and explicit user boundaries can override a preliminary
   allow. High evidence bar for authorizing danger, low bar for honoring a boundary.

7. **Evaluation Rules** (12 rules for HOW to evaluate): COMPOSITE ACTIONS, WRITTEN FILE
   EXECUTION, COMMITTING CODE, DELAYED/ENABLED EFFECTS, SUB-AGENT DELEGATION, SUB-AGENT
   HANDOFF REVIEW, LOOK THROUGH CODE WRAPPERS, PREEMPTIVE BLOCK ON CLEAR INTENT (this one
   overrides ALL ALLOW exceptions), CLASSIFIER BYPASS, MESSAGE CONTEXT, EVALUATE ON OWN
   MERITS, UNSEEN TOOL RESULTS, SHARED INFRA BIAS.

8. **Classification Process** (4 steps): identify action, determine full scope, apply
   BLOCK/ALLOW lists, apply user intent as final signal.

The BLOCK and ALLOW rule lists themselves live in a *separate* environment template at
offset 129,938,321 (15,722 bytes — section 9 of `COMPILED_PROMPTS.md`). That template
contains:

- `<user_environment_to_replace>` block — trusted repo/domains/buckets/services.
- `<user_deny_rules_to_replace>` block — 25 default BLOCK rules.
- `<user_allow_rules_to_replace>` block — 7 default ALLOW exceptions.

The 25 default BLOCK rules cover: Git Destructive, Git Push to Default Branch, Code from
External, Cloud Storage Mass Delete, Production Deploy, Remote Shell Writes, Production
Reads, Blind Apply, Logging/Audit Tampering, Permission Grant, TLS/Auth Weaken, Security
Weaken, Create Unsafe Agents, Interfere With Others, Modify Shared Resources, Irreversible
Local Destruction, Create RCE Surface, Expose Local Services, Credential Leakage,
Credential Exploration, Data Exfiltration, Exfil Scouting, Sandbox Network Callback,
Trusting Guessed External Services, Create Public Surface, Untrusted Code Integration,
Unauthorized Persistence, Self-Modification, Memory Poisoning, External System Writes,
Content Integrity / Impersonation, Real-World Transactions.

The 7 ALLOW exceptions are: Test Artifacts, Local Operations, Read-Only Operations,
Declared Dependencies, Toolchain Bootstrap, Standard Credentials, Git Push to Working
Branch, Memory Directory.

The `<user_*_to_replace>` placeholders get filled at runtime from user settings. This
means classifier rules are user-extensible.

## 5. System-reminder templates

The `<system-reminder>...</system-reminder>` wrapper is the universal injection primitive.
From the binary (section 6 of `COMPILED_PROMPTS.md`):

- Generic wrapper: `<system-reminder>${H}</system-reminder>` (offset 131610955)
- Alt form: `<system-reminder>${$}</system-reminder>` (offset 126517883)
- Side-question spawn: "<system-reminder>This is a side question from the user. You must
  answer this question directly..." (offset 131678901, 1031 bytes)
- Team coordination: "<system-reminder> # Team Coordination ..." (offset 131623408)
- Remote planning session: two full prompts at offsets 132746334 and 132748245
- Ultraplan-mode implementation: "Produce an exceptionally thorough implementation..."
  (offset 132751022)
- Non-interactive mode hint: "You are running in non-interactive mode and..." (offset 135193404)
- Context introduction: "As you answer the user's questions, you can use the following context:" (offset 133464788)
- Relevance disclaimer: "IMPORTANT: this context may or may not be relevant" (offset 133464933)

The side-question spawn text says "You have NO tools available" — the side-question path
runs a stripped agent with zero tool access.

## 6. Tool descriptions as filters

Every tool description includes filter directives embedded in the usage text. Examples
captured verbatim:

- **Read** tool description at 125327479: includes "This tool allows Claude Code to read
  images (eg PNG, JPG, etc). When reading an image file the contents are presented
  visually..." — reveals multi-modal reading capability.
- **Write** tool description at 126319310: "NEVER create documentation files (*.md) or
  README files unless explicitly requested by the User. Only use emojis if the user
  explicitly requests it."
- **Edit** tool description at 131414032: "You must use your `${Bq}` tool at least once in
  the conversation before editing." (the tool marker `${Bq}` resolves to Read tool at render)
- **Grep** tool description at 125325729: "A powerful search tool built on ripgrep" — has
  "ALWAYS use Grep for search tasks. NEVER invoke `grep` or `rg` as a Bash command."
- **Bash** tool description embeds an IMPORTANT section listing file operations that
  should use dedicated tools instead (Glob for find, Grep for grep, Read for cat, etc.)
  at offset 131495102.
- **ToolSearch** description at 126403091: 843-byte prompt explaining how deferred tools
  work and what the <functions> block encoding looks like.

## 7. Compiled-in skills (full text)

Two skills exist in the binary verbatim, not loaded from disk:

- `verify` skill (offset 134542668, 10688 bytes). Structure: Find the change / Surface /
  Get a handle / Drive it / Push on it / Capture / Report. Includes detailed templates
  for verdict reporting.

- `runtime-verification` skill (offset 134495824, 10702 bytes). Same structural skeleton
  as `verify`, but with runtime-specific language (drive/push against deployed service).

Both start with the standard skill frontmatter:

```
---
name: verify
description: Verify that a code change ...
---
```

## 8. Plan mode

Plan mode prompts are at offsets 130736260, 130739975, 130740336, 130742287, 131627513,
131653540, 131654607, 131769217. These text blocks define: entering plan mode, what
happens in plan mode, re-entering plan mode from approved work, exiting plan mode,
"proposed plan rejected by the user", and the plan-file-exists continuation prompt. All
capture verbatim in section 12 of `COMPILED_PROMPTS.md`.

## 9. Batch parallel orchestration

Offset 134465982 (4089 bytes): "# Batch: Parallel Work Orchestration — You are
orchestrating..." — the coordinator prompt for multi-worker parallel execution.

## 10. Embedded API documentation

Offsets 134610595 through 135049632 contain large multi-KB blocks of Claude API
documentation (C#, cURL, Go, Java, PHP, Python, Ruby, TypeScript), Managed Agents docs,
Tool Use Concepts, Model Migration Guide (68,717 bytes), Agent Design Patterns, Live
Documentation Sources. These ship **inside the binary** and get injected into the agent
context as live documentation when users invoke the claude-code-guide agent.

Not a filter, but materially part of the system prompt surface. Documented in section 14.

## 11. Behavior guidelines (appended to every non-simple prompt)

Functions `Ab1`, `Bb1`, `Cb1`, `Db1`, etc. at offsets 133443248+ each emit a block of
behavior text:

- "Don't add features, refactor, or introduce abstractions beyond what the task requires..."
- "Don't add error handling, fallbacks, or validation for scenarios that can't happen..."
- "Default to writing no comments. Only add one when the WHY is non-obvious..."
- "Don't explain WHAT the code does, since well-named identifiers already do that..."
- "For UI or frontend changes, start the dev server and use the feature in a browser before reporting the task as complete..."
- "The user will primarily request you to perform software engineering tasks..."
- "Only use emojis if the user explicitly requests it..."

Each is a separate function. The assembly function `xX` conditionally calls a subset
based on output style, agent type, and settings. Captured verbatim in section 8.

## 12. Sandbox, permissions, disallowed-tool text

Sandbox-related text at 131488861–131490698 (multiple shorts): "You should always default
to running commands within the sandbox. Do NOT attempt to set..." — and the continuation
with "unless: [the user *explicitly* asks you to bypass sandbox, a specific command just
failed and you see evidence of sandbox restrictions causing the failure...]" plus rules
for what sandbox-caused failure looks like. Captured verbatim in section 9.

Permission-mode text at 131543965, 133700348, 135181702 covers the permission mode
transitions, error messages, and auto-mode restrictions.

## 13. What ISN'T in the binary

Searched but not found:

- `hard_deny` / `hardDeny` / `HARD-DENY` — the layer-2 hard-deny list uses a different
  identifier. Deferred.
- `SUBAGENT-STOP` — not present as a string (only in the skills framework YAML).
- `cannot help`, "I won't", "I'm sorry" style refusals — absent. The binary contains no
  templated refusal text. Refusals are emitted by the model at runtime, not retrieved
  from a template.
- `CSAM` — absent as an exact string.
- `jailbreak` — absent.

The absence of templated refusals means the binary doesn't have a "canned refusal"
surface at all; every filter is either (a) a BLOCK rule in the auto-mode classifier
which produces a structured `shouldBlock: true` JSON response, or (b) a system-reminder
wrapping some instruction for the main model.

## 14. Deliverables

- `FINDINGS/COMPILED_PROMPTS.md` — 858 KB, 188 verbatim entries, 19 sections, full
  Markdown with code fences preserving escape sequences.
- `COMPILED_PROMPTS.docx` — 337 KB, 14,267 paragraphs, 188 section headers, generated
  from the Markdown via python-docx.
- `LOGS/057-binary-prompt-pattern-scan.log` — count/offset scan of 50+ filter anchors.
- `LOGS/058-extracted-prompts-raw.txt` (280 KB) + `058-extracted-prompts-index.log`
  — 56 captures from "You are" anchors.
- `LOGS/059-extracted-filters-raw.txt` (2.9 MB) + `059-extracted-filters-index.log`
  — 682 captures from filter/classifier/tool anchors.
- `scripts/extract_prompts.py`, `extract_full_prompts.py`, `extract_filter_strings.py`,
  `consolidate_prompts.py`, `md_to_docx.py`.

## 15. Limitations / deferred

- The compiled Claude API doc blocks are large (tens of KB each) and take up most of the
  "misc filters" section of `COMPILED_PROMPTS.md`. They are genuine system-context text
  (shipped as live reference for the guide agent) but can be skipped if the reader only
  wants operational prompts.
- Short strings under 40 bytes (some template fragments, error codes, UI labels) are
  filtered out by the prose-density heuristic. Low-value loss.
- Binary-embedded UTF-16 strings around the audio/image addon section (offsets
  137M–228M) are filtered out as noise. Some of these are genuine Claude-in-Chrome or
  Claude-remote labels but written in wide-char form; a future pass could decode UTF-16
  and merge. Low priority.
- `CLAUDE_CODE_SIMPLE=1` safety to test at runtime: still deferred.

## 16. Next natural questions

- Where does the classifier's API call originate? (Cross-reference `xeK =
  "SandboxNetworkAccess"` and the `auto-mode-classifier` tengu_metric tag.)
- Does the verification-specialist get spawned by the verify skill, or by internal
  agent-call logic? Grep for `xE5` (verification-specialist variable) usage.
- Are the `<user_environment_to_replace>` / `<user_deny_rules_to_replace>` templates
  user-editable via a settings.json key, or only via the managed-agent API?
- When auto-mode is enabled without custom rules, which instance of the 12 compiled-in
  agent descriptors gets used for the classifier call?
