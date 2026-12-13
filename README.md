🇬🇧 English version (default)  
🇫🇷 [Lire la version française](README_FR.md)

# Orion4D MaskPro

### New in 1.2 — independent palettes and vector masks

The language menu in the top bar offers English (default), French, German, Spanish and Italian. The browser remembers the choice. Double-click a pixel or path layer name to edit up to 36 characters. Enter confirms and Esc cancels. Custom names remain unchanged when switching languages.

The editor has one protected **Background**, containing the ComfyUI input image, independent pixel masks, and editable Bézier Path layers. Existing 1.1 projects migrate automatically. The collapsible Layers palette sits beside the left toolbar; tool specifications sit beside Layers. Global Tools and AI occupy a separate right palette, toggled with the toolbar's top icon. Single-click selects a tool; double-click opens its specifications, and double-click again folds them without deselecting the tool. Undo/redo restores the whole document (50 steps).

The Pen draws editable Bézier curves in SVG. Closing a new path leaves its interior transparent and does not change the mask. Existing projects keep their vector fills. To remove them from a layer, select it and double-click the Pen to access its settings. Use **P** for Pen, **V** for path selection, **D** for direct selection and **F** for Shape Builder.

The Pen matches Generative Paint's temporary tools: Ctrl for Direct, Alt for Convert, and Ctrl+Alt for Segment. The active tool is highlighted in its palette. Guides keep a constant screen thickness and anchors a constant screen size at every zoom. Hover magnetism automatically switches between adding/removing anchors, closing, resuming and joining open paths. Convert/Alt-click toggles corner/smooth points; dragging creates smooth handles. **New path** belongs to the Layers palette. Path selection searches all visible Path layers and activates the picked layer without opening Pen settings. Drag in empty space for a multi-layer marquee; Shift-click toggles paths and Shift-marquee adds paths. Drag a selected path to move the group, drag a bounding-box corner to resize, or drag the top circular handle to rotate. Shift constrains movement, preserves scale proportions or snaps rotation to 15 degrees. Delete removes selected paths; Escape clears the path selection. Direct selection has no separate toolbar icon.

Each layer has **eye**, **M** (isolate, click again to restore other layers) and **P** (protect transparent areas) controls. P captures the current painted extent: grayscale edits and erasing remain possible inside it, while painting outside is blocked. Vector protection stays vector-based. Delete removes the active layer from the Layers palette; Background remains protected.

Brush and Eraser share one palette (**X** swaps them). Freehand (**L**) and polygonal lasso (**K**) use an animated black and white outline that stays one screen pixel wide. Zoom from 10% to 20,000% with the wheel, the progressive slider or by entering a percentage. Hand settings provide fit, 100% and recenter actions. Pixel tools and AI affect the active visible pixel layer. After three vertices, the polygonal lasso snaps to the first vertex within nine screen pixels. A small circle beside the pointer signals that a click will close the polygon. Right-click also closes it.

Double-click a selection tool to enable **Add** when **Autofill** is off. Freehand and polygonal lasso, rectangle and ellipse each have their own setting. Hold Shift to add or Ctrl+Shift to subtract. With Add off, click outside to deselect. **Ctrl+D** clears the selection in either mode. Linear and radial gradients respect the active selection and its feathered edges, including when you start the drag outside.

Press **R** on a visible, nonempty pixel layer to transform its whole mask. Drag inside the frame to move it, drag a corner to scale, or drag the round handle to rotate. Shift constrains the axis, preserves proportions or snaps to 15° increments. Escape cancels the current gesture. Each release commits one undoable step. Press Enter to confirm and return to the previous tool. Saved masks are clipped to image bounds.

The Layers panel shows thumbnails, an interactive navigator and display preferences. Click or drag in the navigator to pan. The pixel grid appears at 800% zoom. Mask preview color, opacity and the grid setting are stored locally in the browser and do not affect exported masks. The shortcut bar follows the current tool and selection.

Shape Builder uses Generative Paint’s Paper.js curve engine and topology helpers. Click or drag over regions in Shapes or Enclosed mode. Alt or Subtract removes regions from the temporary selection. Set the grayscale level and press Enter or click **Créer le masque** to create an independent pixel mask at the image resolution. The source paths remain editable.

**Save & Close** flattens all visible mask layers at the input resolution for ComfyUI, respects M isolation, and saves their editable state to `project.json` for reopening. Export writes the same mask as an opaque grayscale PNG. Pixel layers use lighten blending (maximum at full opacity); vector fills follow stack order, so black fills can cut into masks below them. Guides and the protected base layers are excluded from output.

The existing per-node cache is still cleared when ComfyUI starts. The node's Clear Mask also removes the editable project. Restart ComfyUI and reload its frontend after updating. Vector dependencies are bundled locally.
***Advanced mask editor for ComfyUI, non-destructive editing with professional selection tools, custom PNG brushes, embedded preview, and fullscreen editor.***

