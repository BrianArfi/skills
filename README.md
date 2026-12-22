# skills

**Five agent skills that make the agent write less and check more.**

Most skills are a long prompt. The agent then types thousands of lines of HTML, reads whole documents back, or calls a model once per sentence. In these five a small script does that work. The agent writes a few lines of plain text, the script builds the result, and a check runs before you see it.

## Pick one

| You want | Skill | The agent writes | You get |
|---|---|---|---|
| a slide deck | [Deck Visuals](https://github.com/BrianArfi/deck-visuals) | a text file of about 100 lines | an HTML deck with diagrams, checked for overflow |
| a better README | [Animated README](https://github.com/BrianArfi/animated-readme) | a short plain text script for each animation | a README with animated GIFs and alt text |
| a change in a shared Google Doc | [Google Doc Surgical Edits](https://github.com/BrianArfi/gdoc-surgical) | the exact text to find and its replacement | the edit in place, with other edits and comments kept |
| Indonesian text that sounds human | [ID Voice Gate](https://github.com/BrianArfi/id-voice-gate) | the draft in a text file | a pass or a list of lines to fix |
| drafts that sound like you | [Voiceprint](https://github.com/BrianArfi/voiceprint) | the draft message | a score and the lines that do not sound like you |

## Install

One skill in Claude Code:

```text
claude plugin install deck-visuals --marketplace BrianArfi/skills
```

All of them in Claude Code (take one, or all, not both):

```text
claude plugin install all-skills --marketplace BrianArfi/skills
```

Codex, Cursor and 40+ agents:

```text
npx skills add BrianArfi/skills
```

claude.ai: download the zip from the latest release of one skill and upload it at:

```text
https://claude.ai/customize/skills
```

## What they share

- Plain Python 3.9 or later, nothing else to install, no account and no key. Exception, Animated README: Needs Chrome or Edge and ffmpeg to render the GIFs. Exception, Google Doc Surgical Edits: Needs a Google sign-in. Exception, ID Voice Gate: The judge needs a model (Claude Code or an API). Exception, Voiceprint: Needs an export of your own sent messages.
- Every result is checked, and a problem comes back as one line with the fix.
- They ask before they publish, send or delete.
- In your session they cost about 88 to 97 tokens each until you use them.

## Update

Claude Code: `/plugin marketplace update brianarfi`. Other agents: `npx skills update`.

## Where they live

Each skill has its own repository with docs and issues; this one is generated from them. Report problems there.

## Licence

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
