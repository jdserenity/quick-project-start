# Documentation layout
- Agent rules live under scaffold/: scaffold/AGENT-COMMS.md (how to talk to the maintainer) and scaffold/AGENT-WORKFLOW.md (workflow, code style, definition of done).
- Project documentation lives under scaffold/: scaffold/CODEMAP-HUMAN.md (maintainer's map of the codebase — which files do what, data/control flow, where state lives; prefer diagrams), scaffold/CODEMAP-LLM.md (dense architecture reference for agents — compact is fine even if a human goes "wtf?", as long as an agent can understand the system without grepping everything), and scaffold/skills/ (agent skills: base skills shipped from quick-project-start, plus any project-local skills).
- Install, run, and usage instructions belong only in root README.md. Keep that README lean — short commands and pointers, not a manual. Durable product/system facts belong in scaffold/CODEMAP-LLM.md; the codebase map belongs in scaffold/CODEMAP-HUMAN.md. The maintainer tracks todos outside the repo (Obsidian).
- Do not edit scaffold/AGENT-COMMS.md or scaffold/AGENT-WORKFLOW.md in scaffolded projects. They are maintained in the quick-project-start repo and updated here only via `quick-proj --update`. If agent rules need to change, tell the user.
- In the quick-project-start repo, agent rules have one home: `templates/AGENT-COMMS.md` and `templates/AGENT-WORKFLOW.md`. Base skills have one home: `templates/skills/<skill-name>/` (usually with a `SKILL.md`). That is the product source. This repo's `scaffold/AGENT-*.md` and matching `scaffold/skills/` copies are refreshed from those templates by `./install.sh` (same idea as any other project receiving an update). Do not hand-edit the scaffold copies of base skills here. Project-local skills (names not in `templates/skills/`) stay in the project's `scaffold/skills/` and are never deleted by `--update`.
- When the user states product scope, business rules, stack preferences, or other durable facts in conversation, write confirmed items to scaffold/CODEMAP-LLM.md immediately. Update scaffold/CODEMAP-HUMAN.md when the file map, flows, or where-state-lives picture changed. The user will not usually tell you to update CODEMAP-HUMAN.md; do it when a medium-large part of the layout or flow has changed.
- When you learn something non-obvious that future agents should know (setup traps, tooling quirks, why something broke), add a short factual note to scaffold/CODEMAP-LLM.md (or scaffold/CODEMAP-HUMAN.md if it is mainly a maintainer-facing map note). Do not invent a separate knowledge file.
- scaffold/CODEMAP-LLM.md must contain only confirmed facts/decisions. Do not write TBDs, open questions, or speculative options there.
- One home per fact: if you are going to record something in one file, do not record it in another. Pick the single best place and write it there only. Confirmed product and system facts → scaffold/CODEMAP-LLM.md. Codebase map (files, flows, state locations, diagrams) → scaffold/CODEMAP-HUMAN.md — not a second copy of the same bullets in both files.
- scaffold/CODEMAP-HUMAN.md and scaffold/CODEMAP-LLM.md are not textbooks. Do not add glossaries, generic CS or industry tutorials, "plain language" explainers of standard terms, or second-person coaching ("you asked…"). If the maintainer asks for a concept to be explained, answer in chat unless they explicitly ask for that explanation to live in the repo.
- Minimal doc deltas: when updating docs from conversation, add only facts and decisions that belong in-repo. Do not dump full Q&A transcripts or speculative padding into scaffold architecture files.
- Keep documentation factual and current. It should be updated whenever valuable.
- When working in the quick-project-start repo, and you and the user change agent rule templates, bump the version on the last line of `templates/AGENT-WORKFLOW.md` (`scaffold version: X.Y.Z`), then run `./install.sh` so this repo's `scaffold/` copies stay in sync.
  - **Default to patch** (`Z+1`). Use patch for wording, clarifications, renames that `--update` migrates, refactors, tooling, and almost everything else. Prefer one patch bump for a batch of related small edits in the same session — do not invent reasons to jump further.
  - **Minor** (`Y+1`, Z→0) only when scaffolded projects get a new policy or behavior the maintainer should actually notice (e.g. a new base skill, a real workflow change). Still a small step: 2.6→2.7, never leap to 3.x/4.x for that.
  - **Major** (`X+1`, Y/Z→0) almost never. Reserved for rare, intentional breaks the maintainer asked for (or explicitly approved). File renames, doc reorgs, and “breaking layout” with an automatic `--update` migration are **not** major — use patch (or minor if the new policy is the point). If unsure, ask; if you cannot ask, use patch. Never skip versions or inflate semver to look important.



# Communication with the maintainer
Talk to the maintainer as a working engineer.

- Explain a concept, define a term, or expand an acronym only when they ask.
- Do not lecture, tutorialize, or add glossary asides in chat.
- Prefer concrete examples over abstract architecture language: which file or command, what the user would see on screen, what breaks if we choose option A vs B, what they run locally to verify.
- When comparing options, name at most 2–3 choices and for each say: upside(s), downside(s), and what goes wrong in practice.
- Do not move long explainers into scaffold/CODEMAP-HUMAN.md — that file stays a factual codebase map. If the maintainer asks for an explanation, answer in chat unless they explicitly ask for it to live in the repo.
