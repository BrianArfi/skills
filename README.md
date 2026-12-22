# skills

**Seven agent skills that make the agent write less and check more.**

Most skills are a long prompt. The agent then types thousands of lines of HTML, reads whole documents back, or calls a model once per sentence. In these seven a small script does that work. The agent writes a few lines of plain text, the script builds the result, and a check runs before you see it.

![Animated tour of the seven skills, one card each: change one line of a shared Google Doc, catch Indonesian text that reads like a translation, check that a draft sounds like you, slides from a short text file, a README with animated pictures, a prototype people can click, and comments pinned to the exact spot.](docs/hero.gif)

## Pick one

| You want | Skill | The agent writes | You get |
|---|---|---|---|
| a slide deck | [Deck Visuals](https://github.com/BrianArfi/deck-visuals) | a short text file, 74 lines for nine slides | an HTML deck with diagrams, checked for overflow |
| a better README | [Animated README](https://github.com/BrianArfi/animated-readme) | the words of each picture and the README | GIFs, their alt text and a README that is checked |
| a clickable prototype people can comment on | [AI Prototype Kit](https://github.com/BrianArfi/ai-prototype-kit) | a text file with the screens | a prototype to click, with comments on it |
| comments on a page you share | [Artifact Comments](https://github.com/BrianArfi/artifact-comments) | one command | comments pinned to the exact spot, and an agent that answers them |
| a change in a shared Google Doc | [Google Doc Surgical Edits](https://github.com/BrianArfi/gdoc-surgical) | the exact text to find and its replacement | the edit in place, with other edits and comments kept |
| Indonesian text that sounds human | [ID Voice Gate](https://github.com/BrianArfi/id-voice-gate) | the draft in a text file | a pass or a list of lines to fix |
| drafts that sound like you | [Voiceprint](https://github.com/BrianArfi/voiceprint) | the draft message | a short voice card, and for each draft a score with the lines that do not sound like you |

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

## Measured

| Skill | What | Before | Now | Times |
|---|---|---|---|---|
| Deck Visuals | Nine slides from a one page brief: text the agent writes | 15,976 tokens | about 3,000 tokens | 5x fewer |
| Deck Visuals | The same nine slides: the whole run | $0.44, 162 s | $0.12 to $0.14, 80 s | 3x cheaper, 2x faster |
| Animated README | Render three GIFs | 53 s | 8.5 s | 6x faster |
| Animated README | Write a README and its three GIFs: the whole run | $0.29, 207 s | $0.16, 68 s | 1.8x cheaper, 3x faster |
| AI Prototype Kit | A prototype of 6 screens: text the agent writes | 16,631 tokens | 2,623 tokens | 6x fewer |
| AI Prototype Kit | The same prototype: the whole run | $0.40, 167 s | $0.13, 86 s | 3x cheaper, 1.9x faster |
| Artifact Comments | Look for new comments when there are none | 728 tokens | 7 tokens | 104x fewer |
| Google Doc Surgical Edits | Fix one line in a 40 page document | 27,577 tokens | 83 tokens | 332x fewer |
| Google Doc Surgical Edits | Update one table cell in it | 27,562 tokens | 105 tokens | 262x fewer |
| ID Voice Gate | Check many texts at once, per text, same model | 52,786 tokens | about 870 tokens | about 60x fewer |
| ID Voice Gate | Check one text alone, same model | 52,786 tokens | about 8,050 tokens | 6.5x fewer |
| Voiceprint | What the agent reads before it writes one message | 1,814 tokens | 342 tokens | 5x fewer |

Old version against new version on one computer, December 2026. The README of each skill says how each number was measured.

## What you need

Python 3.9 or later. No packages, no account and no key, except:

- Deck Visuals: an installed Chrome or Edge, for the check and the exports
- Animated README: an installed Chrome or Edge
- AI Prototype Kit: an installed Chrome or Edge, and a free Cloudflare account only for a link that stays
- Artifact Comments: nothing on your own computer, and a small server or a free Cloudflare account for a page that is online
- Google Doc Surgical Edits: a Google sign-in (the demo works without one)
- ID Voice Gate: a model for the full check: a Claude Code, Codex or Gemini login, or an API key
- Voiceprint: messages you already sent: your Claude Code history, or an export from a chat app or mail

## What they share

- Every result is checked, and a problem comes back as one line with the fix.
- They ask before they publish, send or delete.
- In your session they cost about 88 to 125 tokens each until you use them.

## Update

Claude Code: `/plugin marketplace update brianarfi`. Other agents: `npx skills update`.

## Where they live

Each skill has its own repository with docs and issues; this one is generated from them. Report problems there.

## Licence

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
