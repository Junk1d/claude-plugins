# claude-plugins

Eigener Marketplace für Claude. Er listet alle Plugins, die ich nutze, als Verweise auf die Original-Repos.

In Claude hinzufügen: Plugins › Add › Add marketplace › `Junk1d/claude-plugins`

## Enthaltene Plugins

| Plugin | Original-Repo | Skills, u. a. |
|---|---|---|
| `cursor-team-kit` | [cursor/plugins](https://github.com/cursor/plugins) | deslop, thermo-nuclear-code-quality-review |
| `interfaces` | [jakubkrehel/skills](https://github.com/jakubkrehel/skills) | better-interface, better-ui, better-typography |
| `mattpocock-skills` | [mattpocock/skills](https://github.com/mattpocock/skills) | grill-me, improve-codebase-architecture |
| `pstack` | [cursor/plugins](https://github.com/cursor/plugins) | create-verification-skill |
| `oxlint-config` | [cloudflare/oxlint-config](https://github.com/cloudflare/oxlint-config) | migrate-oxlint-config |
| `impeccable` | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | impeccable |
| `emil` | [emilkowalski/skills](https://github.com/emilkowalski/skills) | emil-design-eng, improve-animations |

## Neuen Skill aufnehmen

In `.claude-plugin/marketplace.json` einen Block unter `plugins` ergänzen:

```json
{
  "name": "skill-name",
  "description": "Kurzbeschreibung",
  "source": {
    "source": "git-subdir",
    "url": "https://github.com/anbieter/repo.git",
    "path": "pfad/zum/skill-ordner"
  }
}
```

`path` ist der Ordner, in dem die `SKILL.md` liegt. Mit `"sha": "<voller Commit-Hash>"` in `source` lässt sich ein Stand fixieren.
