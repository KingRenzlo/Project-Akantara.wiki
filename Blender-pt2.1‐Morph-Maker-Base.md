# 🧬 PHASE I: Creating Our "Morph Maker" Base

## Step 1: Prepare Your Custom Morphs in Daz Studio (Before Opening Blender)

Before launching Blender, you’ll need to extract and organize your morph `.dsf` files manually from Daz Studio.

### ✅ How to Find and Export Specific Morph .dsf Files from Daz

#### 🔹 Step 1: Locate the Morph in Daz Studio
- Open the **Parameters** or **Shaping** tab.
- Find the **exact morph** you want to export.

#### 🔹 Step 2: Open Parameter Settings
- Click the **gear icon** next to the morph slider.
- Choose **“Parameter Settings…”** from the dropdown menu.

#### 🔹 Step 3: Find the Source `.dsf` File
- In the **Parameter Settings** window, scroll to the **bottom**.
- Look for the **“Asset”** section.
- Click the **`...`** button to open the morph’s folder location.

#### 🔹 Step 4: Copy the `.dsf` File
- Copy it to your working morph folder, such as:  
  `C:\MyProject\CustomMorphs\`

---

### 🗂️ Organize Your Morph Folder Structure

We recommend creating a dedicated morph directory like this:

```plaintext
📁 Morphs/
├── 📁 CharacterMorphs/       ← One morph = one full character
│   ├── StarfinderBase.dsf
│   ├── Barbarian001.dsf
│
├── 📁 ShapingMorphs/         ← Full or partial body part morphs
│   ├── BustNarrow.dsf
│   ├── HeroicShoulders.dsf
│
└── 📁 GeograftMorphs/        ← Only for anatomy geografts
    ├── GP_Length.dsf
    ├── GP_WidthAdjust.dsf
