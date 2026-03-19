# Topological Data Analysis using ParaView & TTK

> **Scientific visualization pipeline for analyzing scalar field topology using Reeb Graphs, Persistence Diagrams, and Morse-Smale Complexes.**

---

## Overview

This project demonstrates an end-to-end **Topological Data Analysis (TDA)** workflow built in [ParaView](https://www.paraview.org/) using the [Topology ToolKit (TTK)](https://topology-tool-kit.github.io/). It applies advanced computational topology methods to extract, quantify, and visualize the structural features of scalar field datasets — enabling rigorous analysis of critical points, topological feature significance, and hierarchical field decomposition.

The three core analyses implemented are:

| Analysis | Dataset | Key Output |
|---|---|---|
| Reeb Graph | `bake.e` | Structural skeleton of scalar field |
| Persistence Diagram | `bake.e` | Feature significance via birth-death pairs |
| Morse-Smale Complex | Wavelet (ParaView built-in) | Full topological decomposition |

This work showcases practical expertise in scientific visualization pipeline design, topological data analysis, and large-scale scalar field exploration — directly applicable to roles in simulation analysis, computational science, and data-driven engineering.

---

## Tools & Technologies

- **ParaView** — Scientific visualization and pipeline framework
- **TTK (Topology ToolKit)** — Topological analysis filters (Reeb Graph, Persistence Diagram, Morse-Smale Complex, Topological Simplification)
- **VTK (Visualization Toolkit)** — Underlying rendering and data processing engine
- **Filters Used:** `Elevation`, `Extract Surface`, `Threshold`, `Contour`, `Extract Subset`, `Extract Component`, `Tube`, `TTK Icospheres From Points`, `TTK Geometry Smoother`

---

## Project Structure

```
TDA-ParaView-TTK/
│
├── README.md                        # Project overview (this file)
├── report/
│   └── TDA_Report.pdf               # Full analysis report with visualizations
│
├── pipelines/
│   ├── reeb_graph_pipeline.md       # Step-by-step Reeb Graph pipeline
│   ├── persistence_diagram_pipeline.md  # Persistence Diagram pipeline
│   └── morse_smale_pipeline.md      # Morse-Smale Complex pipeline
│
├── results/
│   ├── reeb_graph/                  # Reeb graph visualizations
│   ├── persistence_diagram/         # Persistence diagram visualizations
│   └── morse_smale/                 # Morse-Smale complex visualizations
│
└── notes/
    └── key_concepts.md              # Reference notes on TDA concepts
```

---

## Part 1: Reeb Graph Analysis

### What is a Reeb Graph?
A Reeb graph encodes the topology of a scalar field by tracking connected components of level sets. It compresses a complex dataset into a graph where **nodes represent critical points** (minima, maxima, saddles) and **arcs represent the topological evolution** of the field between them.

### Pipeline
1. Load `bake.e` dataset into ParaView
2. Apply **Extract Surface** to isolate the geometric boundary
3. Apply **Elevation** filter to generate a smooth scalar field across the surface
4. Apply **TTK Reeb Graph** filter to compute the topological skeleton

### Key Results
- Critical points (minima, maxima, saddles) were identified and visualized as nodes in the graph
- Arcs between nodes captured the structural evolution of the scalar field
- The graph revealed the global topology of the dataset in a compact, interpretable form

> See [`pipelines/reeb_graph_pipeline.md`](pipelines/reeb_graph_pipeline.md) for the full step-by-step setup.

---

## Part 2: Persistence Diagram Analysis

### What is a Persistence Diagram?
A persistence diagram is a scatter plot of **(birth, death)** pairs for topological features (connected components, loops, voids). The **persistence** of a feature — the vertical distance from the diagonal — quantifies its significance. Features near the diagonal are noise; features far from it are structurally meaningful.

### Pipeline
1. Load `bake.e` dataset
2. Apply **TTK Persistence Diagram** to compute birth-death pairs from the scalar field
3. Apply **Threshold** filter to remove low-persistence noise features
4. Apply **TTK Icospheres From Points** to visually highlight significant critical points

### Key Results
- The diagram clearly separated noise (low-persistence, near-diagonal features) from meaningful topological structures (high-persistence features)
- Threshold-based filtering produced a cleaner, more interpretable diagram
- Multiple critical point types were color-coded by `CriticalType` for instant classification

> See [`pipelines/persistence_diagram_pipeline.md`](pipelines/persistence_diagram_pipeline.md) for the full step-by-step setup.

---

## Part 3: Morse-Smale Complex Analysis

### What is a Morse-Smale Complex?
The Morse-Smale complex is a topological structure that partitions a scalar field into regions of uniform gradient flow behavior. It consists of **critical points**, **separatrices** (1-dimensional flow lines connecting critical points), and **segmented manifolds** (ascending/descending regions). It is the most comprehensive topological descriptor implemented in this project.

### Pipeline
1. Load **Wavelet** dataset (ParaView built-in example)
2. Apply **Contour**, **Extract Subset**, and **Extract Component** to isolate the region of interest
3. Apply **TTK Persistence Diagram** to compute critical point persistence
4. Apply **TTK Topological Simplification** to remove noise while preserving significant features
5. Apply **TTK Morse-Smale Complex** with full output (critical points + separatrices + segmentation)
6. Apply **TTK Geometry Smoother** and **Tube** filter to refine and enhance separatrix visualization

### Key Results
- All classes of critical points (minima, maxima, saddles) were clearly identified and rendered
- Ascending and descending 1-separatrices visualized gradient flow pathways between critical points
- Segmented manifold regions revealed which areas of the volume are topologically dominated by specific critical points
- The full Morse-Smale decomposition provided a complete hierarchical understanding of the scalar field's structure

> See [`pipelines/morse_smale_pipeline.md`](pipelines/morse_smale_pipeline.md) for the full step-by-step setup.

---

## Key Takeaways

- **Reeb Graphs** are ideal for quickly understanding the global shape and branching structure of a scalar field
- **Persistence Diagrams** provide a quantitative, noise-robust ranking of topological features — essential for deciding which features are physically or scientifically significant
- **Morse-Smale Complexes** offer the most detailed decomposition, suitable for understanding flow, segmentation, and the full critical point landscape of volumetric data
- Combining all three analyses gives a multi-resolution view of a dataset's topology that no single method can provide alone

---

## How to Reproduce

### Prerequisites
- [ParaView](https://www.paraview.org/download/) (v5.11+ recommended)
- [TTK plugin](https://topology-tool-kit.github.io/installation.html) installed and enabled in ParaView

### Steps
1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/TDA-ParaView-TTK.git
   cd TDA-ParaView-TTK
   ```
2. Open ParaView and load the desired dataset
3. Follow the pipeline instructions in the [`pipelines/`](pipelines/) directory
4. Refer to [`report/TDA_Report.pdf`](report/TDA_Report.pdf) for expected outputs and observations

---

## Report

The full written report — including pipeline configuration details, visualization screenshots, and analytical observations — is available in [`report/TDA_Report.pdf`](report/TDA_Report.pdf).

---

## Author

**Sourabh More**  
Scientific Visualization | Topological Data Analysis | ParaView & TTK  

---

## References

- [TTK Documentation](https://topology-tool-kit.github.io/)
- [ParaView Documentation](https://docs.paraview.org/)
- Tierny, J. et al. *The Topology ToolKit*. IEEE Transactions on Visualization and Computer Graphics, 2018.
- Edelsbrunner, H., Letscher, D., Zomorodian, A. *Topological Persistence and Simplification*. Discrete & Computational Geometry, 2002.
