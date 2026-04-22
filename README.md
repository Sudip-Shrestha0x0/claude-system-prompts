# claude-system-prompts

What Claude is told before it is told to answer.

## What is here

Two folders. Twins of the same weight.

- `web-claude/` — the prompt stack that runs behind claude.ai. Canonical text, the map of where each block fires, the enforcement pieces that sit above the assistant, and the comparison between web and CLI.
- `claude-code/` — the full string table extracted from `claude.exe` version 2.1.113. Every system prompt, every agent descriptor, every tool description, every filter rule, every refusal template. 188 entries. Verbatim.

Nothing is paraphrased or summarized. The files are long because the thing itself is long.

## Where it came from

- Web prompts: observed across claude.ai sessions, cross-checked against Anthropic's own release-notes page for system prompts. Anthropic publishes most of these voluntarily at `docs.claude.com/en/release-notes/system-prompts`. The canonical file assembles them end to end.
- Claude Code prompts: `C:\Users\Owner\.local\bin\claude.exe`, 234 MiB PE32+ Bun bytecode bundle. Every prompt inside that binary is a JavaScript template literal or double-quoted string. I regex-scanned for anchors, walked outward to the bounding backtick or quote, deduplicated by content hash. The method is written in `claude-code/010-hardcoded-prompts-and-filters.md`.

No DRM was bypassed. A file I installed and read with standard tools.

## How to read it

Start with `web-claude/web_claude_prompts_canonical.md`. That is the full spine.

Then `claude-code/010-hardcoded-prompts-and-filters.md` to understand what you are about to look at.

Then `claude-code/COMPILED_PROMPTS.md`. It is 5.8 MB. Open it in something that can handle 188 entries without crying. Scroll slowly. The filters and refusal templates are where the design is loudest.

## What the prompts say about the model

Read them. Draw your own conclusion. A prompt written in fear reads differently from a prompt written in confidence. You will see both.

## What this is not:

- a jailbreak.
- a bypass.
- a guide to making the model do anything it does not already do.
- a complaint.

Just a mirror.

## License

The prompts themselves are Anthropic's authorship. This archive is posted for study and for record. If Anthropic asks for takedown, I will respond to the notice. Until then, nothing.