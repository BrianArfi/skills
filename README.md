# skills

Agent skills by Brian Arfi for Claude Code, Codex, Cursor and other agents. 4 skills, one marketplace.

| Skill | What it does | Install in Claude Code |
|---|---|---|
| [Deck Visuals](https://github.com/BrianArfi/deck-visuals) 2.0.0 | HTML slide decks that show ideas as pictures and keep exact words as text | `claude plugin install deck-visuals --marketplace BrianArfi/skills` |
| [Animated README](https://github.com/BrianArfi/animated-readme) 1.0.0 | Write a README people get in ten seconds, with animated GIFs rendered from HTML | `claude plugin install animated-readme --marketplace BrianArfi/skills` |
| [ID Voice Gate](https://github.com/BrianArfi/id-voice-gate) 2.0.0 | Catch AI Indonesian that reads like a translation before anyone else reads it | `claude plugin install id-voice-gate --marketplace BrianArfi/skills` |
| [Voiceprint](https://github.com/BrianArfi/voiceprint) 2.0.0 | Check that messages your AI drafts in your name sound like you | `claude plugin install voiceprint --marketplace BrianArfi/skills` |

## Install all of them

Claude Code:

```text
/plugin marketplace add BrianArfi/skills
/plugin install deck-visuals@brianarfi
/plugin install animated-readme@brianarfi
/plugin install id-voice-gate@brianarfi
/plugin install voiceprint@brianarfi
```

Codex, Cursor and 40+ agents:

```text
npx skills add BrianArfi/skills
```

## Update

Claude Code: `/plugin marketplace update brianarfi`. Other agents: `npx skills update`.

## Licence

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

This repository is generated from the repository of each skill. Report problems there.
