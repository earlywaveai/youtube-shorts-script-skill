<p align="center">
  <a href="https://animation-agent.whop.site/how-to-make-animated-shorts-with-claude?utm_source=github&utm_medium=readme&utm_campaign=script-skill"><img src="media/janitor.gif" width="300" alt="A stick figure janitor fans a stack of printer paper while the boss laughs"></a>
</p>

# Claude skill for YouTube Shorts scripts

Ask for a Short and Claude writes 30 to 45 seconds that sound like a person telling a story. These are the rules Claude writes our cartoons with, like the one above.

## Install

```bash
npx skills add earlywaveai/youtube-shorts-script-skill
```

In Claude Code you can also add it as a plugin:

```
/plugin marketplace add earlywaveai/youtube-shorts-script-skill
/plugin install early-wave-short-script@early-wave
```

On claude.ai, open [SKILL.md](skills/short-script/SKILL.md), copy all of it and paste it into a chat.

Then type:

> Write me a Short about why cats push things off tables.

[Read what came back](example.md): the title, the script, what we see and hear on every line, and the sources.

## What it does

1. Looks up every fact, or marks it [CHECK] when it can't
2. Thinks of ten different stories and picks one
3. Decides the last line first
4. Writes 90 to 150 words that lead to it
5. Tests the script on two readers who don't know the ending, and fixes what they didn't get
6. Hands over the script with a picture and a sound for every line

It works for Reels and TikTok too, and you can paste in a script you already have.

## Turning the script into a cartoon

Claude can draw it, with free tools: [the five steps](https://animation-agent.whop.site/how-to-make-animated-shorts-with-claude?utm_source=github&utm_medium=readme&utm_campaign=script-skill).

We also sell a kit that has the voice, the scenes and the checks set up for the Claude app on your Mac. It's called [Animation Agent](https://animation-agent.whop.site/?utm_source=github&utm_medium=readme&utm_campaign=script-skill).

## What it runs and sends

It's one text file. It has no code, collects nothing and sends nothing to us. When Claude can search the web, it does so to check facts.

## License

[MIT](LICENSE). Use it, change it, sell the videos you make with it.

Made by Early Wave. Not connected to Anthropic or YouTube.
