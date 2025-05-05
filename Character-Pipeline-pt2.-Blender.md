## Blender
<p align="center">
  <img src="https://i.imgur.com/yxZMPXz.png" width="800">
</p>
This section covers the Blender phase of the character pipeline, beginning with the import of your Daz character via Diffeomorphic, continuing through geometry cleanup, morph management, rigging, and preparing the model for UE5 export.

---

## ♦️Version Compatibility!

To ensure morphs, geografts, and vertex counts behave consistently:

We are using:

- **Blender 2.93 LTS**  
- **Diffeomorphic v1.6.2**

Download here:

- [Blender 2.93 LTS](https://www.blender.org/download/lts/2-93/)
- [Diffeomorphic v1.6.2 Release Notes & Download](https://diffeomorphic.blogspot.com/2022/11/version-162-of-daz-importer-and-mhx.html)

This version pairing ensures:

- Genital geografts are **not auto-merged** unless explicitly set
- Vertex order remains **consistent** with exported OBJ morphs
- **Pipeline reproducibility** across systems

---

## 🏭Understanding the Workflow!

Before diving into the Blender workflow, it's critical to understand the structure and logic behind the steps we’re about to take.

We will be saving out **multiple Blender files**, each dedicated to a specific task in the pipeline. This is essential because **certain operations—like morph export or applying modifiers—can break compatibility or prevent reversibility** later on. Our goal is to ensure morphs and geometry remain usable and reproducible throughout the process.

---

### File Strategy:

We will create and save at least **two key Blender files**:

1. **Base Character File**  
   - Geografts: **Merged**  
   - Subdivision: **1x applied**
   - Purpose: Acts as the **foundation for morph imports** and final UE5 rigging
   - This file is saved and **never altered** beyond cleanup—it’s your **master base**

2. **Morph Exporter File**  
   - Geografts: **Merged**  
   - Subdivision: **1x modifier applied (not applied to mesh yet)**  
   - Purpose: Used to export morphs **one at a time**  
   - Morphs are exported with **Apply Modifiers enabled**, producing **1x subdivided OBJ morphs** that match the base

---

### ‼️Critical Notes:

- This process is **very delicate**.  
- The **order of operations must be followed exactly** or the pipeline **will break**.
- Geograft merging, vertex count preservation, and morph compatibility **are all tightly coupled**.
- Errors here often result in wasted time and broken exports—**be meticulous**.

---

> Proceed slowly, double-check every setting, and always keep backup saves of your `.blend` files at each stage.
---
---
