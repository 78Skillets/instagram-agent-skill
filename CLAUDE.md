# Instagram skills for Eclipse

The `/ig-*` skills live in `.claude/skills/` so every Claude Code session opened
in this repository loads them as project skills. `skills/` is a symlink to the
same folder, so the plugin manifest and the README install steps still work.
Each skill's Python tools sit next to its `SKILL.md`; run them from that folder.

## Where the skills find the brand

The skills were written to read their state from `~/.claude/instagram/`. Cloud
sessions start with an empty home folder, so use this lookup order:

1. **Voice:** `~/.claude/instagram/voice.md` if it exists, otherwise
   `brands/eclipse/voice.md`. Every `/ig-*` skill that writes copy uses this
   voice, even where its `SKILL.md` does not mention voice.md.
2. **Weekly plan:** `~/.claude/instagram/plan.md` if it exists, otherwise
   `brands/eclipse/plan.md`.
3. `swipe.md` and `log.md` only exist once `/ig-viral` or a posted piece has
   written them. If they are missing, carry on without them.

Leave every `{{double brace}}` blank in the voice file as a blank in drafts.
Never invent a handle, a date, a price, a review or a customer.
