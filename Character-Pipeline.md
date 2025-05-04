# Character Base Creation Pipeline (Daz Studio to Unreal Engine)

## Step 1: Set Up File Structure

1. Open the Content Library in Daz Studio.
2. Right-click on **Daz Studio Formats** → *Add Base Directory*.
3. Create a base directory for your personal content (e.g., `MyProjects`).
4. Inside that base directory:
   - Create a subfolder called `Masters`.
   - Create another subfolder called `Working`.

5. **Make the `Masters` folder read-only:**
   - Right-click `Masters` in the file browser → *Browse to Folder Location*.
   - Go up one directory, right-click `Masters` → *Properties* → check **Read Only**.

## Step 2: Shape Your Base Character

- Load **Genesis 8.1 Female** (or your chosen base).
- Apply any shaping morphs as desired.
- [Tips on creating a good character base](#) *(insert real link later)*

## Step 3: Finalize and Save the Master Scene

1. Delete the **eyelashes** and **tear line** from the scene.
2. If using **genitals**, load and fit them now.
3. Select the base figure → `Edit → Figure → Rigging → Adjust Rigging to Shape`.
4. Apply any **materials** or **textures** to your figure.
   - Keep in mind: **only the diffuse and normal textures** carry into Unreal — not the material setup.

5. Save this finalized base figure to the `Masters` folder:
   - In the Content Library, select `Masters`.
   - Click the **+ icon** at the bottom → *Scene*.
   - Name your scene appropriately and save.

## Step 4: Save Working Version

- Save a copy of your current scene in the `Working` folder.
- You’ll use this one for Diffeomorphic export and modifications.
