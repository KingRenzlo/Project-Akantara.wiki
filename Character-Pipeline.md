# Character Creation Pipeline – Overview

## 🎯 Mission Statement

This pipeline exists to provide a fully working method for bringing **custom, high-fidelity Genesis 8.1 characters** from **Daz Studio** into **Unreal Engine 5**, with support for:
- Morph targets (shape keys)
- Genital geografts and body detail
- Clean topology
- UE5-ready skeleton rigging
- Motion matching compatibility
- Full material + texture integration

No third-party paid tools are strictly required, but for best results, some plugins may be used and recommended.

---

## 🧰 Required Tools

**Core Software:**
- [Daz Studio 4.22+](https://www.daz3d.com/get_studio)
- [Blender 4.2+](https://www.blender.org/)
- [Unreal Engine 5.3+](https://www.unrealengine.com/)

**Plugins & Add-ons:**
- [Diffeomorphic: Daz to Blender Bridge](https://diffeomorphic.blogspot.com/) (free)
- [Magic Bones UE5 Rig Creator (optional)](https://www.artstation.com/marketplace/p/Oy5m9/magic-bone-ue5-rig-creator) (paid but recommended)
- [Cascadeur (optional for animation)](https://cascadeur.com/) (free + pro tiers)

---

## 🔁 High-Level Pipeline Stages

1. **Daz Studio**
   - Shape your base character
   - Apply genitals (if needed)
   - Prepare and export using Diffeomorphic

2. **Blender**
   - Merge geografts and clean mesh
   - Subdivide and apply morphs
   - Create or transfer rig (Auto-Rig Pro, Magic Bones)
   - Generate shapekeys (morph targets)
   - Finalize and export FBX to Unreal

3. **Unreal Engine 5**
   - Import skeletal mesh + morphs
   - Set up material system
   - Apply motion matching rig (IK Retargeter)
   - Test animation compatibility
   - Optional: Groom hair, clothing, physics, etc.

---

> ✅ This documentation is designed for **precision, repeatability, and visual quality** — even if you don’t own Maya or other pro tools. We do everything with what’s accessible and open, with paid tools as optional enhancers.

