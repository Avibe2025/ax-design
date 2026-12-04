# AX Sprint

A skill that takes a product idea from problem to a first AI prototype plan, one question at a time. In about 20 minutes and about 12 questions you leave with one plan file: the problem, every decision and why, the experience you're building, how it behaves, a system prompt, a build prompt for the AI or vibe-coding tool you build with (Claude, ChatGPT, Lovable, Bolt, Cursor...), tests, a demo pitch, and ways to keep going with sources.

It was made for the XDesign Hackathon at CODE University Berlin (5 Dec 2026), as the hands-on part of the talk "AI AX Workbook". It works for any AI product or agent idea.

## What it does

Four steps, one decision per message, with options to tap:

1. **Problem & pain.** Who the user is, what they do today, where it goes wrong.
2. **Why AI, and which kind.** Could a plain rule do it? If users can just ask ChatGPT, Claude or Gemini, why build it? Then automate or augment, and it proposes how much freedom it gets, the interface and how it communicates, for you to keep or change.
3. **How it behaves.** What users see, what it does alone, what happens when it's wrong or can't help. Each answer becomes a pattern with a real product example.
4. **Build and test.** The plan file, with a build prompt you can paste as it is.

If the idea doesn't need AI, it says so and helps you build the simple version.

## How to start

The whole skill is one file: [`SKILL.md`](SKILL.md). Link to the file:

```
https://raw.githubusercontent.com/Avibe2025/ax-design/main/skills/ax-sprint/SKILL.md
```

1. **Get the skill.** Copy the link above, or download `SKILL.md` (open it and use the download button).
2. **Open your tool.**
   - **Claude Code:** paste the link and say "install this skill". It saves it to `.claude/skills/ax-sprint/`, and asks its questions with buttons to click.
   - **ChatGPT, Claude or Gemini:** open a new chat and attach `SKILL.md`. Attach the file rather than pasting the link: through a link, some chat apps read only part of it.
3. **Start.** Type `Start AX Sprint.` It asks one step at a time.

In Claude Code it saves the plan as `ax-sprint/[name]-plan.md` in your project and adds to it after each step. In a chat app it shows the whole plan at the end for you to copy into one file.

### Other ways

- **Claude Code, by hand:** make the folder `.claude/skills/ax-sprint/`, put `SKILL.md` in it, and type `/ax-sprint`.
- **Claude app, as a skill:** zip the `ax-sprint` folder, upload it in the app's skills settings, turn it on, and say "Let's use AX Sprint on my idea."
- **Any chat, without attaching:** paste the whole text of `SKILL.md`, then on a new line `Start AX Sprint.`

## Tips

- Stop any time. Start it again later and it picks up where you left off (in a chat app, attach your saved plan). Come back any time during the hackathon to refine any step, or to test what you built.
- Working as a team? Keep the `ax-sprint/` folder in your shared project.
- A messy idea is fine. It asks one question at a time and offers answers you can tap or change.
- "Not sure" is a fine answer. It suggests a default and moves on.
- Short on time? Say so before Step 4, and it writes the system prompt and the build prompt first.

## Where the patterns come from

The patterns come from research and vendor guidance: The Shape of AI, Google PAIR, Microsoft HAX, and Anthropic's and OpenAI's guides to building agents. The plan's last section lists these sources, with tips for improving your first build and prompts to keep brainstorming in any AI chat.

The full AX kit, with every pattern, example and source: https://aviadcohen.design/workshop/kit

