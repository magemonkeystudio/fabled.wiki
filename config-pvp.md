# ⚔️ Config: PvP Rules

The `pvp` section of `config.yml` defines whether players can damage each other using skills and how targeting is handled in PvP scenarios.

File location:
```
/plugins/Fabled/config.yml
```

---

## ⚔️ PvP Settings

### `allow-pvp-skills: true|false`

- If `true`, players can damage each other using **skills**.
- If `false`, all skill damage targeting players is blocked.

---

### `require-player-consent: true|false`

- If `true`, both players must have PvP enabled (via region or toggle) to allow skill-based damage.

> Works well when paired with WorldGuard or PvP toggle systems.

---

### `friendly-fire: true|false`

- If `false`, players in the same party or team cannot damage each other with skills.

---

## 🔗 Related Pages

- [[Config: Targeting|config-targeting]]
- [[Creating Skills|creating-skills]]
- [[WorldGuard Support|worldguard-yml]]
