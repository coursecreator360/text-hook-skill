# Text Hook skill for Claude

A Claude skill that writes the **text hook** for your short-form videos: the words on screen in the first frame, up for
about the first three seconds.

Your hook is three layers stacked on top of each other, and most people only use one:

1. **The verbal hook:** what you say first.
2. **The text hook:** the words on screen. They should not repeat what you say. They point at the same idea from a
   different angle, and they make your video work on mute.
3. **The visual:** what is moving on screen.

This skill nails layer two. Give it your script, transcript or video and it gives you ten text hook options across
proven shapes, checks every one against hard rules (length, truth, no repeating your words, the mute test), and
recommends one with the reason why.

## Download

**[Download text-hook.zip](https://github.com/coursecreator360/text-hook-skill/releases/latest/download/text-hook.zip)**

## Install

**Claude app (web, desktop):**
1. Download `text-hook.zip` above. Do not unzip it.
2. In Claude, open **Settings**, go to **Capabilities**, and find **Skills**.
3. Choose **Upload skill** and pick `text-hook.zip`.
4. Make sure the skill is switched on.

**Claude Code:**
Unzip it and put the `text-hook` folder inside the `skills` folder of your Claude Code settings folder (the hidden
`.claude` folder in your home folder for all projects, or in one project's folder for just that project).

## Use it

Start a chat and paste your script or transcript (the whole thing, not just the first line), plus one line on what is
on screen in the first seconds. For example:

> Write the text hook for this reel. On screen: me at my desk holding my phone. Script: ...

Or ask it to grade a text hook you already have:

> Grade my text hook "Why your content isn't working" for this script: ...

You get one pick with the reason, ten options, and which candidates were cut and why.

**Make it yours:** when you pick or reject a text hook, tell Claude why in your own words and keep that list. Paste it
in next time and the skill will write to your taste. Your taste beats every rule in the skill.

## What is inside

| File | What it does |
|---|---|
| `text-hook/SKILL.md` | The step-by-step process Claude follows |
| `text-hook/references/rules.md` | The laws, the formula, the shapes with examples, and the form rules |

## License

Released under [CC BY 4.0](LICENSE). Share it and adapt it; credit CC360.
