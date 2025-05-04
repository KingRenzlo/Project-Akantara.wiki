## Blender
<p align="center">
  <img src="https://i.imgur.com/yxZMPXz.png" width="800">
</p>
This section covers the Blender phase of the character pipeline, beginning with the import of your Daz character via Diffeomorphic, continuing through geometry cleanup, morph management, rigging, and preparing the model for UE5 export.

---

## !!Version Compatibility!!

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

### Step 1: Understanding the Workflow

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

### Critical Notes:

- This process is **very delicate**.  
- The **order of operations must be followed exactly** or the pipeline **will break**.
- Geograft merging, vertex count preservation, and morph compatibility **are all tightly coupled**.
- Errors here often result in wasted time and broken exports—**be meticulous**.

---

> Proceed slowly, double-check every setting, and always keep backup saves of your `.blend` files at each stage.

---

## Step 2: Begin in Blender

1. Open a **new blank project** in **Blender 2.93 LTS**.
2. In the default scene, **delete the default cube** (select it and press `X`, then confirm).

3. On the **right side of the 3D viewport**, open the sidebar (`N` key if it's hidden).

4. Look for the tab labeled **"Daz Importer"** – this appears only if **Diffeomorphic is installed correctly**.

5. Click on the **Daz Importer** tab to open its tools panel.

6. At the top of this panel, click **"Import Daz"** to bring up the file browser.

> This will allow you to select and import your `.duf` file previously exported from Daz Studio.

---

## Step 3: Locate and Import Your `.duf` File

The **Daz Importer** panel uses a simplified file browser that lacks many of the configuration checkboxes shown in the Easy Import panel.  
That’s intentional—we want **maximum manual control**, and we’ll address each element individually as needed.

1. In the **Blender file view**, navigate to the location of your **Diffeomorphic-exported `.duf` file**.

   - If you recently copied the file path from Daz Studio, you can **paste it directly** into Blender’s file path field.
   - If you don’t remember the location:
     - Go back into **Daz Studio**
     - Click **File → Save As** (this opens the current working directory)
     - **Copy the file path**
     - Close the Save As window
     - Return to Blender and paste the path into the file browser

2. Locate your character’s `.duf` file.

3. Click the `.duf` file and press **"Import"**.

> Your character will now load into Blender using the base import settings. Next, we’ll fine-tune cleanup, geograft merging, and morph preparation.
