# onTrack plugin for Claude

Connects Claude to your own [onTrack](https://ontrckapp.com) account: ask about your workouts, records and progress, get a program built or adjusted, log sessions and weigh-ins, import old workouts.

- Sign in with your onTrack account when Claude asks (OAuth). Nothing is stored in this repository.
- Claude only reads or changes what your connection's permissions allow.
- Every change is a preview first. You approve it (in the app unless you turned that off), and it can be undone for 7 days.

Privacy: https://ontrckapp.com/privacy · Terms: https://ontrckapp.com/terms · Support: https://ontrckapp.com/contact

## Contents
- `.claude-plugin/plugin.json` — plugin manifest
- `.mcp.json` — the onTrack connector (`https://api.ontrckapp.com/mcp`)
- `skills/ontrack-coach/SKILL.md` — how Claude coaches with your data
