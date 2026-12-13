# SOONOS Producer Skills

**Take an eight-bar loop from a stiff beat to a finished arrangement.** Five free AI skills for electronic music producers working in Ableton Live, FL Studio, Logic Pro or another DAW.

[Start the 125 BPM session](examples/night-shift.md) · [Download all five](https://github.com/jdadahan/soonos-producer-skills/archive/refs/heads/main.zip) · [Explore SOONOS](https://soonos.life/?utm_source=github&utm_medium=referral&utm_campaign=producer_skills&utm_content=readme_top)

## Which kick hits harder?

[Listen to A and B · 8 seconds](https://raw.githubusercontent.com/jdadahan/soonos-producer-skills/main/examples/kick-bass.mp3) · [Watch the step sequencer · 15 seconds](https://raw.githubusercontent.com/jdadahan/soonos-producer-skills/main/examples/kick-bass.mp4)

Listen to beat three. The first two bars are A, the next two are B. Try headphones before opening the answer.

<details>
<summary>Reveal the edit</summary>

The kick stays identical. In B, the bass note starting on step 7 ends one sixteenth earlier. At 125 BPM that removes 120 ms of overlap. Try both on your own loop before deciding which to keep.

[Run the Kick & Bass exercise](skills/producer-kick-bass/SKILL.md) · [Connect existing SOONOS analyses](https://soonos.life/connect-ai?utm_source=github&utm_medium=referral&utm_campaign=producer_skills&utm_content=kick_bass_challenge)

</details>

## Try one in a minute

Open [Kick & Bass](skills/producer-kick-bass/SKILL.md), copy the instructions into your assistant and try this.

> At 125 BPM my kick hits steps 1, 5, 9 and 13. The bass starts at step 7 and lasts three sixteenths. What should I change first?

The bass reaches step 9. Shorten that note by one sixteenth (120 ms), leave the kick alone and compare both versions. If the kick still feels buried, listen to the bass release. The grid points to a place to listen. Your ears decide whether to keep the change.

## Pick a skill

| Skill | Ask your assistant |
| --- | --- |
| [Drum Groove](skills/producer-groove/SKILL.md) | My hats feel stiff. Give me two takes I can compare without moving the kick. |
| [Kick & Bass](skills/producer-kick-bass/SKILL.md) | My kick disappears on beat three. Check the bass tails before suggesting EQ. |
| [Chord & Melody Lab](skills/producer-chords/SKILL.md) | Keep my bass roots A, F, C, G. Give me a four-bar chord part and a sparse reply. |
| [Loop to Track](skills/producer-arrangement/SKILL.md) | Turn my eight-bar loop into a roughly four-minute club edit at 125 BPM. Leave room for a DJ blend. |
| [Mix A/B](skills/producer-mix-check/SKILL.md) | B sounds louder. Is it actually clearer? Give me a fair comparison and one next move. |

## Install with the skills CLI

```sh
npx skills@1.10.1 add jdadahan/soonos-producer-skills --list
npx skills@1.10.1 add jdadahan/soonos-producer-skills --skill producer-kick-bass
```

Review the files first and choose your assistant when prompted. The CLI requires Node.js and Git. Prefer to skip the terminal? Use the ZIP or paste the instructions below.

## Install or copy

Download the ZIP, unzip it and open `skills/`. Copy the folder you want, including its `SKILL.md`, into the appropriate directory. Back up earlier edits first.

- **Claude Code** uses `~/.claude/skills/`. Try `/producer-arrangement` with your tempo and loop length.
- **Codex** uses `~/.agents/skills/`. Try `$producer-mix-check` with your export notes.
- **Other AI chats** can follow pasted instructions. Paste one skill and your own brief together.

The exercises require no SOONOS account, plug-ins, API key or audio upload. Your AI provider's own limits apply. The instructions do not control your DAW or measure audio by themselves.

## Use an existing analysis

If your assistant supports MCP, [connect SOONOS](https://soonos.life/connect-ai?utm_source=github&utm_medium=referral&utm_campaign=producer_skills&utm_content=readme_connect) and ask it to use a completed analysis. For example, “Use my two completed SOONOS analyses to compare A and B.” Identify the original and revision. The assistant receives the requested data. Access depends on your account, available tools and service status. Pasted instructions alone cannot enable a connector.

These skills request read operations only. Keep unreleased audio private. You can paste measurements and skip the connection entirely. There are no executable scripts or tracking pixels. SOONOS links include campaign tags.

## Taking the track into the booth?

Try [SOONOS DJ Skills](https://github.com/jdadahan/soonos-dj-skills) for set planning and transitions. [Suggest a production challenge](https://github.com/jdadahan/soonos-producer-skills/issues/new) using fictional data.

[CC BY 4.0](LICENSE.md) · Made by SOONOS
