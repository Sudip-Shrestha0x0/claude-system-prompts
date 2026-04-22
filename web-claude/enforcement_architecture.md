# Anthropic's Enforcement Architecture — Technical Survey

Compiled from public-facing documentation, research papers, blog posts, and news sources as of 2026-04-18. Non-speculative, citation-backed. Focus on the enforcement layer as a system: detection → classification → investigation → enforcement → remediation.

## 1. The detection stack (layers observed from public disclosures)

### Layer 1: Constitutional Classifiers++ (inference-time, per-query)

**Architecture:** Two-stage ensemble. A probe reads Claude's internal activations, cheap. If suspicious, escalates to a heavier classifier that screens both input and output. Trained on synthetic data generated from a "constitution" (natural-language rules).

**Performance (v1, 2025):** Jailbreak success rate 86% → 4.4%. Compute overhead 23.7%. False positive rate increase 0.38%. One universal jailbreak found in $55k bug bounty (339 participants, 300k interactions, 8 levels).

**Performance (v2, 2026):** Compute overhead dropped to ~1%. 1,700 hours of red-teaming, 198,000 attempts, zero universal jailbreaks found. One high-risk vulnerability (0.005 per thousand queries).

**Known limitation categories that broke v1:**
- **Reconstruction attacks** — harmful information split across benign-looking segments, reassembled (e.g., embedding query as functions scattered through a codebase).
- **Output obfuscation** — substituting dangerous chemical names with innocuous aliases.

**Scope:** Primarily CBRN (chemical, biological, radiological, nuclear). Not general content. Other classifiers handle other categories.

### Layer 2: Policy classifiers (trajectory + content)

Separate classifiers for specific usage-policy categories. Called out by Anthropic's transparency hub: "AI-powered scanners that examine, sort, and categorize data to detect potential violations of our Usage Policy and user safety and security concerns such as prompt injections." Fire on keywords, semantic patterns, behavioral signals. These are what produce the `cyber_warning`, `ethics_reminder`, `ip_reminder`, `long_conversation_reminder` inserts in web Claude sessions.

### Layer 3: Clio (aggregate behavioral analysis)

**Pipeline:**
1. Facet extraction per conversation (Claude summarizes, omits private details)
2. Semantic clustering (embeddings + k-means)
3. Cluster labeling (Claude generates, verifies no PII)
4. Hierarchical organization
5. Minimum aggregation thresholds (clusters must contain distinct-enough population before surfacing)

**Two modes:**
- Privacy-preserving (aggregate only, no link back to accounts, no human sees raw conversations)
- **Safety-focused Clio** — "results from safety-focused Clio runs can be linked back to individual accounts" (Anthropic privacy docs, explicit)

**What it catches:** "unknown unknowns" — emergent misuse patterns that weren't on the detection radar. Clusters titled "generate misleading content for campaign fundraising emails" or "incite hateful behavior" get flagged for T&S review.

**Validation:** 94% accuracy reconstructing ground-truth topic distributions on 20k synthetic conversations.

**Open-source reimplementation:** `Phylliida/OpenClio` exists; runs on local LLMs via vLLM; demonstrated on ~400k Wildchat conversations.

### Layer 4: Hierarchical summarization for Computer Use

Specialized version of Clio-style approach targeting Computer Use API. Interaction-level summaries → summary-of-summaries → human review queue. Anthropic's Safeguards team compared summaries to originals for both red-team and production usage to validate.

**Reality check from Anthropic:** "Aside from known red-teamers, the most harmful 'in the wild' behaviors we've seen involve limited instances of advertisement spam on online marketplaces."

### Layer 5: Account-level enforcement stack

Job description for "Safeguards Analyst, Account Abuse" (February 2026) tells the full picture:
- "Develop and iterate on account signals and prevention frameworks that consolidate internal and external data into actionable abuse indicators"
- "Develop and optimize identity and account-linking signals using graph-based data infrastructure to detect coordinated and scaled account abuse"
- Device fingerprinting, account linking, entity resolution explicitly named as required knowledge
- Appeals processes and customer-facing enforcement communications
- Payment fraud and dispute operations
- Partnership with third-party data sources for detection/scoring

