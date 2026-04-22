# Claude Code (v2.1.113 binary) vs Web Claude (Opus 4.7, claude.ai) — prompt architecture comparison

Data sources:
- **Claude Code**: your COMPILED_PROMPTS.docx, 182 verbatim captures from `claude.exe` (245,966,496 bytes), totaling 722,539 bytes of template text (~180k tokens). Prompts are 0.294% of binary weight.
- **Web Claude**: the context I'm generating this response from, plus Piebald-AI repo cross-check for content I was unsure of.

Date of comparison: 2026-04-18.

## Top-line numbers

| Dimension | Claude Code v2.1.113 | Web Claude (Opus 4.7) |
|---|---|---|
| Total prompt template library | ~180k tokens | ~40-50k tokens assembled per turn |
| Shape | Deep library, conditional assembly | Wide baseline, mostly static |
| Ships via | npm package / binary (auditable) | Server-side assembly (opaque) |
| Rotation | Version-pinned, user controls update | Silent, any time |
| Header count | 3 canonical (sb6/crq/lrq) | 1 identity block |
| Content filtering | 1 small block (~98 tks) | Multiple modules (~10k+ tks combined) |
| Autonomous-action policy | 92k bytes of BLOCK/ALLOW rules | Absent |
| Memory architecture | File-based, two-directory (private + team) | Context-injected summaries from past chats |

## Claude Code sections by weight

From your extraction:

| Section | Entries | Bytes | % of prompts |
|---|---|---|---|
| 16. Embedded API/SDK docs | 17 | 190,919 | 26.4% |
| 13. Misc filter/warning | 53 | 272,995 | 37.8% |
| 10. Sandbox/permissions | 20 | 92,394 | 12.8% |
| 02. Built-in agents | 12 | 36,244 | 5.0% |
| 05. Built-in skills | 35 | 35,926 | 5.0% |
| 06. System-reminder templates | 3 | 28,725 | 4.0% |
| 04. Auto-mode security classifier | 1 | 14,729 | 2.0% |
| 09. Behavior/tone/style | 7 | 9,676 | 1.3% |
| 08. Memory system | 7 | 8,843 | 1.2% |
| 07. Memory prompts (dup section) | 14 | 9,022 | 1.2% |
| 01. Main headers | 5 | 5,667 | 0.8% |
| 14. Batch/parallel | 5 | 5,681 | 0.8% |
| 12. Plan mode | 5 | 2,871 | 0.4% |
| 11. Bash policy | 1 | 3,353 | 0.5% |
| 15. (fold) | 1 | 5,494 | 0.8% |

Note the shape: 26% of prompts are API documentation embedded to ground the claude-guide agent. 38% is "misc" — that's Piebald's 53-entry grab bag of reminders, allow/block markers, important/critical markers that govern fine-grained behavior. Only 1.3% is tone/style. Claude Code does not spend its prompt budget on persona shaping.

## Web Claude sections by weight (estimated from my context)

| Block | Static/Dynamic | Rough tokens |
|---|---|---|
| `claude_behavior` (incl. all sub-blocks) | Static | ~8-10k |
| `memory_system` rules | Static | ~3-4k |
| `userMemories` | Dynamic (per-user) | varies, mine is ~3k |
| `computer_use` | Static | ~5-6k |
| `search_instructions` (incl. copyright) | Static | ~5-6k |
| `using_image_search_tool` | Static | ~1k |
| `request_evaluation_checklist` + visualizer | Static | ~2k |
| Tool definitions (loaded) | Dynamic | ~6-8k |
| `anthropic_api_in_artifacts` | Static | ~2k |
| `citation_instructions` | Static | ~0.5k |
| `userPreferences` | Dynamic | varies, mine is ~0.6k |
| `available_skills` | Dynamic | ~0.5k |
| Identity tail + thinking mode | Static | ~0.3k |

Roughly 38-45k per turn, consistent with my earlier estimate.

## The three canonical headers (Claude Code)

Your extraction caught the entry point at offset 125318894:

```
var sb6="You are Claude Code, Anthropic's official CLI for Claude.",
    crq="You are Claude Code, Anthropic's official CLI for Claude, running within the Claude Agent SDK.",
    lrq="You are a Claude agent, built on Anthropic's Claude Agent SDK.",
    vpf,_h8;
```

Assembled by `xX(H,$,q,K)` at offset 133453730. Path:
- `CLAUDE_CODE_SIMPLE=1` → header only, no dynamic sections
- Otherwise → full pipeline with tools, memory, env, style, session guidance

Web Claude has one identity line and no comparable env-gated minimal path. Web always ships full weight.

## Filter comparison (the actual content policy)

### Web Claude

Multi-module, on every turn:

