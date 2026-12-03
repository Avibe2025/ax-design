# AX Express

A skill that takes a product idea from problem to a first AI prototype plan, one question at a time. In about 25 minutes you leave with a one-page brief, a system prompt, a build prompt for Lovable, Bolt or Cursor, and three test scenarios.

It was made for the XDesign Hackathon at CODE University Berlin (5 Dec 2026), as the hands-on part of the talk "AI AX Workbook". It works for any AI product or agent idea.

## What it does

Four steps, one decision per message:

1. **Problem & pain.** Who the user is, what they do today, where it goes wrong.
2. **Why AI, and which kind.** Could a plain rule do it? If users can just ask ChatGPT, Claude or Gemini, why build it? Then the route: automate or augment, how much autonomy, the interface, the cost of being wrong.
3. **How it behaves.** What users see, what it does alone, what happens when it's wrong or can't help. Each answer becomes a pattern with a real product example.
4. **Build and test.** The files you need to build a first version.

If the idea doesn't need AI, it says so and helps you build the simple version.

## How to start

The whole skill is one file: [`ax-express/SKILL.md`](ax-express/SKILL.md).

### Claude Code (or another coding agent that reads skills)

1. In your project, make the folder `.claude/skills/ax-express/` and put `SKILL.md` in it.
2. Start a session in your project and type `/ax-express`, or "Let's use AX Express on my idea".
3. It saves each step into an `ax-express/` folder in your project.

### Claude app (claude.ai or desktop)

1. Zip the `ax-express` folder (with `SKILL.md` inside).
2. Upload the zip in the app's skills settings, and turn it on.
3. In a new chat: "Let's use AX Express on my idea."

The app shows each file at the end of its step for you to copy.

### ChatGPT, Gemini or any other chat

1. Open a new chat.
2. Paste the whole `SKILL.md`, then on a new line: `Start AX Express.`
3. It shows each file at the end of its step for you to copy.

## Tips

- A messy idea is fine. It asks one question at a time and offers answers you can tap or change.
- "Not sure" is a fine answer. It suggests a default and moves on.
- Short on time? Say so before Step 4, and it writes the brief and the build prompt first.

## Where the patterns come from

The patterns come from research and vendor guidance: The Shape of AI, Google PAIR, Microsoft HAX, and Anthropic's and OpenAI's guides to building agents. The skill also writes `next-steps.md` with these sources and tips for improving your first build.

The full AX kit, with every pattern, example and source: https://aviadcohen.design/workshop/kit

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use it, change it, share it, and credit Aviad Cohen with a link to this repo.
