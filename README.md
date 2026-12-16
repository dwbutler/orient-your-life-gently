# Orient Your Life (Gently) 🧭

I wrote this skill for a particular kind of tired. You already understand yourself pretty well. You know your patterns, maybe you've read the books, and you're still burned out or frozen. More motivation won't fix that. What helps is seeing where you actually are and making one honest move.

The skill is a set of instructions for an AI agent: Claude, or any model that can follow a long prompt. The agent stays calm, asks a few questions at a time, and doesn't push. It treats burnout as your system protecting you rather than as a failure, and it assumes you're already trying hard enough.

## What's in it

Seven short sessions. Go in order or skip around, and stop whenever you want.

1. Current state snapshot. Where you are right now, without judgment.
2. Energy and capacity. What drains you, what gives back even a little, and what's neutral.
3. False pressure. Expectations you're carrying that aren't really yours, and what a stuck pattern might be protecting you from.
4. Identity without performance. Who you are when nothing is required of you.
5. The smallest honest move. One kind thing you could do on a bad day.
6. Stability before change. What needs to stay put so you feel safe.
7. Orientation statement. A direction for the next few weeks instead of a goal, plus a picture of an ordinary Tuesday lived that way.

After all seven, the agent writes an Orientation Report that pulls the sessions together. It's meant to be reread, not executed.

Orientation fades if you never look at it again, so there's a small regular practice too: two minutes in the morning, a couple of 30-second check-ins during the day, and ten minutes once a week. Missing a day costs nothing. You pick it up the next morning.

## Install

In Claude Code, add this repository as a plugin marketplace and install the plugin:

```
/plugin marketplace add dwbutler/orient-your-life-gently
/plugin install orient-your-life-gently@dwbutler-orient
```

Or copy the `skills/orient-your-life-gently` folder into `~/.claude/skills/`.

For other agents that read skill folders, `npx skills add dwbutler/orient-your-life-gently` installs it. You can also paste `skills/orient-your-life-gently/SKILL.md` into any capable model as instructions and tell it which session you want.

The skill only runs when you call it. In Claude Code that's `/orient-your-life-gently` (installed as a plugin, it shows up as `/orient-your-life-gently:orient-your-life-gently`). Add a number to jump to a session, or `morning`, `pause`, `weekly` or `refresh` for the regular practice. Mid-session you can say "slow down", "ground me" or "pause".

## If you're in crisis

This is a reflection tool. It isn't therapy or medical care. If you're in crisis or thinking about hurting yourself, please talk to a person now. In the US, call or text 988. Outside the US, findahelpline.com lists local lines.

## Privacy

The skill doesn't send anything anywhere on its own. What you share stays between you and the AI you run it in. If your agent can save files, it keeps short session notes in `memory/orient-sessions.md` and saves the final report wherever you tell it, both on your own computer. Delete them whenever you like.

## Where it came from

I'm David Butler. I built this for myself and have come back to it several times over the past year. The structure started from Dan Koe's "How to fix your entire life in 1 day" (January 12, 2026). I kept what helped when I was worn out and dropped what didn't: the anti-vision, the game framing and the one-day deadline. The note at the end of `SKILL.md` has the details.

The compass icon was made with ChatGPT's image generator.

## License

MIT. See `LICENSE`.
