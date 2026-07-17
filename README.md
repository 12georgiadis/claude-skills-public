**English** · [Français](README.fr.md)

# Claude Skills — Game Dev, Security & Art

Open-source skills collection for Claude Code.

## Skills

### Game Development
| Skill | Description |
|-------|-------------|
| `game-design-core` | Loops, motivation, feel, balancing |
| `procedural-generation` | PCG, noise, L-systems, Wave Function Collapse |
| `prompt-to-game` | Natural language → playable games |

### LLM Security
| Skill | Description |
|-------|-------------|
| `llm-security-audit` | OWASP Top 10 for LLMs, prompt injection audit |
| `prompt-injection-defense` | Defense patterns against prompt injection |

### Art / VFX
| Skill | Description |
|-------|-------------|
| `art-consistency` | AI image style consistency, character sheets |

## Install

Symlink to your Claude skills directory:

```bash
for skill in */; do
    [ -d "$skill" ] && ln -sf "$(pwd)/$skill" ~/.claude/skills/
done
```

Source: adapted from [vibeship-spawner-skills](https://github.com/vibeforge1111/vibeship-spawner-skills)

By [Ismaël Joffroy Chandoutis](https://ismaeljoffroychandoutis.com).
