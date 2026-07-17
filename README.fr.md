[English](README.md) · **Français**

# Claude Skills — Jeu vidéo, sécurité & art

Collection de skills open-source pour Claude Code.

## Skills

### Développement de jeu
| Skill | Description |
|-------|-------------|
| `game-design-core` | Boucles, motivation, feel, équilibrage |
| `procedural-generation` | PCG, bruit, L-systems, Wave Function Collapse |
| `prompt-to-game` | Langage naturel → jeu jouable |

### Sécurité LLM
| Skill | Description |
|-------|-------------|
| `llm-security-audit` | OWASP Top 10 pour les LLM, audit d'injection de prompt |
| `prompt-injection-defense` | Patterns de défense contre l'injection de prompt |

### Art / VFX
| Skill | Description |
|-------|-------------|
| `art-consistency` | Cohérence de style pour l'image IA, feuilles de personnage |

## Installation

Créer un lien symbolique vers votre dossier de skills Claude :

```bash
for skill in */; do
    [ -d "$skill" ] && ln -sf "$(pwd)/$skill" ~/.claude/skills/
done
```

Source : adapté de [vibeship-spawner-skills](https://github.com/vibeforge1111/vibeship-spawner-skills)

Par [Ismaël Joffroy Chandoutis](https://ismaeljoffroychandoutis.com).
