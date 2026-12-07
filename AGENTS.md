# songsheet-maker

Create chord sheets for instruments and lyric sheets for vocalists from YouTube and other music sources.

## Agent skills

Matt Pocock's skills are installed in this repo via the skills.sh CLI — run, not hand-written:

```
npx skills add mattpocock/skills --agent claude-code --skill '*' --copy -y
```

That installs all 39 skills found in `mattpocock/skills` into `.claude/skills/` (copies, not symlinks) and records them in `skills-lock.json`. Re-run it (or `npx skills update`) to update them.

### Issue tracker

Issues and specs live as GitHub issues for `ansellchiu/songsheet-maker`. See `docs/agents/issue-tracker.md`.

### Triage labels

The five canonical triage roles, each label string equal to its name: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context. Glossary at `GLOSSARY.md`; ADRs in `docs/adr/`. See `docs/agents/domain.md`.
