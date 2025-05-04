# Daz Studio
<p align="center">
  <img src="https://i.imgur.com/PzsK2jn.png" width="800">
</p>
## Overview
This section covers the setup and export process for creating a base character mesh using Daz Studio, to prepare it for morphs, Blender processing, and eventual Unreal Engine integration.

---

## Step 1: Set Up File Structure

1. Open the **Content Library** in Daz Studio.
2. Right-click on **Daz Studio Formats** → *Add Base Directory*.
3. Create a base directory for your personal content (e.g., `MyProjects`).
4. Inside that base directory:
   - Create a subfolder called `Masters`.
   - Create another subfolder called `Working`.

5. **Make the `Masters` folder read-only:**
   - Right-click `Masters` in the Content Library → *Browse to Folder Location*.
   - In the file browser, go up one directory.
   - Right-click the `Masters` folder → *Properties* → enable **Read Only**.

---

## Step 2: Shape Your Base Character

- Load **Genesis 8.1 Female** (or your preferred Genesis base).
- Apply any shaping morphs as desired to create your character’s body and face.
- **Note:** Avoid extreme stylization, as it may break morph compatibility later.
- 👉 [Tips on creating a good character base](https://github.com/KingRenzlo/Project-Akantara/wiki/Tips-on-creating-a-good-character-base)


---

## Step 3: Finalize and Save the Master Scene

1. **Delete** the **eyelashes** and **tear line** from the scene.
2. If needed, **add and fit genitals**.
3. With the figure selected:  
   → Go to `Edit → Figure → Rigging → Adjust Rigging to Shape`.
4. Apply any desired **materials or textures**.
   - Only the **diffuse** and **normal maps** will carry over to Unreal — not full material setups.

5. **Save the finalized base**:
   - In the Content Library, select `Masters`.
   - Click the **+ icon** at the bottom → *Scene*.
   - Name and save your scene appropriately.

---

## Step 4: Save a Working Copy

- Save a duplicate of your current scene in the `Working` folder.
- This version will be used for export and modification via **Diffeomorphic**.

---

## Step 5: Export to Blender via Diffeomorphic

You will need **Diffeomorphic** installed in your Daz library for this step.  
If you haven’t installed it yet, [follow this guide to install Diffeomorphic](https://diffeomorphic.blogspot.com/p/download.html).

Once installed:

1. Open your **Working** version of the character scene.
2. In the **Content Library**, navigate to:
   ```
   Scripts > Diffeomorphic > Daz to Blender
   ```
3. In the **Scene** tab:
   - Ensure your **character mesh is selected**.
   - Expand the character tree to ensure you are targeting the **Genesis 8.1** base figure.
   - Ensure **Hip**, any **geografts** (e.g., *Golden Palace v2*), and **shells** are **not selected**.
     > ⚠️ This ensures only the base character mesh is exported for now.
   
4. Run the **Daz to Blender** script by double-clicking it.

5. In the export dialog that appears:
   - Choose your export folder.
   - Enable or disable the following as needed:
     - ✅ *Merge Rigs*: **ON**
     - ✅ *Merge Geografts*: **ON** (we’re combining genitals with the body)
     - ❌ *Merge Clothing*: **OFF**
     - ❌ *Export Morphs*: **OFF** (we will do this later)
     - ✅ *Use Smoothing Modifiers*: **ON**
     - ✅ *Use Subdivision*: **ON** (optional — we’ll apply manually later if needed)
     - ✅ *Use Legacy Material Names*: **ON** if you’ve used this successfully in the past

6. Click **Accept** to begin the export.

Your character will now be exported and ready for import into Blender for processing.

➡️ [Continue to Blender Setup →](#blender)