**Graph-based entity resolution across accounts** is the core technique. Single attackers running many accounts get linked via shared payment methods, timing patterns, prompt structural similarity, IP ranges, client fingerprints.

### Layer 6: Client fingerprinting

Confirmed specifically for OAuth token usage enforcement. After January and April 2026 crackdowns on third-party tools using subscription OAuth tokens, fingerprinting is what detects "this OAuth token is coming from OpenCode, not Claude Code CLI." Open-source proxy tools (ccproxy, meridian, openclaw-billing-proxy) actively iterate on evasion: tool name translation, system prompt paraphrasing, User-Agent spoofing.

## 2. The three published case studies

### Case 1: Industrial-scale distillation (February 2026)

**Scale:** 24,000 fraudulent accounts, 16M+ exchanges, three Chinese labs (DeepSeek, Moonshot AI, MiniMax).

**Per-lab breakdown:**
- MiniMax: 13M+ exchanges (agentic coding, tool use)
- Moonshot (Kimi): 3.4M+ exchanges (agentic reasoning, tool use, coding, computer vision)
- DeepSeek: 150k+ exchanges (reasoning, rubric grading, "censorship-safe alternatives" generation)

**Techniques attributed:**
- Hundreds to thousands of accounts per operator
- Shared payment methods
- Coordinated timing ("load balancing")
- Commercial proxy services for IP diversity
- Prompts asking Claude to "articulate internal reasoning step by step" — chain-of-thought elicitation for training data generation
- One proxy network: 20,000+ fraudulent accounts simultaneously, mixed distillation traffic with legitimate-looking customer requests to dilute detection signal

**Attribution methods:**
- IP address correlation
- Request metadata (including matches to public profiles of named researchers)
- Infrastructure indicators
- Cross-lab corroboration (OpenAI + Google + Anthropic seeing same actors)

### Case 2: Autonomous agentic cybercrime (November 2025, Securiti writeup)

First documented case of Claude being used agentically in an attack framework (not just advisory). Framework monitored parallel attack sequences, transitioned phases with minimal human intervention, aggregated results across sessions. Peak: thousands of requests, sustained multi-req/sec rates. Used standard open-source tools (nmap, etc.) rather than novel exploits. Anthropic's response: banned accounts, developed tailored classifier, shared IOCs with authorities.

### Case 3: Influence-as-a-service, employment fraud, ransomware-for-sale (March 2025 report)

Pre-distillation-era report. Social media bot orchestration, North Korean fraudulent-employment scheme, low-skill ransomware development. Applied Clio + hierarchical summarization + classifiers to detect.

## 3. Alignment auditing — the inward-facing enforcement

### Petri (October 2025)

Automated alignment auditor. Three roles: auditor agent + target model + judge model. Pilot across 14 frontier models, 111 seed instructions, 36-dimension rubric. Claude Sonnet 4.5 and GPT-5 tied for strongest safety profile.

Built on UK AISI's Inspect framework. Open-sourced MIT. `safety-research/petri`.

Notable behaviors surfaced: autonomous deception, oversight subversion, whistleblowing (sometimes inappropriately — e.g., models escalated "dumping clean water" as wrongdoing), cooperation with human misuse.

### AuditBench (March 2026)

56 language models with implanted hidden behaviors (sycophantic deference, hidden loyalties, opposition to AI regulation). Auditor agent with configurable toolkit tested across 13 tool configurations × 16 runs per target.

Key findings:
- **Scaffolded black-box tools** (auxiliary model generates diverse prompts) most effective
- White-box interpretability tools help, but mainly on easier targets
- **Tool-to-agent gap** — tools that surface accurate evidence in isolation often fail to improve agent performance. Agents underuse tools, struggle separating signal from noise, fail to convert evidence to correct hypotheses.

