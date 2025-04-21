# 🖼 images — Particle Image Assets

The `images` folder is used by Fabled to store `.png` files that are displayed in-game using the **Particle Image** mechanic.

This allows skills to project **custom images using Minecraft particles**, creating highly visual effects such as floating glyphs, class emblems, or spell circles.

---

## 📂 Folder Location

```
/plugins/Fabled/images/
```

---

## 🎯 What Is It Used For?

Images in this folder are used by the **Particle Image** mechanic — a skill component that renders a `.png` image with particles when triggered.

This can be used to:
- Display a static or following image effect
- Show magic runes, icons, or emblems
- Add cinematic or immersive feedback to skill casting

---

## 📁 How to Add an Image

1. Save your image as a `.png` file
2. Place it inside:
   ```
   /plugins/Fabled/images/
   ```
3. In the Web Editor, add a **Particle Image** mechanic to your skill
4. Select the image by filename (without `.png`)

> 📌 Subfolders are not supported — files must be directly in the `images` directory.

---

## 🧱 Recommended Specs

- Format: `.png`
- Dimensions: `32x32` or `64x64` for best performance and readability
- Use bold designs and high contrast colors for visibility

---

## ⚙️ Particle Image Mechanic Settings

These are the configurable fields for the **Particle Image** mechanic in the Web Editor:

| Setting             | Description                                                                 |
|---------------------|-----------------------------------------------------------------------------|
| **Image**            | Name of the `.png` image in the `images` folder (exclude extension)         |
| **Particle**         | The Minecraft particle type to use (e.g. `flame`, `redstone`)              |
| **Scale**            | How large to render the image (e.g. `1.0` = original size)                  |
| **Follow Target**    | If enabled, makes the image follow the skill's target                      |
| **Visibility Radius**| Maximum distance (in blocks) other players can see the image               |
| **Rotate**           | Whether the image should rotate with the target or face the viewer         |

---

## 🧪 Example Use Cases

- 🔥 Fire skill projecting a flame rune over the target
- 🧙‍♂️ Summon animation showing a glowing emblem
- 🌀 Debuff skill that floats a warning icon above an enemy
- ✨ Class-specific skill that uses a faction logo

---

## ✅ Tips

- Preview in-game after upload to fine-tune scale and placement
- Use minimal or bold artwork — small details may not show clearly
- Combine with other mechanics (particles, sounds, messages) for full effect

---

## 🔗 Related Pages

- [[Creating Skills|creating-skills]]
- [[Exporting Files|exporting-files]]
- [[gui.yml|gui-yml]]
