# 🗂️ Blender Save File Naming Convention – Akantara Pipeline

This format tracks every stage of asset development. Use it to name and identify `.blend` saves precisely and keep your project airtight.

---

## 🔤 Full Filename Format

```
[STAGE]_[CHARACTER]_V#[OptionalDesc]_[KEYCODES].blend
```

**Example:**
```
MM_BarbChar_V2_EGJCWS1U8XTM.blend
```

---

## 🧩 Stage Prefixes

| Code  | Meaning                                  |
|-------|------------------------------------------|
| MM    | Morph Maker Stage – built for clean morph target extraction |
| BM    | Base Master Stage – finalized base for animation, LODs, and UE5 export |

---

## 🧍 Character Identifier

Use a consistent label for each character:

| Code         | Meaning                |
|--------------|------------------------|
| BarbChar     | Barbarian base female  |
| GiantChar    | Giant NPC or boss rig  |
| ...          | *(Add others as needed)* |

---

## 🧠 Key State Codes

| Code   | Meaning                                                                 |
|--------|-------------------------------------------------------------------------|
| E      | Eyes added and rigged                                                  |
| G      | Geografts merged (e.g., anatomy shells)                                |
| U#     | UVs merged. & tile count (e.g., `U2`, `U8`)                            |
| J      | Jiggle bones added and correctly named                                 |
| C      | Control bones added and parented correctly                             |
| W      | Weight painting finalized                                              |
| B      | Mouth-Bag added from Metahuman donor                                   |
| S1     | Subdivision Level 1 (used for morph targets)                           |
| S2     | Subdivision Level 2 (final game mesh / LOD0)                           |
| X      | Snap to symmetry applied (pre-mirror fix for weight paint)             |
| Q      | Triangulated geometry applied (Final export topology)                  |
| T      | Successfully tested in Unreal Engine                                   |
| M      | Morphs added and working (can include blendshapes, facial, etc.)       |
| D      | Dissolved or removed unnecessary geometry (e.g., eyes, mouthbags, etc.)|

---

## 📋 Best Practices

- **Do not rename vertex groups** until **after mirroring** if using Blender's vertex group mirror workflow.
- **Keep save files at major milestones** – do not overwrite without versioning (`_V1`, `_V2`, etc.).
- Always **test in UE5** and tag with `T` once verified working with animations or physics.
- Use the `_MM_` stage for morph prep, `_BM_` for game-ready export states.
