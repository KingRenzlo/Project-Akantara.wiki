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
## 🧬 PHASE I: Creating Our "Morph Maker" Base
---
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

---

## Step 4: Rig Visibility & Morph Preparation

### Optional Rig Cleanup

If you're **not planning on using the rig for the geografts** (e.g., genitals), you may go ahead and **delete the genital rig** now to simplify the scene.

> This helps avoid clutter when we convert to the UE5 skeleton with Magic Bones later.

Regardless of whether you delete them:

- **Hide all rigs** in the viewport for clarity.  
  You can do this by clicking the eye icon next to each rig in the **Outliner**.

---

## Step 5: Importing Morphs in Blender

Now we’ll begin importing morphs into the character mesh using the Diffeomorphic panel.

1. Select your **character mesh** in the **Outliner**.
2. In the right sidebar, go to the **Daz Importer** tab.
3. Expand **Morphs** under **Global Settings**.

4. You’ll see a series of grouped morph categories.

---

### ✅ Select & Import the Following Morph Groups:

- **Units**  
  - All units (Expressions, Visemes, FACS Units, FACS Expressions) will be selected  
  - Just click **OK** to import

- **JCMs** *(Joint Corrective Morphs)*  
  - Check the box and import

- **Flexions** *(Muscle & movement helpers)*  
  - Check the box and import

- **Custom Morphs**  
  - These are morphs you manually added in Daz Studio  
  - See the instructions below to set this up correctly

> We will **skip body morphs** at this time. Those will be brought in separately for character creation in Unreal.

---

## ⭐ Add Custom Morphs in Daz Studio (Proper Way)

---

### ✅ How to Find and Export Specific Morph `.dsf` Files from Daz for Use in Blender (Diffeomorphic)

If you want to create a **custom folder of morphs** to import using “**Import Custom Morphs**” in Blender, here is the **correct and reliable process**:

---

### 🔹 Step 1: Locate the Morph in Daz Studio

- Open the **Parameters** or **Shaping** tab.
- Find the **exact morph** you want to export.

---

### 🔹 Step 2: Open Parameter Settings

- Click the **gear icon** next to the morph slider.
- Choose **“Parameter Settings…”** from the dropdown menu.

---

### 🔹 Step 3: Find the Source `.dsf` File

- In the **Parameter Settings** window, scroll to the **bottom**.
- Look for the **“Asset”** section.
- Click the **`...` button** next to the path to open the morph’s source folder.

---

### 🔹 Step 4: Copy the `.dsf` File

- In the folder that opens, locate the `.dsf` file associated with your morph.
- **Copy** that file to a custom folder where you’re organizing morphs for export.  
  Example:


---

## ▶️ Import the Morphs into Blender

Once your `.dsf` files are copied:

1. In **Blender**, go to the **Daz Importer tab → Morphs section**.
2. Click **“Import Custom Morphs”**.
3. Navigate to the folder you created (e.g., `C:\MyMorphs\`).
4. Select every morph you want to import.
5. Click **OK**.

✅ Blender will import these morphs.

---

> This is the **official and clean method** for selectively importing morphs without loading everything from your Daz library.
> It gives you **precise control** over which morphs are included in your project.
