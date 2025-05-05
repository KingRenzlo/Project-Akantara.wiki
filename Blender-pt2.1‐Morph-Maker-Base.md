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

3. Click the `.duf` file and press **"Import Daz"**.

> You may receive warnings like **"Some assets could not be converted to HD"** or **"Assets not found"**. These are safe to ignore as long as your character loads correctly.

## Once imported:

* You will see **two collections** in the Outliner: one for the base character and one labeled **HD**.
* Expand the collections. Delete everything under the **HD collection**.
* You should now have only:

  * Your base mesh
  * The base rig
  * Any geograft mesh and rig

> This leaves us with the proper base to build our Morph Maker file.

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
4. You’ll see a list of morph categories. Import them one at a time:

### ✅ Select & Import the Following Morph Groups (One at a Time):

* **Facial Animations**  
  - Units, Expressions, Visemes, FACS Units, and FACS Expressions
* **JCMs** *(Joint Corrective Morphs)*
* **Flexions** *(Muscle & movement helpers)*
* **Custom Morphs** *(Your exported Character and Shaping`.dsf` files we made folders for earlier)*
> Just click **OK** in each to import 

Once done:

* Select your **base mesh** and test the **shape keys** in the **Object Data Properties** panel.
* Then select the **geograft mesh**, and test that its shape keys are also present and working correctly.

---
## ⏯ Importing Custom Morphs for the Geograft Mesh

Before merging geografts, we need to import any custom morphs specific to the **geograft mesh**.

1. In the **Outliner**, locate and select the **geograft mesh** (e.g., genitals).
2. With it selected, go to the **Daz Importer → Morphs** section in the right sidebar.
3. Click **Import Custom Morphs**.
4. In the file dialog that appears, navigate to your `📁 GeograftMorphs` folder.
5. Select all `.dsf` files you want and click **OK**.

> ✅ You can now test that these morphs appear as **Shape Keys** under the green triangle tab (**Object Data Properties**).
# 🔗 Merging Geografts into the Base Mesh (Blender)

Once all desired morphs have been imported into both the **base mesh** and the **geograft mesh**, it's time to **merge them together** so the character becomes a single unified mesh for export and morph baking.

---

## Step 1: Locate the Geograft and Base Mesh

1. In the **Outliner**, locate your **geograft mesh** (e.g., genitals).
   - It will usually be nested under its own rig hierarchy.
   - You may need to expand the rig structure to find the actual **orange triangle mesh object**.

2. Also identify the **base character mesh** (this should already be visible).

---

## Step 2: Merge Geografts

1. In **Object Mode**, select the **geograft mesh** first.
2. Hold **Ctrl** and **select the base mesh second**.

> Blender uses the *last selected* object as the active target for merging.

3. With both selected, go to the **Daz Importer tab → Finishing section**.
4. Click **“Merge Geografts”**.
5. In the popup window:
   - **Uncheck “Merge UV layers”** (we will control this manually later for final export consistency).
   - Click **OK**.

---

## Step 3: Verify the Merge

- The geograft mesh should now **disappear** from the Outliner.
- The base mesh should now visibly include the geograft’s geometry.
- Select the base mesh, go to the **green triangle tab** (Object Data Properties), and test a few **Shape Keys**.
  - Ensure that both base morphs and geograft morphs (if imported) are still functional.

---

> If all looks correct — the mesh is unified, morphs are working, and no visible seams exist — you’ve successfully merged the geograft!

---
## 📨 Exporting Morphs from the Morph Maker Base

Once your mesh is fully set up — geografts merged and all morphs imported — it’s time to **export your morphs as OBJ files** for later use in Unreal Engine or morph baking.

---

### Step 1: Prepare a Morph for Export

1. Select your **base mesh** in **Object Mode**.
2. In the **Object Data Properties** tab (green triangle), locate the **Shape Keys** section.
3. **Turn ON only one shape key at a time** by setting its slider to `1.000`.
4. **Double-click the name** of the shape key and **copy it exactly** — this will be used to name the OBJ export.

---

### Step 2: Confirm Modifier Settings

Before exporting, ensure your **Subdivision Surface** modifier is present and configured properly:

1. In the **Modifiers** tab (wrench icon):
   - Ensure there is a **Subdivision Surface** modifier on the mesh.
   - Both **View** and **Render** should be set to **1**.
   - The modifier should be **visible** (eyeball icon enabled) but **not applied** yet.

---

### Step 3: Export the Morph as OBJ

1. With the **single morph active**, go to **File → Export → Wavefront (.obj)**.
2. In the export settings:
   - **Apply Modifiers**: ✔️ (Check this ON — this will apply the 1x subdivision)
   - **Include Normals**: ✔️
   - **Include UVs**: ✔️
   - **Write Materials**: ❌ (Optional, uncheck to avoid clutter)
   - **Keep Vertex Order**: ✔️ (VERY IMPORTANT)

3. Name the file exactly as the copied shape key name (e.g., `StarfinderBase_NoseWide.obj`).
4. Save it to your **Morph OBJs** folder.

---

### Step 4: Repeat for Each Morph

- **Reset the previous morph to `0`** before enabling the next one.
- **Only one morph should be active at a time**.
- Repeat **Steps 1–3** for every morph you plan to export.

---

> Once all morphs are exported, you’ll be ready to bake them into your final UE5 pipeline or prepare them for integration into your master character asset.


