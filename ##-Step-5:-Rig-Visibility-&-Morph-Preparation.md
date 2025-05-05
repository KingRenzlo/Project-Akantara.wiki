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

To make custom morphs show up in the Diffeomorphic importer, you must **explicitly assign them to export**. Favoriting them is **not enough**.

### ✅ The Only Reliable Way:

1. In **Daz Studio**, go to:  
   `Edit → Figure → Morphs → Morph Transfer Settings`

2. In the popup window:
   - Click **“Add Morph”**
   - A list of **all morphs** will appear — check the boxes for any morphs you want to export
   - Click **Accept**

3. Now go to:  
   `File → Save As → Support Asset → Morph Asset(s)`

4. Fill in the dialog:
   - Choose a **vendor name** and **product name** (this creates the internal path)
   - Ensure your selected morphs are listed
   - Save

5. **Restart Daz Studio** to reload the morphs into the scene properly.

6. Now, when you export your character using the **Daz to Blender** script, these morphs will be recognized and show up under **Custom Morphs** in Diffeomorphic.

> ✔ This is the only consistent method for getting your gameplay or character-creation morphs from Daz into Blender via Diffeomorphic.

---

Once your selected morphs are imported, you're ready to begin **geograft merging** and **mesh preparation**.