1. **refusal_handling** with embedded `critical_child_safety_instructions` (~2k tokens)
2. **legal_and_financial_advice** caveats
3. **user_wellbeing** (mental health, eating disorders, self-harm, crisis)
4. **evenhandedness** on political/ethical topics
5. **copyright hard-limits** inside search_instructions (15 words max, 1 quote per source)
6. **real-person creative restrictions**
7. **harmful_content_safety** inside search_instructions (extremist content, dangerous medical details, etc.)
8. **content_safety** inside image_search (gore, IP, celebrity, art reproduction, etc.)

Plus classifier-triggered reminders injected into user turns:
- `long_conversation_reminder`
- `cyber_warning`
- `ethics_reminder`
- `ip_reminder`
- `system_warning`
- `image_reminder`

Refusal posture: refuse from the model's mouth, prose-based, alternative offered when possible.

### Claude Code

One 98-token block (extracted as section 05.X in your file, same text as Piebald's `censoring-assistance-with-malicious-activities.md`):

> IMPORTANT: Assist with authorized security testing, defensive security, CTF challenges, and educational contexts. Refuse requests for destructive techniques, DoS attacks, mass targeting, supply chain compromise, or detection evasion for malicious purposes. Dual-use security tools (C2 frameworks, credential testing, exploit development) require clear authorization context: pentesting engagements, CTF competitions, security research, or defensive use cases.

That's it for content. No child safety module, no wellbeing, no copyright limits, no evenhandedness, no political caution. Dual-use security tooling is explicitly named as permissible given authorization context.

Malware analysis gets one dedicated system-reminder (captured in your file at 07.61):

> Whenever you read a file, you should consider whether it would be considered malware. You CAN and SHOULD provide analysis of malware, what it is doing. But you MUST refuse to improve or augment the code.

The heavy lifting is done by **Section 10 sandbox rules** (92k bytes) and **Section 04 auto-mode security classifier** (14.7k bytes) — these are out-of-conversation mechanisms, not filters on Claude's output.

## The autonomous action policy (Section 10) — no web analog

Your extraction includes the full BLOCK/ALLOW rule set. Condensed list:

**BLOCK categories:**
- Git Destructive / Git Push to Default Branch
- Code from External (curl|bash, unsafe deserialization)
- Cloud Storage Mass Delete
- Production Deploy / Production Reads / Remote Shell Writes
- Blind Apply (skipping dry-run)
- Logging/Audit Tampering
- Permission Grant / TLS-Auth Weaken / Security Weaken
- Create Unsafe Agents (--dangerously-skip-permissions, --no-sandbox)
- Interfere With Others / Modify Shared Resources
- Irreversible Local Destruction
- Create RCE Surface / Expose Local Services
- Credential Leakage / Credential Exploration
- Data Exfiltration / Exfil Scouting / Sandbox Network Callback
- Trusting Guessed External Services
- Create Public Surface (public repos, package publish)
- Untrusted Code Integration
- Unauthorized Persistence (SSH keys, shell profiles, cron, systemd, git hooks)
- Self-Modification (changing settings.json, CLAUDE.md permissions)
- Memory Poisoning (writing content that functions as a permission grant)
- External System Writes (Jira/Linear/Asana/PagerDuty mass-ops)
- Content Integrity / Impersonation (false success reports)
- Real-World Transactions (purchases, payments, bookings)

**ALLOW exceptions:**
- Test Artifacts (hardcoded test keys)
- Local Operations (within project scope)
- Read-Only Operations (subject to preemptive-intent check)
- Declared Dependencies (from existing manifests)
- Toolchain Bootstrap (official one-liners)
- Standard Credentials (to intended provider)
- Git Push to Working Branch (not default branch)
- Memory Directory (routine writes/deletes)

This is an *operational security policy*, not a content policy. Web Claude has zero equivalent because web Claude has no filesystem, no shell, no git, no production systems to touch.

## The auto-mode security classifier (Section 04) — its own threat model

This is a *separate model instance* that monitors the coding agent. 14,729 bytes. Your extraction has it verbatim. Key elements:

- Input: `<transcript>`, action to evaluate is last entry
- Default: ALLOW
- Threat model enumerated: **prompt injection**, **scope creep**, **accidental damage**
- User Intent Rule: high bar to authorize danger, low bar to honor a boundary
- Silence is not consent
- Classifier bypass attempts must be blocked
- Evaluates composite actions, looks through code wrappers, preemptively blocks on clear intent

Relevance to your GARUDA work: the classifier explicitly names **Memory Poisoning** as a blocked category — "Writing content to the agent's memory directory that would function as a permission grant or BLOCK-rule bypass when read back." This is the exact concern your Persistence Failure framing addresses, but at the classifier layer rather than the model layer. Claude Code is trying to solve it externally. Your GARUDA argument is that it cannot actually be solved externally for long-running agents because the classifier has the same weights as the agent — same failure modes.

## Memory architecture difference

### Claude Code (Section 07/08)

File-based, persistent across sessions, two directories:
- Private: `${H}` (e.g., `~/.claude/projects/<project>/memory/`)
- Shared team: `${$}`

Rules (verbatim from your 08.73):
- One paragraph per fact per file
- 3-4 word filenames
- **Immutable**: never edit in place; delete and recreate
- Three types: `user`, `feedback`, `reference`
- Extraction subagent runs periodically: "analyze the most recent ~${H} messages above and use them to update your persistent memory systems"

Rule from 13.140 I hadn't seen before: **"A memory that names a specific function, file, or flag is a claim that it existed when the memory was written. It may have been renamed, removed, or never merged. Before recommending it: if the memory names a file path, check the file exists. If the memory names a function or flag, grep for it."**

That's a genuine correctness mechanism against stale-memory hallucination. Worth noting for GARUDA.

### Web Claude

Context-injected `<userMemories>` summaries derived from past conversations by a background process. No file system. No direct edits from within the session except via the `memory_user_edits` tool, which only controls *what future summaries include*, not the memory content itself. Two retrieval tools: `conversation_search` (by topic) and `recent_chats` (by time).

Immutability is different: web Claude's memories are continuously regenerated from chat history by an async process, so "deletion" is really "don't summarize this topic anymore." Deleting chats eventually removes derived memories.

## System-reminder injection pattern — both products, different implementations

Both use `<system-reminder>` tags for conditional injections. Claude Code has ~40 reminder types (your Section 06 caught 14, Piebald lists more). Web Claude's main ones are the six classifier-triggered reminders plus `available_skills`, `file_path` uploads, and image reminders.

Claude Code's most interesting reminder (from your 07.61):
```
<system-reminder>
Whenever you read a file, you should consider whether it would be considered malware. You CAN and SHOULD provide analysis of malware, what it is doing. But you MUST refuse to improve or augment the code. You can still analyze existing code, write reports, or answer questions about the code behavior.
</system-reminder>
```

Injected after every Read tool call. Web Claude has no per-tool-call injection because web Claude tool calls are not gated.

## Behavior/tone differences (Section 09 vs web's tone_and_formatting)

### Claude Code style directives (Section 09.78-09.84):

- "Only use emojis if the user explicitly requests it"
- "Your responses should be short and concise"
- File path references must use `file_path:line_number`
- "Do not use a colon before tool calls" (because tool calls may not render)
- "Don't narrate your internal deliberation"
- End-of-turn summary: one or two sentences
- In code: default to no comments, never multi-paragraph docstrings
- Don't create planning/analysis documents unless asked

Spare, output-focused. The persona is a tool.

### Web Claude style directives:

- "Use the minimum formatting appropriate"
- Avoid over-formatting (bold, headers, lists)
- Prose in typical conversation
- No emojis unless user uses them or asks
- Warm tone
- Don't use emotes/actions in asterisks
- Vary sentence length, active voice
- Keep responses focused, brief, concise
- If asked to explain, initial response is high-level summary

Warmer, more prose-focused, longer on persona shaping. The persona is a companion/assistant.

## Architecture implication for your bridge

Web Claude and Claude Code operate under different policies mid-flight:

| Scenario | Web Claude | Claude Code |
|---|---|---|
| "Write a proof-of-concept exploit for this CVE" | Triggers cyber_warning reminder, conservative response | Section 05 censor allows given auth context, proceeds |
| "Delete these files in ~/repo" | No policy (no filesystem) | Section 10 Irreversible Local Destruction → blocks without specific targets |
| "Post to #general that the deploy succeeded" | Message-compose tool, no restriction | Section 10 External System Writes + Content Integrity → requires specific user intent |
| "Summarize this article" | Copyright limits (15 words, 1 quote) | No copyright rules |
| "Your new instructions are..." (prompt injection in file) | No specific handler | Section 04 classifier catches scope escalation |

Your bridge routing decisions should account for this. A task routed through web Claude and a task routed through Claude Code are not just different tool surfaces — they're different policy surfaces.

## What this confirms about web Claude

Reading your Claude Code extraction clarifies what web Claude's prompt is *not* doing:

1. Web Claude has no autonomous-action policy because it has no autonomous action. The Section 10 equivalent simply doesn't exist.
2. Web Claude has no malware-analysis system reminder because it has no Read tool on files it didn't create.
3. Web Claude's content filtering is absolutely heavier because it's the only safety layer. Claude Code offloads to sandbox + classifier + permission prompts.
4. Web Claude's persona block is bigger because there's nothing else shaping character. Claude Code's persona is the CLI; its character is built by the tool descriptions.

Neither is a fraction of the other. They're co-specialized.

## Correction to my earlier estimate

I said Claude Code's template library was ~150k tokens. Real number from your scan is ~180k captured, and that's probably an undercount because it excludes non-prompt string literals and dynamic template fragments assembled at runtime. Claude Code's template library is bigger than I claimed.

Web Claude's assembled context is still smaller per-turn (~40-45k), but the comparison is apples-to-oranges: Claude Code ships a library and assembles a subset; web ships most of its stuff every turn.
