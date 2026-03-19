# Pipeline: Persistence Diagram Analysis

**Dataset:** `bake.e`  
**Tool:** ParaView + TTK Persistence Diagram Filter  
**Goal:** Quantify the significance of topological features in a scalar field using persistence-based birth-death pair analysis.

---

## Background

A **Persistence Diagram** represents topological features as points in a 2D plane where:
- The **x-axis** encodes the *birth* scalar value of a feature
- The **y-axis** encodes the *death* scalar value of a feature
- The **vertical distance from the diagonal** = persistence = feature significance

Features near the diagonal (low persistence) are typically noise. Features far from the diagonal (high persistence) represent genuine structural characteristics of the data.

---

## Step-by-Step Pipeline

### Step 1 — Load the Dataset
1. Open **ParaView**
2. Go to `File > Open` and load the `bake.e` dataset
3. Click **Apply**

### Step 2 — Compute the Persistence Diagram
1. With the dataset selected, go to:
   `Filters > TTK > Persistence Diagram`
2. In the Properties panel:
   - Set **Scalar Field** to the desired scalar array (e.g., `Elevation` or the dataset's primary field)
   - Enable **Compute Saddle Connectors** if needed for richer analysis
3. Click **Apply**

> **Note:** If the dataset does not have a usable scalar field, first apply the `Elevation` filter (as in the Reeb Graph pipeline) to generate one.

### Step 3 — Visualize the Raw Diagram
1. In the Pipeline Browser, select the Persistence Diagram output
2. Set the **representation** to `Surface` or `Wireframe`
3. Color by `CriticalType` to visually distinguish feature types:
   - Min-saddle pairs (0-1 persistence pairs)
   - Saddle-max pairs (1-2 persistence pairs)
4. The diagram will appear as vertical bars or line segments in 2D space (birth on x-axis, death on y-axis)

### Step 4 — Apply Threshold to Filter Noise
1. With the Persistence Diagram selected, go to:
   `Filters > Alphabetical > Threshold`
2. Set the **Scalar** to `Persistence`
3. Set a minimum threshold value to exclude low-persistence (noisy) features
   - Start with ~5–10% of the data's scalar range and adjust iteratively
4. Click **Apply**
5. The filtered diagram will retain only topologically significant features

### Step 5 — Highlight Significant Points with TTK Icospheres
1. With the filtered output selected, go to:
   `Filters > TTK > Icospheres From Points`
2. Configure the **Radius** to a visually appropriate size
3. Click **Apply**
4. Color the spheres by `CriticalType` for clear visual classification of critical points

### Step 6 — Final Layout
- Render the persistence diagram in its own **2D view** (split the viewport)
- Display the original 3D dataset in a parallel viewport colored by scalar value for cross-reference
- This dual-view setup allows correlation between topological features in the diagram and their spatial location in the dataset

---

## Tips & Notes

- **Choosing a threshold:** Use the persistence diagram itself as a guide — a visible "elbow" or cluster near the diagonal indicates noise. Set your threshold just above this cluster.
- **Color maps:** Use a diverging color map on `CriticalType` to make minima, saddles, and maxima immediately distinguishable
- **Multiple runs:** Try varying the threshold to understand how the dataset's topology changes at different simplification levels

---

## Expected Output

- A 2D scatter/bar diagram showing birth-death pairs for all topological features
- After thresholding: a cleaner diagram retaining only features with meaningful persistence
- Significant features stand out as tall vertical bars far from the diagonal
- The diagram provides a compact "fingerprint" of the dataset's topological complexity
