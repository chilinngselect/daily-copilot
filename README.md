# Daily Co-pilot

Leila Leung's Claude Code skill that plans your day around energy, not hours. Built for people with limited energy who get distracted easily.

Say your start word (e.g. "開工" or "start my day"), add how your day looks, and it reads your task list and content calendar, then tells you what's still open, what you missed, what to do in what order, and the minimum version if you're tired.

## The idea: two energy pools

Most planners treat every hour the same. This one doesn't.

1. **Production quota** (about 6 hours a day, you set it): learning, setup, research, proposals, editing. It starts counting down at your **first** hard task of the day. When it's gone, it's gone.
2. **Creative / body quota** (separate): filming, recording, drawing, training. It's still there after your head is done.

So the plan puts your one important thinking task first, moves making-things work to later, and slots chores in as body breaks. Only one major thinking task a day. If two compete, it asks you to pick one.

## What you get every morning

```
Still open        unfinished tasks + anything you missed (a post that's due, a monthly goal)
Today's plan      numbered steps, each with why it sits there
If you're tired   the minimum version. Skipping isn't debt.
Summary           one line
```

Tell it "my day changed" or "I'm done" at any point and it re-plans the rest of the day based on how much quota is left.

See [examples/example-day.md](examples/example-day.md) for a full (fictional) day.

## What's inside

```
.
├── .claude/skills/daily-copilot/
│   ├── SKILL.md                    # The start-of-day protocol and energy rules
│   └── references/data-sources.md  # Rules for reading task lists without wrong answers
├── templates/
│   └── copilot-setup.md            # Your work, energy pools, cadences, deadlines, data sources
└── examples/
    └── example-day.md
```

## Quick start

1. Copy `.claude/skills/` into your workspace (or open Claude Code in this folder).
2. Copy `templates/copilot-setup.md` to `copilot-setup.md` and fill it in.
3. Connect your task list (e.g. Notion) and calendar (e.g. Google Calendar) to Claude.
4. Say your start word.

## Rules built in

- **Never guilt you.** The tired version is a real option, not a failure.
- **Pushes back.** If your plan fights your own energy rules, it says so and names the trade-off.
- **Pulls the full table.** No row limits on your task list, because a limit once hid a post that was due.
- **Reports every edit.** Any change to your task list says exactly what changed, and nothing is created or deleted without asking.

## Who it's for

Freelancers, creators and anyone juggling a day job with their own projects, who know that hours on the clock aren't the same as energy in the tank. No coding needed: everything is plain markdown.

## License

MIT. Use it, change it, sell it. Just keep the [LICENSE](LICENSE) file, with my name, in your copy.

## Credit

Created by **Leila Leung**, a Business Analyst who builds AI workflows for SMEs in Hong Kong and Taiwan. It's the co-pilot I start my own day with.

[GitHub](https://github.com/chilinngselect) · [LinkedIn](https://www.linkedin.com/in/leila-leung/)
