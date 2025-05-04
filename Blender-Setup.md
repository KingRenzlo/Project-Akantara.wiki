---

## Step 5: Export to Blender via Diffeomorphic

You will need **Diffeomorphic** Version 1.6.2, which is compatible with our pipeline, installed in your Daz library for this step.  
If you haven’t installed it yet, [follow this guide to install Diffeomorphic](https://diffeomorphic.blogspot.com/2022/11/version-162-of-daz-importer-and-mhx.html).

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