<img width="1541" height="903" alt="image" src="https://github.com/user-attachments/assets/620e654b-7823-4321-8df1-424bf40fbe24" />

---

## ✨ Overview

`Orion4D_maskpro` brings a comprehensive mask editor to ComfyUI with:

<img width="2546" height="1283" alt="image" src="https://github.com/user-attachments/assets/248722b5-03f6-4557-96a9-182a8fa10c0d" />
<img width="1824" height="1020" alt="image" src="https://github.com/user-attachments/assets/234794d6-5cc9-4cb6-ba28-285e267ab615" />

- **Professional tools**: brush, lasso, polygon, rectangle, ellipse, gradient, magic wand.
- **Brushes up to 2048 px**: transparent PNG support, rotation, and path smoothing.
- **Full history**: Unlimited Undo/Redo (**Ctrl+Z** / **Ctrl+Y**).
- **Smooth navigation**: cursor-centered zoom, hand tool (pan).
- **Global processing**: edge blur, dilation/erosion, thresholding, AI cutout.
- **Native integration**: real-time preview in the node (Image / Mask / RGBA modes) and dedicated editor.

---

## 🚀 Features

### Interactive Editing
- **New:** Dynamic preview in the node with aspect ratio support.
- On-the-fly mask inversion.
- Animated selections (marching ants).
- **Auto-run** option: automatically launches the workflow after "Save & Close".

### Advanced Selection Tools
- **Brush**: custom shapes, hardness, spacing, rotation, and **smoothing**.
- **Lasso**: freehand or polygonal.
- **Geometric shapes**: rectangle (with rounded corners), ellipse with constraints (**Ctrl** for perfect circle/square).
- **Gradients**: linear or radial with opacity control.
- **Magic wand**: tolerance, neighborhood average (Average), and edge smoothing.

### Smart Processing (AI)
- **BiRefNet Integration**: Built-in support for cutout via BiRefNet models.
- **AI Cutout**: Automatic subject detection. Option to merge the result with the existing mask.
- **Rembg Support**: Classic support via `rembg`.
- **Morphology**: dilation, erosion, global smoothing.

---

## 📦 Installation

```bash
cd ComfyUI/custom_nodes
git clone [https://github.com/orion4d/Orion4D_maskpro.git](https://github.com/orion4d/Orion4D_maskpro.git)
# Restart ComfyUI
```

**Dependencies:**
- For BiRefNet: Ensure you have the models in `models/BiRefNet`. (default folder, you can change the location in models)
- BiRefNet License: https://raw.githubusercontent.com/fal-ai/realtime-birefnet/refs/heads/main/LICENCE.txt
- Download (safetensors): https://huggingface.co/1038lab/BiRefNet/tree/main

---

## 🔌 Inputs / Outputs

### Inputs
- `image` — IMAGE (optional): reference image.
- `mask` — MASK (optional): initial mask to edit.
- `invert_mask` — BOOLEAN: output mask inversion.

### Outputs
- `mask` — MASK: (0..1, **white = kept area**).
- `image` — IMAGE: Passthrough of the original image.
- `image_rgba` — IMAGE: Image with the mask applied in the alpha channel.

---

## ⌨️ Keyboard Shortcuts

### Navigation & Selection
| Key | Action |
|--------|--------|
| **Mouse Wheel** | Zoom centered on cursor |
| **Z** | Zoom Tool (Alt = zoom out) |
| **H** | Switch to the Hand tool |
| **Space** (hold) | Pan temporarily, even between Pen anchors |
| **Ctrl+D** | Deselect |
| **R** | Transform the active pixel mask |
| **Q** (hold) | Move active selection to cursor |
| **Esc** | Clear selection / Cancel polygon |

### Tools
| Key | Action |
|--------|--------|
| **B** | Brush |
| **L** | Freehand Lasso |
| **K** | Polygonal Lasso |
| **W** | Magic Wand |
| **G** | Gradient |
| **X** | Toggle Erase mode |
| **A** | Fill selection |
| **I** | Invert mask |

---

## 🎨 Brush Library

The editor now includes a **Brush Grid**:
1. Click on **Open brush grid** in the brush settings.
2. View and select your PNG brushes instantly.
3. Add your own files in `web/brushes/`.

---

## 🔧 Technical Structure

The node uses a local cache system to ensure persistence:
- `ComfyUI/user/orion4d_cache/maskpro_<NODE_ID>/`
- `image.png`: Working reference.
- `mask.png`: High-precision mask (L 8-bit).

---

<div align="center">

### 🌟 **Support the project**
If you find this tool useful, feel free to leave a ⭐ on GitHub!

**Developed with ❤️ for the ComfyUI community by Orion4D**

<a href="https://ko-fi.com/orion4d">
<img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Buy Me A Coffee" height="41" width="174">
</a>

</div>
