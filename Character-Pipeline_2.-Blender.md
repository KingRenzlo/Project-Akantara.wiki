## Blender
<p align="center">
  <img src="https://i.imgur.com/yxZMPXz.png" width="800">
</p>
This section covers the Blender phase of the character pipeline, beginning with the import of your Daz character via Diffeomorphic, continuing through geometry cleanup, morph management, rigging, and preparing the model for UE5 export.

---

## !!Version Compatibility!!

To ensure morphs, geografts, and vertex counts behave consistently:

We are using:

- **Blender 2.93 LTS**  
- **Diffeomorphic v1.6.2**

Download here:

- [Blender 2.93 LTS](https://www.blender.org/download/lts/2-93/)
- [Diffeomorphic v1.6.2 Release Notes & Download](https://diffeomorphic.blogspot.com/2022/11/version-162-of-daz-importer-and-mhx.html)

This version pairing ensures:

- Genital geografts are **not auto-merged** unless explicitly set
- Vertex order remains **consistent** with exported OBJ morphs
- **Pipeline reproducibility** across systems

---

## Step 1: Export from Daz Studio using Diffeomorphic

You will need **Diffeomorphic v1.6.2** installed inside your Daz library.

1. Open your **Working** version of the character scene in **Daz Studio**.
2. In the **Content Library**, go to:
