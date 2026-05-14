# q-hermes-setup

The setup notes, the prompt, and the SKILL.md file from the Hermes Friday GitHub agent.

> An agent that reads my GitHub commits every Friday and texts me a recap. After I told it once how I wanted the recap to sound, it wrote its own skill file documenting how to do it. This repo is everything I'd need to share with someone who wants to build the same thing.

## What's in this repo

| File | What it is |
|------|------------|
| [`SETUP.md`](SETUP.md) | The full step-by-step setup. From zero to a working agent in your Telegram. Includes the gotchas (Anthropic billing, PATH issues, commented .env variables) that aren't in the official docs. Start here. |
| [`prompts/friday-github-recap.md`](prompts/friday-github-recap.md) | The exact prompt I used to get the agent producing the right recap voice. Copy, paste, swap your GitHub username. |
| [`skills/friday-github-recap/SKILL.md`](skills/friday-github-recap/SKILL.md) | The skill file Hermes wrote on my computer after I taught it the task once. The artifact the video is about. Added once Phase 1 is locked. |

## What this is for

You watched the video where an AI agent wrote its own instructions after being taught once. You commented HERMES on the post. You got sent here. This is everything I'd need to share with a friend to set up the same agent.

The interesting thing isn't the agent. It's the skill. Read `SETUP.md` from top to bottom, then read the skill file. The skill is the punchline.

## Who built this

[@qendresahhoti](https://instagram.com/qendresahhoti) on Instagram, [@qbuilder](https://tiktok.com/@qbuilder) on TikTok.

If you build something on top of Hermes after reading this, send me a DM. I read them all.

## What Hermes is

Open-source AI agent framework from Nous Research. Lives on your machine, talks to you in Telegram (or Discord, Slack, Signal, WhatsApp, email), runs scheduled jobs, remembers across sessions, can spawn subagents. Repo: [github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent).

## License

MIT. Use, modify, share. Credit appreciated, not required.
