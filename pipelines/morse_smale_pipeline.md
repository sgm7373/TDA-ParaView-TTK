# Pipeline: Morse-Smale Complex Analysis

**Dataset:** Wavelet (ParaView built-in example)  
**Tool:** ParaView + TTK Morse-Smale Complex Filter  
**Goal:** Compute a full topological decomposition of a volumetric scalar field, including critical points, gradient flow separatrices, and segmented manifold regions.

---

## Background

The **Morse-Smale Complex** is the most comprehensive topological descriptor for scalar fields. It partitions the field into regions of uniform gradient flow behavior:

- **Critical Points:** Minima, maxima, and saddles — where the gradient is zero
- **Separatrices:** 1D integral lines connecting critical points along gradient flow paths
- **Segmentation:** Partition of the domain into ascending and descending manifolds, each associated with a specific critical point pair

This structure captures both the local and global topology of the dataset simultaneously.

---

## Step-by-Step Pipeline

### Step 1 — Load the Wavelet Dataset
1. Open **ParaView**
2. Go to `Sources > Wavelet` to load the built-in example volumetric dataset
3. Click **Apply**
4. This generates a 3D structured grid with a smooth scalar field (`RTData`) suitable for topological analysis

### Step 2 — Prepare the Data (Optional Subsetting)
1. Apply **Extract Subset** (`Filters > Alphabetical > Extract Subset`) to focus on a subregion if needed
   - Reducing the domain size speeds up computation and makes results easier to visualize
2. Apply **Contour** or **Extract Component** if you need to isolate a particular component of the field

### Step 3 — Compute the Persistence Diagram
1. With the Wavelet dataset (or subset) selected, go to:
   `Filters > TTK > Persistence Diagram`
2. Set **Scalar Field** to `RTData`
3. Click **Apply**
4. Examine the diagram to understand the range of persistence values in the dataset

### Step 4 — Apply Topological Simplification
1. With the Wavelet dataset selected (not the persistence diagram), go to:
   `Filters > TTK > Topological Simplification`
2. In the Properties panel:
   - Set **Scalar Field** to `RTData`
   - Connect the **Persistence Diagram output** as the constraint input (select the persistence diagram in the pipeline browser as the second input)
   - Set a **Persistence Threshold** based on the diagram analysis from Step 3
3. Click **Apply**
4. This produces a simplified scalar field with noise removed while preserving significant topological features

### Step 5 — Compute the Morse-Smale Complex
1. With the **Topological Simplification** output selected, go to:
   `Filters > TTK > Morse-Smale Complex`
2. In the Properties panel, enable all output options:
   - ✅ **Critical Points**
   - ✅ **1-Separatrices** (ascending and descending)
   - ✅ **Segmentation** (ascending and descending manifolds)
3. Set **Scalar Field** to the simplified `RTData`
4. Click **Apply**

> This step may take a moment depending on dataset size. ParaView will produce multiple output blocks.

### Step 6 — Visualize Critical Points
1. Select the **Critical Points** output block in the Pipeline Browser
2. Apply `Filters > TTK > Icospheres From Points` or use **Point Glyphs**
3. Color by `CriticalType`:
   - 0 = Minimum (blue)
   - 1 = 1-Saddle
   - 2 = 2-Saddle
   - 3 = Maximum (red)
4. Adjust sphere radius for clear visibility

### Step 7 — Visualize Separatrices
1. Select the **1-Separatrices** output block
2. Apply `Filters > Alphabetical > Tube` to give the lines volumetric thickness
3. Color by `SeparatrixType` or `CellDimension`
4. Apply `Filters > TTK > Geometry Smoother` before the Tube filter for cleaner curves:
   - Set smoothing iterations to 10–20
5. Click **Apply**

### Step 8 — Visualize Segmentation
1. Select the **Segmentation** output block
2. Set representation to `Surface`
3. Color by `AscendingManifold` or `DescendingManifold`
4. Reduce **Opacity** to ~0.5 to see the separatrices and critical points through the volume
5. Apply a categorical color map to distinguish different manifold regions

### Step 9 — Composite View
1. Combine all three elements (critical points, separatrices, segmentation) in the same 3D viewport
2. Use the **Eye icon** in the Pipeline Browser to toggle visibility for exploration
3. Rotate and zoom to examine specific topological features of interest

---

## Tips & Notes

- **Simplification level:** Higher persistence thresholds → fewer critical points → simpler Morse-Smale complex. Start with a moderate threshold and refine.
- **Performance:** For large volumetric datasets, consider using **Extract Subset** to work on a representative subregion first
- **Geometry Smoother:** Always apply this before `Tube` for separatrices — it dramatically improves the visual quality of the output
- **Dual viewport:** Display the original scalar field colored by `RTData` alongside the Morse-Smale decomposition for spatial reference

---

## Expected Output

- **Critical points:** Colored spheres at topologically significant locations throughout the volume
- **Separatrices:** Smooth tubes tracing gradient flow paths connecting minima → saddles → maxima
- **Segmented manifolds:** Color-coded volumetric regions, each associated with a specific ascending or descending manifold
- Together, these three outputs form a complete topological "map" of the scalar field
