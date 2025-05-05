# 🧬 PHASE I: Creating Our "Morph Maker" Base

## Step 1: Prepare Your Custom Morphs in Daz Studio (Before Opening Blender)

Before launching Blender, you’ll need to extract and organize your morph `.dsf` files manually from Daz Studio.

### ✅ How to Find and Export Specific Morph `.dsf` Files from Daz

#### 🔹 Step 1: Locate the Morph in Daz Studio

* Open the **Parameters** or **Shaping** tab.
* Find the **exact morph** you want to export.

#### 🔹 Step 2: Open Parameter Settings

* Click the **gear icon** next to the morph slider.
* Choose **“Parameter Settings…”** from the dropdown menu.

#### 🔹 Step 3: Find the Source `.dsf` File

* In the **Parameter Settings** window, scroll to the **bottom**.
* Look for the **“Asset”** section.
* Click the **`...`** button to open the morph’s folder location.

#### 🔹 Step 4: Copy the `.dsf` File

* Copy it to your working morph folder, such as:
  `C:\MyProject\CustomMorphs\`

---

### 🗂️ Recommended Folder Structure:

> Setting up your project like this ensures everything stays **organized and easy to navigate**, helping you manage the **complexity of this pipeline** as it evolves.
> You’ll use these folders to store all working Blender files, exported morph OBJs, and final FBX files for Unreal — keeping your assets clean and traceable at every stage.

> Setting up your project like this ensures everything stays **organized and easy to navigate**, helping you manage the **complexity of this pipeline** as it evolves.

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
```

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

   * If you recently copied the file path from Daz Studio, you can **paste it directly** into Blender’s file path field.
   * If you don’t remember the location:

     * Go back into **Daz Studio**
     * Click **File → Save As** (this opens the current working directory)
     * **Copy the file path**
     * Close the Save As window
     * Return to Blender and paste the path into the file browser

2. Locate your character’s `.duf` file.

3. Click the `.duf` file and press **"Import"**.

> Your character will now load into Blender using the base import settings. Next, we’ll fine-tune cleanup, geograft merging, and morph preparation.

---

## Step 4: Rig Visibility & Morph Preparation

### Optional Rig Cleanup

If you're **not planning on using the rig for the geografts** (e.g., genitals), you may go ahead and **delete the genital rig** now to simplify the scene.

> This helps avoid clutter when we convert to the UE5 skeleton with Magic Bones later.

Regardless of whether you delete them:

* **Hide all rigs** in the viewport for clarity.
  You can do this by clicking the eye icon next to each rig in the **Outliner**.

---

## Step 5: Importing Morphs in Blender

1. Select your **character mesh** in the **Outliner**.
2. In the right sidebar, go to the **Daz Importer** tab.
3. Expand **Morphs** under **Global Settings**.
4. You’ll see a series of grouped morph categories.

### ✅ Select & Import the Following Morph Groups:

* **Units**

  * All units (Expressions, Visemes, FACS Units, FACS Expressions) will be selected
  * Just click **OK** to import

* **JCMs** *(Joint Corrective Morphs)*

  * Check the box and import

* **Flexions** *(Muscle & movement helpers)*

  * Check the box and import

* **Custom Morphs**

  * These are morphs you manually added in Daz Studio
  * Use the organized folder structure above to select only what you need

> We will **skip body morphs** at this time. Those will be brought in separately for character creation in Unreal.
Step 6: Merge Geografts (Base + Genital Mesh)

Once you've successfully imported all desired morphs for both the base mesh and any geografts, it's time to merge them:

In the Outliner, expand your collections to locate both the base mesh and the geograft mesh (usually under a separate collection).

Select the geograft mesh first, then Ctrl+click the base mesh to select it second.

In the Daz Importer tab, scroll down and expand the Finishing section.

Click Merge Geografts.

In the dialog box:

Uncheck "Merge UV Layers" (for compatibility and best practice)

Click OK to confirm

You should now see the geograft mesh disappear from the hierarchy, and the base mesh should include all combined geometry. The genitals are now merged into the character body mesh.

You can confirm everything worked by going to the Object Data Properties (green triangle icon) and scrubbing through the Shape Keys to verify morph behavior is preserved.

