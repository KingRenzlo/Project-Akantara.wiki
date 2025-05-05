---

## Step 5: Rig Visibility & Morph Preparation

### Optional Rig Cleanup

If you're **not planning on using the rig for the geografts** (e.g., genitals), you may go ahead and **delete the genital rig** now to simplify the scene.

> This helps avoid clutter when we convert to the UE5 skeleton with Magic Bones later.

Regardless of whether you delete them:

- **Hide all rigs** in the viewport for clarity.  
  You can do this by clicking the eye icon next to each rig in the **Outliner**.

---

## Step 6: Importing Morphs in Blender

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
