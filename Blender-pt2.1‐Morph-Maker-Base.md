# 🧬 PHASE I: Creating Our "Morph Maker" Base

---

## 📁 Project Folder Setup – Start Clean, Stay Sane

Before you open Blender, it’s essential to set up a well-organized project directory. This keeps all your character files, morphs, exports, and work stages tidy — and avoids confusion as the pipeline grows more complex.

### ✅ Recommended Folder Structure:

```plaintext
📁 Akantara_CharacterPipeline/
├── 📁 BlenderFiles/             ← All working .blend files (Base, MorphMaker, ExportPrep, etc.)
├── 📁 Morphs/
│   ├── 📁 CharacterMorphs/       ← One morph = one full character shape
│   │   ├── StarfinderBase.dsf
│   │   ├── Barbarian001.dsf
│   │   ├── Jade.dsf
│   │   └── Venn.dsf
│   │
│   ├── 📁 ShapingMorphs/         ← Generic body/face shaping morphs (sliders, tweaks)
│   │   ├── BustNarrow.dsf
│   │   ├── SpineCurveA.dsf
│   │   ├── ElfTorso.dsf
│   │   └── HeroicShoulders.dsf
│   │
│   └── 📁 GeograftMorphs/        ← Only for anatomy geograft meshes
│       ├── GP_Length.dsf
│       ├── GP_WidthAdjust.dsf
│       └── GP_DepthSmooth.dsf
│
├── 📁 OBJs/                     ← OBJ exports for morph targets
├── 📁 FBX_Exports/              ← Final FBX files for Unreal
├── 📁 Textures/                 ← Consolidated texture files for UE5
└── 📁 Reference/                ← Notes, screenshots, guides, and logs
