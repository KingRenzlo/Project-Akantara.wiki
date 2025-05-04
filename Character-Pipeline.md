# Character Creation Pipeline – Overview

## 🎯 Mission Statement

This pipeline exists to provide a fully working method for bringing **custom, high-fidelity Genesis 8.1 characters** from **Daz Studio** into **Unreal Engine 5**, with support for:
- Morph targets (shape keys)
- Genital geografts and body detail
- Clean topology
- UE5-ready skeleton rigging
- Motion matching compatibility
- Full material + texture integration

This lesson uses some paid tools to ensure best results and quality.

---

## 🧰 Required Tools

**Core Software:**
- [Daz Studio 4.22+](https://www.daz3d.com/get_studio)
- [Blender 4.2+](https://www.blender.org/)
- [Unreal Engine 5.3+](https://www.unrealengine.com/)

**Plugins & Add-ons Used in This Lesson:**
- ✅ [Diffeomorphic: Daz to Blender Bridge](https://diffeomorphic.blogspot.com/) *(free)*
- ✅ [Magic Bones UE5 Rig Creator](https://www.artstation.com/marketplace/p/Oy5m9/magic-bone-ue5-rig-creator) *(paid – rigging for UE5)*
- ✅ [Hair Tool for Blender](https://bartoszstyperek.gumroad.com/l/hairtool) *(paid – for hair creation and conversion)*
- ✅ [Cascadeur (optional for animation)](https://cascadeur.com/) *(free + pro tiers)*

---

## 🔁 High-Level Pipeline Stages

1. **Daz Studio**
   - Shape your base character
   - Apply genitals (if needed)
   - Prepare and export using Diffeomorphic

2. **Blender**
   - Merge geografts and clean mesh
   - Subdivide and apply morphs
   - Create or transfer rig (Magic Bones used here)
   - Generate shapekeys (morph targets)
   - Create or convert hair with Hair Tool
   - Finalize and export FBX to Unreal

3. **Unreal Engine 5**
   - Import skeletal mesh + morphs
   - Set up material system
   - Apply motion matching rig (IK Retargeter)
   - Test animation compatibility
   - Optional: Groom hair, clothing, physics, etc.

---

> ✅ This documentation is designed for **precision, repeatability, and visual quality** — using a Blender-focused workflow. You do not need Maya or ZBrush to follow this course.

