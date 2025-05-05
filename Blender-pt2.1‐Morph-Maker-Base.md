
# 🧬 PHASE I: Creating Our "Morph Maker" Base

## Step 1: Begin in Blender

1. Open a **new blank project** in **Blender 2.93 LTS**.
2. In the default scene, **delete the default cube** (select it and press `X`, then confirm).

3. On the **right side of the 3D viewport**, open the sidebar (`N` key if it's hidden).

4. Look for the tab labeled **"Daz Importer"** – this appears only if **Diffeomorphic is installed correctly**.

5. Click on the **Daz Importer** tab to open its tools panel.

6. At the top of this panel, click **"Import Daz"** to bring up the file browser.

> This will allow you to select and import your `.duf` file previously exported from Daz Studio.

---

## Step 2: Locate and Import Your `.duf` File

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

## Step 3: Rig Visibility & Morph Preparation

### Optional Rig Cleanup

If you're **not planning on using the rig for the geografts** (e.g., genitals), you may go ahead and **delete the genital rig** now to simplify the scene.

> This helps avoid clutter when we convert to the UE5 skeleton with Magic Bones later.

Regardless of whether you delete them:

- **Hide all rigs** in the viewport for clarity.  
  You can do this by clicking the eye icon next to each rig in the **Outliner**.

---

## Step 4: Importing Morphs in Blender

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

---

## 🔧 Importing Custom Morphs for Geografts

Before we merge the geografts, we need to make sure we have the correct custom morphs **applied to the geograft mesh**.

### Step 1: Select the Geograft Mesh

1. In the **Outliner**, locate and **click the geograft mesh** (e.g., genitals).
   - You may need to **expand the rig hierarchy** to see it clearly.
   
2. Ensure that the **geograft mesh is selected** in the viewport.

---

### Step 2: Import Custom Morphs

1. Go to the **Daz Importer** tab in the sidebar.
2. Scroll to the **Morphs** section.
3. Click **Import Custom Morphs**.

---

### Step 3: Locate and Import Your Custom Morph Folder

1. A file dialog will open. **Navigate to the folder** where you stored your custom morphs for the geograft.
2. **Select the folder**, and then hit **OK**.

> This ensures that only the **custom morphs** for the specific geograft are applied.

---

### Step 4: Confirm Morphs Are Working

- With your custom morphs imported, you can now test them in the **Shape Keys** section of the **Object Data Properties** tab.
- Ensure that the **morphs work correctly** and are applied to the geograft mesh.

---

> You’re now ready to merge the geograft, and the custom morphs will remain intact for later use.
