# Casey Neistat Perspective Skill

[简体中文](README.md) | **English**

Hi! I’m [degulai](https://github.com/degulai). I researched and open-sourced this AI vlog director and storytelling advisor, drawing on Casey Neistat’s public creative work to distill his storytelling approach, filming techniques, and editing decisions. It is designed for everyday life, travel, entrepreneurship, personal stories, and branded content, from smartphone-shot shorts to longer videos.

I hope this Skill helps every creator turn ordinary moments into stories worth watching.

## What it can do

- Find worthwhile stories in everyday life.
- Plan your narrative, shots, and on-location audio.
- Adapt scripts and shooting plans when reality changes.
- Build a clear edit from accumulated footage.
- Diagnose storytelling, pacing, audience expectations, and endings.

Includes 6 actionable techniques, 3 decision-making models, 8 heuristics, 25 sourced case studies, and filming and editing templates.

## Installation

### One-command installation for Codex

```bash
npx skills add degulai/casey-neistat-perspective -a codex
```

### Manual installation

[Download the complete Skill ZIP](casey-neistat-perspective.zip), extract it, and place the entire `casey-neistat-perspective` folder in your compatible agent’s personal skills directory. For Codex, use `~/.agents/skills/casey-neistat-perspective/`.

Start a new conversation and invoke `$casey-neistat-perspective`, or ask:

> Help me design a 90-second vlog using Casey’s approach. I’m filming alone with a smartphone and visiting a market today.

> Use the Casey Skill. What happened on location was completely different from my script. Help me find a new storyline.

## Repository structure

- [SKILL.md](SKILL.md) — Core workflow and case index
- [Casebook](references/casebook.md) — 25 real creative decisions
- [Filming templates](references/workflow-templates.md) — Planning, shooting, rough editing, and review
- [Voice and sound](references/voice.md) — Narration and location sound
- [Research synthesis](references/extraction.md) — Techniques, models, and limitations
- [Validation report](FIDELITY.md) — Comparative task testing, held-out questions, and limitations

The README is available in English and Simplified Chinese. The current Skill and reference materials are primarily written in Chinese.

## Research and license

This independent, unofficial educational tool draws on public sources and is not affiliated with or endorsed by Casey Neistat. Platform adaptations are hypotheses to test against actual audience data, and the case studies were not all verified shot by shot. Referenced works, interviews, and research remain the property of their respective rights holders.

Thanks to [Huashu / Nuwa Skill](https://github.com/alchaincyf/nuwa-skill) for the open-source method and framework. Original Skill documentation is licensed under the [MIT License](LICENSE); third-party works and quotations remain subject to their respective rights. Issues and pull requests are welcome.