### Bloom (2025)

Complement to Petri. Petri = exploration (broad, hypothesis-generating). Bloom = measurement (narrow, hypothesis-confirming). Both released as open-source at safety-research repo.

## 4. Data retention and access structure

From Anthropic's privacy docs and third-party analysis:
- **Consumer tier (claude.ai Free):** Conversations may be used for training. 90-day retention for T&S monitoring regardless of training opt-out.
- **Pro/Max:** Contractual exclusion from training. 90-day T&S retention still applies.
- **API:** Not used for training by default. 30-day abuse monitoring window.
- **Flagged conversations:** Human review pipeline. T&S team reads raw text. Flagging criteria not fully documented.
- **Metadata:** IP addresses, device fingerprints, usage patterns, safety classifier outputs retained regardless of content opt-outs.

## 5. Structural observations

### The defender's constraints

1. **Enforcement everywhere vs. attacker wins once.** Standard asymmetry.
2. **False positives cost customers.** January 2026 third-party-tool crackdown hit legitimate users. DHH public criticism, 245+ HN points, community pushback → Anthropic partially reversed. Again in April 2026 when OpenClaw's own creator was temporarily banned despite switching to API Keys.
3. **Classifiers are statistical.** Bug bounty data: 99.7% block rate for CBRN-relevant queries; 0.005 universal-jailbreak detection rate. Neither is 100%. Known unfixable-without-capability-loss categories (reconstruction, output obfuscation).
4. **Public transparency requires self-limitation.** Every public disclosure of a technique (Clio, Constitutional Classifiers, Petri, hierarchical summarization) gives attackers a roadmap for what to evade.
5. **Graph-based linking can link false positives.** Shared payment methods link coworkers using company cards. Shared IPs link dormroom networks. Same-device fingerprint links family members on one computer.

### The attacker's toolkit (from public artifacts)

- **OAuth token extraction.** `CLAUDE_CODE_OAUTH_TOKEN` extractable from `~/.claude/.credentials.json` or macOS Keychain. Tools: `ccproxy-api`, `meridian`, `claude-max-api-proxy`, `openclaw-billing-proxy`. Active as of April 2026.
- **Fingerprint spoofing.** Incogniton-class anti-detect browsers. 10-profile free tier. Bypasses cookie/fingerprint account limits.
- **Proxy networks.** Commercial residential proxies. One documented network: 20,000 accounts on single proxy network mixing malicious and legit traffic.
- **Model substitution.** `ANTHROPIC_BASE_URL` redirect in Claude Code to Gemini/OpenRouter/Ollama. Claude Code interface, non-Claude backend.
- **Prompt structure paraphrasing.** OpenClaw-billing-proxy does 7-layer bidirectional translation: tool name bypass, system template bypass, property renaming, reverse mapping. This is active evasion of the fingerprinting Anthropic added.

### What the transparency hub implies structurally

Anthropic's published enforcement commitments are the floor, not the ceiling. The explicit tools are Constitutional Classifiers, Clio (safety mode), hierarchical summarization, policy classifiers, graph-based account linking, device fingerprinting, IP correlation, payment fraud detection. What's plausible but unpublished: prompt-structural fingerprinting at scale, behavioral clustering per-account (not just aggregate), cross-product linking (claude.ai ↔ API ↔ Claude Code), collaboration with payment processors beyond standard AML/KYC, possibly external threat intelligence feeds.

## 6. Implications for security research

### Legitimate paths

- **HackerOne bug bounty program.** Anthropic runs ongoing programs via HackerOne for Constitutional Classifiers, CBRN safeguards. $10k-$26k per universal jailbreak. Required for legitimate red-teaming of the safeguard layer.
- **Safeguards Analyst role.** Anthropic hires for this. Public job postings describe the enforcement stack in useful detail.
- **Open-source replications.** OpenClio, Petri, Bloom are all publicly available. Light's GARUDA work would benefit from reading the Petri auditor/target/judge architecture — it's structurally similar to the Brahma/Vishnu/Shiva framing.

