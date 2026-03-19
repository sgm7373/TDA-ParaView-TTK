# Pipeline: Reeb Graph Analysis

**Dataset:** `bake.e`  
**Tool:** ParaView + TTK Reeb Graph Filter  
**Goal:** Compute and visualize the topological skeleton of a scalar field to identify and map critical points and their structural relationships.

---

## Step-by-Step Pipeline

### Step 1 — Load the Dataset
1. Open **ParaView**
2. Go to `File > Open` and load the `bake.e` dataset
3. Click **Apply** in the Properties panel to render the data

### Step 2 — Extract Surface
1. With the dataset selected in the Pipeline Browser, go to:
   `Filters > Alphabetical > Extract Surface`
2. Click **Apply**
3. This simplifies the volumetric dataset into a 2D/3D geometric surface structure — necessary for computing the Reeb graph over a manifold

### Step 3 — Apply Elevation Filter
1. With **Extract Surface** selected, go to:
   `Filters > Alphabetical > Elevation`
2. In the Properties panel, configure the **Low Point** and **High Point** to match the dataset's bounding box extents (use the data bounds as reference)
3. Click **Apply**
4. This generates a scalar field (Elevation values) over every point in the geometry, which serves as the input function for the Reeb graph computation

### Step 4 — Compute the Reeb Graph
1. With the **Elevation** filter selected, go to:
   `Filters > TTK > Reeb Graph`
   *(TTK plugin must be loaded — go to `Tools > Manage Plugins` and enable TTK if not already active)*
2. In the Properties panel:
   - Set the **Scalar Field** to `Elevation`
   - Keep other settings at their defaults for an initial run
3. Click **Apply**

### Step 5 — Visualization Setup
1. In the Pipeline Browser, select the Reeb Graph output
2. Set **Coloring** to `CriticalType` to distinguish between minima, maxima, and saddle nodes
3. Add a **second output block** for the arcs (edges) of the graph if using multi-block output — select the arc block and color by `ArcId` or `Elevation`
4. Adjust **Point Size** and **Line Width** in the Display properties for clarity
5. Use **Edit Color Map** to assign distinct colors to different critical point types

### Step 6 — Interpreting the Output
- **Nodes (spheres):** Represent critical points of the scalar field
  - Type 0 → Minimum
  - Type 1 → 1-Saddle
  - Type 2 → 2-Saddle
  - Type 3 → Maximum
- **Arcs (tubes/lines):** Represent monotone regions of the scalar field connecting pairs of critical points

---

## Tips & Notes

- If the Reeb graph appears cluttered, try **TTK Topological Simplification** before the Reeb Graph step to remove low-persistence features
- The `Elevation` filter direction significantly affects the resulting graph — experiment with different axis orientations
- Render the original mesh semi-transparently alongside the Reeb graph for spatial context

---

## Expected Output

A graph overlaid on (or alongside) the dataset geometry where:
- Critical points are rendered as colored spheres
- Arcs connecting them represent the topological evolution of the scalar field
- The overall shape of the graph reflects the number of significant topological features in the data
