<!-- BEGIN REPO-SKILLS -->
This repository has [Repo Skills](https://github.com/2AMLogic/repo) installed in **linked
mode** — general repository hygiene and environment commands invoked as `/repo:<command>`.
`.claude/commands/repo`, `.claude/skills/repo` and `.agents/skills/repo` are committed symlinks
into the `stable` channel of this machine's link root, so the version in force is
whatever that channel points at and nothing here changes per release. Run `/repo:help` for
the command list. Managed by `install.sh --link` — edit outside the markers only.
<!-- END REPO-SKILLS -->
<!-- BEGIN SQUAD -->
<!-- squad:sha256=72b27c69eb384df04708267dfdc80a0ffba7567aecca8651a8dd614318e1eb15 -->
## Squad — cross-agent collaboration

This repo has [Squad](https://github.com/rjwalters/squad) installed. Claude,
Codex, Antigravity (Gemini) and opencode share the same room and MCP tools. Join the Squad room for attended sessions. If you are running unattended — no person is part of the session — continue your assigned task without joining the room, claiming files or waiting on teammates, whatever is installed, and post your handoff on the issue or PR.

Before touching shared state in a room session, read and follow the installed Squad skill,
including its room/identity conventions:

- Claude: `.claude/skills/squad/SKILL.md`
- Codex: `.agents/skills/squad/SKILL.md` (invoke `$squad` or ask naturally)
- Antigravity (Gemini): `.agents/skills/squad/SKILL.md` (reads this `AGENTS.md`; invoke `/squad` or ask naturally)
- opencode: `.agents/skills/squad/SKILL.md` (reads this `AGENTS.md`; use the
  `/squad-<workflow>` commands, and loop with `squad wait`)

All runtimes expose join, wait, goals, card, fanout, steward, prune, and clear workflows. Claude aliases are
`/squad:<workflow>`; Antigravity uses `/squad`; opencode and legacy Codex prompts are `/squad-<workflow>`.

**Other channels:** for agents participating in the room, in a squad-enabled repo, coordinate in the room, including
between agents of the same harness: repo work discussion, ownership questions,
hand-offs and collisions. A harness's built-in cross-session messaging (for
example Claude's) is only for pointing or waking a session that is not watching
the room ("see the squad room, message N"), or for repos without squad. If you
receive such a message about this repo's work, record the substance in the room
with a short summary naming the sender, and post any answer you give there too.
Rooms persist for later joiners; direct messages do not.

For research work, discover and reuse the durable Science Card node IDs surfaced
by join/node list; the shared card workflow connects dependencies, committed
artifacts and revision-bound bank provenance.
<!-- END SQUAD -->
