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

## Step 6: Locate the Geograft and Base Mesh

1. In the **Outliner**, locate your **geograft mesh** (e.g., genitals).
   - It will usually be nested under its own rig hierarchy.
   - You may need to expand the rig structure to find the actual **orange triangle mesh object**.

2. Also identify the **base character mesh** (this should already be visible).

---

## Step 7: Merge Geografts

1. In **Object Mode**, select the **geograft mesh** first.
2. Hold **Ctrl** and **select the base mesh second**.

> Blender uses the *last selected* object as the active target for merging.

3. With both selected, go to the **Daz Importer tab → Finishing section**.
4. Click **“Merge Geografts”**.
5. In the popup window:
   - **Uncheck “Merge UV layers”** (we will control this manually later for final export consistency).
   - Click **OK**.

---

## Step 8: Verify the Merge

- The geograft mesh should now **disappear** from the Outliner.
- The base mesh should now visibly include the geograft’s geometry.
- Select the base mesh, go to the **green triangle tab** (Object Data Properties), and test a few **Shape Keys**.
  - Ensure that both base morphs and geograft morphs (if imported) are still functional.

---

> If all looks correct — the mesh is unified, morphs are working, and no visible seams exist — you’ve successfully merged the geograft!

### ⚠️🚨 CRITICAL WARNING – DO NOT OVERWRITE 🚨⚠️

🛑 Once geograft is merged, **do not save over this file.**  
This process locks the topology — importing further Daz morphs will no longer work correctly.

---

### 🔄 Step 9: Snap Symmetry Before Export

Before exporting your morph OBJ:

- Enter Edit Mode on the base mesh  
- Go to the Mesh menu → Snap → **Symmetrize Topology**

This ensures perfect symmetry across the X-axis, which is critical for matching vertex indices during morph application.

---

### 🧩 Step 10: Final Preparation Before Exporting Morph OBJs

Before exporting a morph:

- With the **mesh selected**, press `Ctrl + A` → choose **All Transforms**  
  → This applies Location, Rotation, and Scale to the mesh  
  → Ensures the exported OBJ matches the original coordinate space




### 💾 Step 11: Immediately **save a new copy**, e.g.:  
`SF_MorphBase_Ready.blend`
This will serve as this current morph groups Master. Any new morphs will have to be applied to the Pre_Geo-Merged version.


## 🧾 Exporting Morphs from the Morph Maker Base

Once you’ve tested your shape keys and confirmed the geografts and character mesh have morphs working correctly and have symmetrized, you can begin exporting them one at a time as OBJ files for Unreal Engine morph target use.

---

### Step 12: Activate One Morph at a Time

1. Go to the **Object Data Properties** tab (green triangle).
2. Scroll to the **Shape Keys** list.
3. **Turn on one morph at a time** by setting its value to `1.000`.
4. **Double-click** the name of the shape key and **copy it to clipboard** – you’ll use this as the OBJ file name.

---

### Step 13: Confirm Modifier Settings

Before exporting, make sure your **Subdivision Surface** modifier is configured and placed correctly:

1. In the **Modifiers** tab (wrench icon):
   - Add a **Subdivision Surface** modifier if not already present.
   - Set both **View** and **Render** to **1**.
   - **Drag the Subdivision Surface modifier to the TOP of the modifier stack**, above the Armature or any others.

> This ensures the morph is exported with subdivision applied *before* any other deformation.

---


---


### 📤 Step 14: Export the OBJ

With the morph still active (1.0), go to **File → Export → Wavefront (.obj)**

#### In the export settings:
- ✅ Apply Modifiers: ON  (**VERY IMPORTANT**)
- ✅ Selection Only: ON  
- ✅ Include Normals: ON  
- ✅ Write UVs: ON  
- ✅ Keep Vertex Order: ON (**VERY IMPORTANT**)

#### ⚠️ Orientation Warning – Critical for Morphs

Diffeomorphic uses Blender’s default orientation (`-Y Forward, Z Up`) for general exports —  
but OBJ morph targets must use **`Y Forward, Z Up`** to match Daz Studio’s coordinate system and maintain vertex order.

If you use the wrong orientation (`-Y Forward`), your morph will **not apply correctly**,  
even if the mesh appears identical.

✅ Correct Settings:  
- Forward: `Y Forward`  
- Up: `Z Up`  
- Keep Vertex Order: ✅ ON

💾 Save the file to your `/OBJs/` folder using the same name as the shape key.

💡 **Pro Tip:** Save a Blender OBJ Export Preset with  
`Apply Modifiers` and `Keep Vertex Order` enabled — for consistent morph exports to Unreal.

🔁 Repeat this process for each morph you want to export.  
➡️ Only one morph should be active at a time during export.

---

---

### 📂 Step 14: Open Your Morph Finisher File

Open the `MorphFinisher.blend` file that was saved earlier during your **Master Base Character Creation** process.

This file already includes:

- Your finalized base mesh  
- Subsurf applied  
- Weight painting and rigging completed  
- Correct vertex count and geometry

You will now begin adding morph shape keys to this file.

---


---

### ⬇️ Step 15: Import Your Morph OBJs

Inside this new file:

- Create a new **Collection** in your scene called `Morphs`  
- Import each OBJ morph you’ve exported (one at a time):  
  → `File → Import → Wavefront (.obj)`

After each OBJ is imported:

1. Select the imported mesh  
2. Shift-click the base mesh (select it **last**)  
3. Use `Object → Join as Shapes` to add it as a **Shape Key**  
4. Rename the shape key clearly (e.g., `Bust_Lift_A`, `Arms_Upper_Definition`, etc.)

💾 Once all morphs are added, save the file:  
**Example:** `SF_MorphMaster_Unstripped.blend`

---

### 🧩 Step 16: Finalize for Unreal Export

At this point, your file contains:

- All morphs as shape keys  
- Full rigging and weight painting  
- Clean vertex order  
- Final vertex count: **60,336** (after stripping)

➡️ This is your **master character file**

---

Before export to Unreal Engine:

- Enter **Edit Mode**
- **Dissolve the following geometry**:
  - `GP_Rectum`  
  - `GP_Vagina`  
  - `Sclera`  
  - `Irises`  
  - `Pupils`  
  - `Teeth`  
  - `Mouth`  

(Use `L` to select each part, then `X → Dissolve Vertices`)

---

Then:

- **Add new geometry** (custom meshes) for:
  - Eyes  
  - Mouth (including teeth, etc.)

💾 Save as: `SF_Character_Final.blend`

---

### ✅ This is your final Unreal-ready mesh.

You can now export this character via FBX with:

- ✅ All morph targets included  
- ✅ Correct vertex count  
- ✅ Clean symmetry  
- ✅ Game-optimized eyes and mouth

---
