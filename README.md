[Virtual Influ](https://virtualinflu.ai?utm_source=github&utm_medium=directory&utm_campaign=skills-repo) — a studio for filming a realistic AI influencer across shots.

# virtualinflu-skills

Agent skills for planning short videos with a **fictional** AI influencer.

The hard part of an AI influencer is not one good image — it is the fourth video
still looking like the same person. These skills handle the part before
generation: the character sheet, the shot list, and the prompt per shot, written
so that one locked scene does not turn into three different faces.

## Skills

| Skill | What it does |
|---|---|
| [`ai-influencer-shot-planner`](skills/ai-influencer-shot-planner/SKILL.md) | Turns one line of idea into a locked character sheet, a 3-shot table, and one image prompt plus one motion prompt per shot. Includes five recurring formats (outfit change, café reveal, street walk, get ready with me, first bite). |

## Install

Claude Code, Codex, Cursor and other clients that read `SKILL.md`:

```sh
npx skills add TJLDC/virtualinflu-skills
```

Or copy the skill folder into your client's skills directory:

```
skills/ai-influencer-shot-planner/
```

## Example

Ask for a post:

> Nia, 62, secondhand fashion creator. She finds a leather jacket at a flea
> market and tries it on in a mirrored elevator. 8 seconds.

The skill returns a character sheet (repeated verbatim in every prompt), three
shots of 3/3/2 seconds with framing and action, an image prompt and a motion
prompt per shot, a credit estimate, and a link to build it.

## What it will not do

- **No lip-sync promises.** A shot plan cannot make a model sync a mouth. Plan
  silent performance unless the tool has proven sync on that format.
- **No real people.** Fictional characters only. A real face in the reference is
  a rights problem, not a styling detail.
- **No renders.** The skill plans; the studio generates. Nothing here calls a model.

## License

MIT. The prompts are yours to reuse and adapt.
