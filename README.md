# claude-plugins

Eigener Marketplace für Claude. Er enthält nur Verweise auf Skills in fremden Repos, die dort nicht für Claude gelistet sind.

In Claude hinzufügen: Plugins › Add › Add marketplace › `Junk1d/claude-plugins`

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
