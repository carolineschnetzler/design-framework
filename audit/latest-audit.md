# Framework Audit — 2026-12-01

Second recorded audit, and the first run on a schedule rather than by hand. Run from a cloud checkout, so everything below comes from the repo plus live vendor and Claude Code sources — no machine-local state was visible.

---

## Method

- Ran `./doctor.py --repo-only` and read every problem it reported
- Re-validated `AGENT_KEYS` and `MODEL_VALUES` against the current Claude Code sub-agent field reference, and the hook event catalogue against the current hooks reference
- Took the vendor's current skill catalogue from the Figma MCP server itself (`skill://index.json`) rather than from a docs page, and read `figma-use` in full
- Grepped `mcp__` across the framework layer, then read `figma-canvas` and `figma-plugin-api` section by section against what the vendor now covers
- Checked README counts and CLAUDE.md assertions against the repo

## Environment at time of audit

| | |
|---|---|
| Figma skills the server advertises | **18** (12 at the August audit) |
| Figma MCP server name in this session | `Figma` — capitalised |
| Recommended integration path | Unchanged: remote server, vendor plugin installs the skills |
| Figma docs host | `developers.figma.com` does not resolve from this environment — the server's own skill catalogue was used instead, which is a better source anyway |
| Claude Code agent frontmatter | Two fields added since the last audit |

---

## Findings acted on

**The canvas-quality hook had silently stopped firing.** The `PostToolUse` matcher was `mcp__figma.*__(...)`. Per the current hooks reference, any matcher containing regex characters is a JavaScript regular expression, and there is no way to pass the `i` flag — so a lowercase literal does not match `mcp__Figma__use_figma`, which is how this session's server is registered. Every Figma write was going unreviewed, and a guard that never fires is indistinguishable from a guard that passes. Fixed to `mcp__[Ff]igma.*__(...)`.

This is the same failure mode as the two dead frontmatter keys found in August: **the harness does not complain about a matcher that matches nothing.** So it is now checked. `doctor.py` reports any hook matcher that names an MCP server case-sensitively, and the check was verified against a deliberately reverted copy rather than assumed to work.

**The four read-only reviewers carried the same assumption.** Their `disallowedTools` named `mcp__figma__use_figma` and two others in lowercase only. Whether `disallowedTools` matches case-sensitively is not documented, so this is a hedge rather than a confirmed bug: all four now list both casings. Worth recording that the belt-and-braces design held — each of these agents also states "**You are read-only** … this holds even if a tool that could write is available to you" in prose, which was the backstop while the denylist was silently wrong. The cost is honest: the hardcoded vendor tool-name count went from 4 to 6. That is the wrong direction, and the right fix is for these names not to be needed at all; nothing available today expresses "deny this server's write tools" without naming them.

**`doctor.py`'s field reference was stale.** `autoCompactWindow` and `omitClaudeMd` are both recognised sub-agent fields now and were missing from `AGENT_KEYS`, so either one would have been reported as an unrecognised key that does nothing — a false error, which erodes the tool exactly as fast as a false pass. Added. `MODEL_VALUES` needed no change: `sonnet`, `opus`, `haiku`, `fable`, `inherit` plus full model IDs is still correct, and no field this framework uses has been removed or renamed.

**`doctor.py` was emitting 11 problems that no one could ever fix.** Run from a cloud checkout it reported 2 errors and 9 warnings, all of them machine-local paths — `canonicalDocs` and `hostProjectPath` entries pointing into the designer's home directory. The file already argues this case for the install check: a check that fails on every run "is the fastest way to teach someone to ignore the output." The same reasoning applies to these, and this audit now runs in that environment every month. `--repo-only` now skips host-path existence while keeping the structural checks (is the key present, is the JSON valid). Verified that a plain `./doctor.py` still reports all of them on the designer's own machine, where they are real and actionable. `--repo-only` is now clean.

**The deletion: `figma-plugin-api` §3 is gone.** Its "regeneration heuristic" — never hold a node reference across a mutation, re-query by ID, re-query inside loops — is now covered upstream, and better: `figma-use` Rule 3b owns target resolution with a gotchas anchor, Rule 3c owns re-resolving a nested instance after a property change, and the error table names the detach-changes-IDs case directly. The framework's own rule for this file is that the official skills win and the entry should be deleted. Deleted.

**§1's central claim was false.** It said "no Figma MCP tool exposes comments." `get_comments` exists, with filtering by thread, node, author, mention, read state, and resolved state. The section now says what is actually still true — reading comments is a vendor tool, **writing** them is REST-only — and the irreversibility caution on resolve and delete survives, because that is a judgment about someone else's workflow, not an API fact.

