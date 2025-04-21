# 🧙 Creating Classes

The **Classes** tab in the Fabled Web Editor lets you define playable RPG classes or races, including level scaling, skill trees, permissions, and icons.

---

## ➕ Creating a New Class

1. Click on the **Classes** tab at the top of the editor.
2. Use the ➕ **Add Class** button in the left sidebar.
3. Name your new class and start editing its properties in the right panel.

---

## 🧾 Class Fields & Configuration

### 🧑‍🎓 Basic Info

- **Name** – Internal name of the class (used in files and permissions).
- **Prefix** – Title displayed before the player’s name (e.g., `&6[Knight]`).
- **Group** – Logical grouping (e.g., `class`, `race`, `job`). Players can belong to one class per group.
- **Mana Name** – Custom label for mana (e.g., `Energy`, `Focus`).
- **Action Bar** – Optional custom text to show in the action bar (supports variables).

---

### 🔼 Progression

- **Max Level** – Highest level this class can reach.
- **Exp Sources** – Select how the class gains XP (e.g., Mobs, Blocks, Orbs).
- **Parent** – The class this one professes from (e.g., Knight's parent = Fighter).

> Players can only profess into this class once they meet the parent class requirements.

---

### 🔐 Permissions

- **Permission Required** – Toggle whether a permission node is needed to use this class.
  - Format: `fabled.class.<classname>`

---

### ❤️ Stats & Attributes

- **Health** – Base health for the class.
- **Mana** – Base mana for the class.
- **Mana Regen** – Mana regenerated per tick (interval is set in `config.yml`).

#### 🧪 Custom Attributes

- You can set values for all defined attributes (e.g., Strength, Vitality, Agility).
- Drag & drop your `attributes.yml` file into the editor to load your custom attributes.

---

### 🌲 Skill Tree

- **Skill Tree Type** – Determines layout style of the skill GUI:
  - `Custom`, `Requirement`, `Basic Horizontal`, `Basic Vertical`, `Level Horizontal`, `Level Vertical`, `Flood`
- **Skills** – Select which skills this class can use.

> Skill requirements, levels, and layout depend on your tree type.

---

### 🧰 Restrictions

- **Unusable Items** – Blacklist of items this class cannot use.
  - Example: Swords, Bows, Diamond Armor

---

### ⭐ Icon

- **Icon** – Select or upload an item to represent this class in menus.

---

### 🔀 Combo Starters

Combo starters let players activate special skills using input sequences (e.g., `L R R`).

- **Combo Material List** – A list of materials that are allowed (or disallowed) as combo starters.
- **Inverted Setting** – If inverted, the materials in the list are *not* allowed as combo starters; all others are.
- If a material is not listed and the list is not inverted, it cannot be used to initiate a combo.

> Combo logic is configured in the `config.yml` under the combo section.

---

## 💾 Saving & Exporting

Once you're done editing:

- Click 💾 **Save** to export the current class.
- Or click 📤 **Upload All to Server** to export everything.
- The resulting file will be saved as:
  ```
  /plugins/Fabled/classes.yml
  ```

Reload the plugin with:
```
/fabled reload
```

---

## 🧪 Testing Your Class

- Use `/class select <name>` to try your class in-game.
- Use `/class skill` to assign unlocked skills to your casting bar or GUI.
- Make sure XP sources are enabled in `config.yml`.

---

## 🔗 Related Pages

- [[Creating Skills|creating-skills]]
- [[Creating Attributes|creating-attributes]]
- [[Skill Tree Layouts|skill-tree-layouts]]
- [[Class Progression & Profession|professions]]
