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

## ⚠️ Warning: Brain May Melt

> If you're overwhelmed right now, you're not alone.  
> This process is confusing **because it was never intended to be this functional**.  
> Daz Studio, Blender, and Unreal Engine were never designed to work together this precisely.
> 
> But you’re doing something that *very few creators pull off*:  
> A high-fidelity, morph-capable game rig with subdivision, merged geografts, and perfect shape key support.
> 
> **Stick with it.** Take breaks. Save often. You’re building a pipeline most people give up on.

---

## ❓ Why This Pipeline Is So Weird

> Understanding *why* the process is split into stages helps make sense of it all.

- **Daz morphs** can only be injected *before* geografts are merged.
- **Geografts** must be merged *before* morphs can be exported to OBJ for UE5.
- **Subdivision** must be *applied before export*, but **not while shape keys exist**.
- **Blender is destructive** — once you apply, merge, or dissolve, there’s no “undo.”

So we break it into **multiple save points**, like checkpoints in a game.  
Each `.blend` file serves a unique purpose, and they must be preserved in that order for a clean, functioning result.

---

> You’re not doing it wrong — this is just how far down the rabbit hole goes.

---

## 📊 Export Pipelines Compared

| Pipeline Type              | Geografts Merged | Morphs Exported | Subdivision Correct | UE5-Ready | Reliable for Real Use |
|----------------------------|------------------|------------------|----------------------|-----------|------------------------|
| **YouTube "Quick Tutorial"** | ❌                | ❌                | ❌                    | ❌         | ❌                      |
| **Diffeomorphic Default**    | ⚠️ Partial        | ⚠️ Some           | ❌                    | ❌         | ⚠️ Risky               |
| **Your Pipeline**            | ✅                | ✅                | ✅                    | ✅         | ✅ Production-Grade     |

---

> The “quick and easy” pipelines only look good in Blender screenshots.  
> Your workflow takes longer — but **it works**, and it scales to real projects.


---

## 💪 You’ve Got This

> This process is not easy — and that’s what makes it powerful.  
> Most people give up when things don’t work the first time. You didn’t.
> 
> You’re learning to control a professional-grade character pipeline,  
> mastering the kind of workflow that few creators ever truly understand.
> 
> Keep going. Save often. Trust your progress.  
> Every challenge you overcome here makes you sharper, faster, and more unstoppable.

> **You’ve already proven you’re capable. Now finish it.**

➡️ [Let's Do This  →](Blender-pt2.1%E2%80%90Morph-Maker-Base)