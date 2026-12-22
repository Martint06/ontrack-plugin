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

## Data and privacy
The plugin contains no code that runs on your computer. It only declares the onTrack connector, `https://api.ontrckapp.com/mcp`, and a skill (instructions for Claude). When you use it, Claude sends requests to that connector, signed in as you, and receives your own onTrack data: profile and training settings, workouts and records, statistics, body weight and measurements. Claude can also prepare changes (a program, a logged workout, a weigh-in), which you approve before anything is saved. Data goes nowhere else. See the privacy policy at https://ontrckapp.com/privacy.
