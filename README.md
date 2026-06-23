# UX Weekly Metrics

A Claude Code plugin that streamlines logging the **myGLG NM App** weekly UX metrics report. It collects raw numbers section by section, calculates week-over-week % changes, writes the UX interpretations and key takeaways, and outputs a single copy-paste-ready tab-separated row for the Excel tracker.

## What it does

When you say something like *"let's do weekly metrics"* or *"log this week's numbers"*, the skill walks you through:

- **Engagement** — WAU, session frequency, platform split, installs
- **Project Acceptance** & **Onboarding** — from Fullstory CSV exports
- **Retention** — Day 1 / Day 7 / churn / month-to-date
- **App Store** — impressions, conversion, territories, rating
- **Friction & Stability** — crash sessions
- **Event Signals** — push, deeplink, button clicks

It then writes the UX interpretations, key takeaways, and next steps, and produces the full 51-column tab-separated paste block.

## Install

1. Add this repo as a plugin marketplace:

   ```
   /plugin marketplace add christinasaglg/ux-weekly-metrics
   ```

2. Install the plugin:

   ```
   /plugin install ux-weekly-metrics@ux-weekly-metrics
   ```

> Replace `christinasaglg/ux-weekly-metrics` with the actual `owner/repo` if the repo location changes. You can also install from a local clone with `/plugin marketplace add /path/to/ux-weekly-metrics`.

Once installed, just start a session and say **"weekly metrics time"** — the skill triggers automatically.

## Contribute

1. Fork the repo and clone your fork.
2. Make changes — the skill logic lives in [`skills/ux-weekly-metrics/SKILL.md`](skills/ux-weekly-metrics/SKILL.md).
3. Test locally by adding your clone as a marketplace:

   ```
   /plugin marketplace add /path/to/your/clone
   /plugin install ux-weekly-metrics@ux-weekly-metrics
   ```

4. Bump the `version` in [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json) following semver.
5. Open a pull request describing what changed and why.

## Structure

```
ux-weekly-metrics/
├── .claude-plugin/
│   ├── plugin.json        # plugin manifest
│   └── marketplace.json   # marketplace listing (enables /plugin install)
├── skills/
│   └── ux-weekly-metrics/
│       └── SKILL.md        # the skill logic
├── README.md
└── .gitignore
```

## Author

christina-sa · christina.sa@glgroup.com
