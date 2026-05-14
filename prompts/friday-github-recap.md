# Friday GitHub Recap

**Use case**: You have an AI agent (Hermes, or any agent that can read GitHub and send messages). You want a Friday afternoon summary of what you actually shipped that week, written in a real human voice, not a list of commit messages.

**Use this prompt to get the agent producing the right voice on the first try.** Once it lands, ask the agent to save the pattern as a skill so you can trigger it later with two words.

## The prompt

```
Read my GitHub commits from user [your username] for the past 7 days. Then write me a Friday recap message. Rules: open with one casual sentence summarizing the week. Group commits by repo. For each repo, write 1-2 sentences interpreting what happened, not just listing commit messages. Use lowercase casual tone. Write dates as days of the week (Tuesday, yesterday), never ISO timestamps. No bullet points, no markdown headers, no emojis except maybe one at the very end. End with one observation about the week. Total length: 5-8 sentences maximum. Sound like a thoughtful friend, not a corporate Slack bot.
```

## How to customize

**Swap your GitHub username** in `[your username]`.

**Adjust the voice** by editing the "casual tone" line. Some options:
- Replace with "professional but warm" if you want to share the recap with your team.
- Replace with "raw and direct, like texting a co-founder" if you want it sharper.
- Replace with "in the voice of a Berlin-based builder, slightly dry" or whatever fits your voice. Be specific. Generic voice descriptions produce generic output.

**Adjust the structure**: if you want each repo to get more depth, change "1-2 sentences" to "2-3 sentences." If you want a single combined paragraph rather than per-repo grouping, remove the grouping rule.

**Adjust the length**: 5-8 sentences works for a single day's read. If you want a longer reflective version for end-of-month, change to "12-18 sentences" and add "include one paragraph on what changed about how you work this month."

## Once it lands

Ask the agent to save this as a reusable skill. Phrase it like:

```
Save this pattern as a skill. Trigger phrases: "friday recap", "weekly github". Document the GitHub endpoint to hit, the fallback logic if the events feed truncates, the voice rules, and the structure. Save it to your skills folder so you can auto-load it next time.
```

The agent writes the skill file. From then on, typing "friday recap" loads the skill and runs the task without you having to paste the prompt again.

## Pairs with

`SETUP.md` Section 9. The "save the pattern as a skill" beat happens after you've used this prompt at least once and like the output.