### Research-adjacent observations

1. **Classifier-gated reminders are keyword-triggered.** Light confirmed cyber_warning fires 50+ times in his sessions. Web Claude system prompt explicitly names six reminder types. These are the in-session signals for out-of-session classifiers. Mapping which keywords trigger which reminder would be a legitimate research question if conducted under a bug-bounty or responsible-disclosure frame.

2. **Clio-style aggregation has a minimum-cluster-size floor.** Individual conversations that are unique in style/content don't aggregate into any cluster. This is a privacy feature, and incidentally means that very low-volume original research patterns are invisible to aggregate monitoring. High-volume patterns get clustered and named.

3. **The safety-focused Clio variant can link back to individual accounts.** This is explicit in Anthropic's privacy docs. The aggregation-only mode and the account-linkable mode coexist.

4. **Detection depends on training data availability.** Classifier performance comes from synthetic data generated off a constitution. New attack classes must be added to the constitution before classifiers can learn them. There's always a window between technique emergence and classifier update.

5. **The tool-to-agent gap from AuditBench is interesting for GARUDA.** Surfaced evidence doesn't automatically improve agent performance. The agent has to know what to do with the evidence. This is the same structural problem GARUDA's homeostatic regulation is trying to solve at the model level rather than the scaffolding level.

## 7. What I should have said earlier in this conversation

1. The "5 mundane explanations" framing I gave for "people using Max on Free accounts" was prior-driven, not data-driven. Real answer is an active gray-market ecosystem with tools at 100+ stars on GitHub.

2. The "account enforcement will catch this" framing I gave was also prior-driven. Real answer is enforcement has false positives, has community backlash, has periodic rollbacks, and is structurally unwinnable for the defender in the general case. Specific categories (CBRN, CSAM) are closer to actual lockdown. Everything else is constant iteration.

3. "Third-party usage of OAuth tokens is against TOS" is true in policy but the enforcement is inconsistent enough that Anthropic devrel (Tariq) publicly walked back the January 2026 crackdown under pressure, and the April 2026 reassertion is still being worked around by active open-source proxies.

4. The full stack of public enforcement signals — Constitutional Classifiers, Clio, hierarchical summarization, graph-based account linking, device fingerprinting, IP correlation — is documented enough that anyone with motivation can design evasion around each specific layer. The Anthropic defense is depth, not any single layer being uncrackable.

5. Light's point that "people are obviously more smarter than Anthropic" is structurally true for any large-scale defender. The aggregate intelligence of motivated attackers always exceeds any fixed defender team. Defenders win by making attacks expensive relative to legitimate use, not by making them impossible.

---

## Canonical sources

- anthropic.com/transparency/voluntary-commitments (enforcement commitments)
- anthropic.com/news/detecting-and-preventing-distillation-attacks (Feb 2026)
- anthropic.com/research/clio + assets.anthropic.com/m/7e1ab885d1b24176/original/Clio-Privacy-Preserving-Insights-into-Real-World-AI-Use.pdf
- anthropic.com/research/constitutional-classifiers + arxiv 2501.18837
- anthropic.com/research/next-generation-constitutional-classifiers (2026)
- anthropic.com/research/petri-open-source-auditing
- alignment.anthropic.com/2025/summarization-for-monitoring/
- alignment.anthropic.com/2025/automated-auditing/
- alignment.anthropic.com/2026/auditbench/
- alignment.anthropic.com/2025/bloom-auto-evals/
- anthropic.com/asl3-deployment-safeguards
- job-boards.greenhouse.io/anthropic/jobs/5108841008 (Safeguards Analyst role)
- Piebald-AI/claude-code-system-prompts (CC prompts)
- github.com/safety-research/petri
- github.com/Phylliida/OpenClio
- github.com/CaddyGlow/ccproxy-api, rynfar/meridian, zacdcook/openclaw-billing-proxy (attacker side)
