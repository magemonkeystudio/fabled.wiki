# 🎯 Config: Targeting

The `Targeting` section in `config.yml` determines which entity types can be affected by skills.

File location:

    /plugins/Fabled/config.yml

---

## ⚙️ Targeting Options

### `include-npcs: true|false`

- Allow skills to target NPCs (e.g., Citizens).

### `include-mobs: true|false`

- Allow skills to target passive and hostile mobs.

### `include-players: true|false`

- Allow skills to target other players.

### `excluded-entities:`

```yaml
excluded-entities:
  - "armor_stand"
  - "item_frame"
```

- Entity types that should never be targeted by skills (use Bukkit entity names).

---

## 🔗 Related Pages

- [[Creating Skills|creating-skills]]
- [[Config: PvP Rules|config-pvp]]