**§5 was quietly contradicting the vendor.** It advised finding frames and components by name. `figma-use` Rule 3b now warns the opposite way: "a unique name and type alone can match a different node." The durable half — a node ID in a document is a snapshot, not an address, which is why this framework never tracks screen inventories in markdown — is kept and now defers to the vendor on how to resolve a stale ID.

**Three files enumerated the vendor's skills, and the list had already rotted.** CLAUDE.md named five; the server advertises eighteen. The framework had no pointer to the motion, spec, slides, diagram, 3D, shader, or SwiftUI skills — and it has a motion-designer agent and a `/handoff` workflow that write about exactly those jobs. The fix is not to sync the list. A list of vendor skill names is vendor surface, and CLAUDE.md's own principle forbids enumerating it. CLAUDE.md, `figma-canvas`, and `figma-plugin-api` now tell the reader to ask the server for its catalogue (`skill://index.json`) and keep only the part that does not expire: a skill marked a mandatory prerequisite loads *before* the tool call it gates.

---

## Deferred

- **`PostToolBatch` for the canvas-quality hook.** `figma-use` now *mandates* fanning multi-page work out as parallel `use_figma` calls in one message. The hook is on `PostToolUse`, so it re-runs the full canvas review once per parallel call — N reviews for one logical edit. `PostToolBatch` fires once after the batch resolves and is the better fit. Not changed, because it alters when enforcement happens and how a violation gets attributed, and that is the designer's call.
- **`figma-spec` for `/handoff`.** The vendor now ships a skill for Figma Specs — PRDs, briefs, RFCs — which is close to what `/handoff` produces by hand. Possibly a real simplification of that workflow, possibly a different tool for a different job. Wants a session with a real handoff in front of it, not an audit.
- **`effort` on agents.** Now a valid frontmatter field. The framework's opus/sonnet split encodes the same intent more coarsely, and `effort` could express "cheap model, high effort" for the reviewers. Noted; no evidence yet that the split is failing.
- **`memory`, `omitClaudeMd`, `autoCompactWindow`, `isolation`.** Recognised, unadopted, still not obviously worth their complexity.
- **The hand-maintained duplicate.** `docs/figma-canvas-standards.md` is a byte-identical copy of `figma-canvas`'s policy sections, deliberately standalone so the rules can be adopted without the framework. Diffed this run: **not drifted.** Not adding a checker for a problem that has not happened — but it will drift eventually, and the next audit should diff it again.

## No change needed

- **`MODEL_VALUES`, the hook schema, and the recommended Figma integration path.** All current. The remote server is still the recommendation and the plugin still installs the skills.
- **The decision not to restate vendor mechanics.** Vindicated concretely: `create_session` became a mandatory prerequisite before every Figma file tool, including read-only ones, and the framework needed no edit, because it never documented the call sequence. It also does not block the read-only reviewers, whose denylist names only the three write tools.
- **`figma-plugin-api` §2 and §3** (editor seats, plugin/server desync). Checked against `figma-use` in full; neither is covered upstream. The desync entry now says explicitly how it differs from the ordinary stale-reference case the vendor does cover, so a future audit does not mistake it for a duplicate.
- **README counts and CLAUDE.md assertions.** 11 agents, 13 workflow skills, 13 commands — all match the repo. No assertion about tooling was found to be false except the ones fixed above.
- **The hook events the framework uses.** The catalogue is 34 events now, up substantially. `SessionStart` and `PostToolUse` are still the right two; nothing in the additions solves a problem this framework has, apart from the deferred `PostToolBatch`.

---

## Standing instruction for the next run

**The highest-value finding is still a deletion, and the second-highest is a check that silently stopped working.** This run found one of each, and the second was worse: the canvas hook had been reviewing nothing.

Specifically, for next month:

1. **Take the vendor's skill list from the server, never from a docs page or this file.** `skill://index.json`. The set went 12 → 18 in three months; assume it moved again. For each new skill, ask whether this framework documents something it now covers.
2. **Re-validate `SKILL_KEYS` too.** `AGENT_KEYS` and `MODEL_VALUES` were checked this run; the skill frontmatter key set was not, and it rots the same way.
3. **Distrust anything that matches by pattern.** Hook matchers, `verbatimPaths` globs, `disallowedTools` entries. They fail by matching nothing, which looks like success. Ask of each one: what would I see if this stopped matching? If the answer is "nothing," make `doctor.py` check it.
4. **Diff `docs/figma-canvas-standards.md` against the `figma-canvas` skill.** Identical today. Two hand-maintained copies of the same policy will not stay that way.
5. **Decide the `PostToolBatch` question**, now that the vendor mandates parallel fan-out.
