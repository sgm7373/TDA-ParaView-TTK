# Key Concepts in Topological Data Analysis

A reference guide for the core TDA concepts applied in this project.

---

## Scalar Fields

A **scalar field** is a function that assigns a single real value to every point in a domain (e.g., temperature, pressure, elevation, density). In ParaView, scalar fields are represented as point or cell data arrays on a mesh or grid.

TDA analyzes the *topology* of these fields — how their level sets (iso-contours) connect and evolve as the scalar value changes.

---

## Critical Points

**Critical points** are locations where the gradient of the scalar field is zero. They define the topological structure of the field:

| Type | Description | Behavior |
|---|---|---|
| **Minimum** | Local lowest value | All gradient flow paths move away |
| **1-Saddle** | Connects minima | Gradient flow splits or merges (for 3D fields) |
| **2-Saddle** | Connects maxima | Gradient flow splits or merges (for 3D fields) |
| **Maximum** | Local highest value | All gradient flow paths converge |

In **2D fields**, there is only one type of saddle point. In **3D fields**, saddles are split into 1-saddles and 2-saddles.

---

## Reeb Graph

The **Reeb graph** of a scalar field `f` is constructed by continuously contracting each connected component of a level set `f⁻¹(c)` to a point, for all values `c`. The result is a 1-dimensional graph that captures the topology of the scalar field:

- **Nodes** = critical points (where the topology of a level set changes)
- **Edges** = arcs representing monotone regions between critical points

The Reeb graph is a compact representation of the "shape" of a scalar field, ideal for understanding branching structure and connectivity.

---

## Persistence and Persistence Diagram

**Persistence** measures the "lifetime" of a topological feature:
- A feature is **born** at scalar value `b` (when it first appears as the field is swept)
- A feature **dies** at scalar value `d` (when it merges with an older feature)
- **Persistence = |d - b|**

High-persistence features are robust and likely meaningful. Low-persistence features are noise.

The **Persistence Diagram** plots all features as points `(b, d)` in 2D space. The diagonal (`b = d`) represents zero-persistence features (noise). The farther a point is from the diagonal, the more significant the feature.

**Key use:** Choosing a persistence threshold for topological simplification.

---

## Topological Simplification

Topological simplification removes low-persistence critical point pairs from a scalar field while preserving high-persistence features. It produces a simpler scalar field that:
- Retains all meaningful topological features above a chosen persistence threshold
- Eliminates noise-induced critical points that complicate analysis
- Is required as preprocessing before computing the Morse-Smale complex for noisy data

In TTK, this is done with the **TTK Topological Simplification** filter, which uses the persistence diagram as a constraint to determine which pairs to cancel.

---

## Morse-Smale Complex

The **Morse-Smale complex** is a topological decomposition of a scalar field into regions of uniform gradient flow behavior. It has three components:

### 1. Critical Points
Minima, maxima, and saddles of the scalar field (see above).

### 2. Separatrices
Integral curves (gradient flow lines) that connect critical points. In 3D:
- **Ascending separatrices:** Flow paths from minima upward to saddles
- **Descending separatrices:** Flow paths from maxima downward to saddles

These separatrices form the "skeleton" of the complex.

### 3. Segmentation (Manifolds)
The domain is partitioned into **ascending manifolds** (regions flowing toward a maximum) and **descending manifolds** (regions flowing away from a minimum). Each region is associated with a specific critical point pair.

The Morse-Smale complex provides a complete hierarchical decomposition of a scalar field's topology.

---

## Comparison of Methods

| Method | Representation | Best For |
|---|---|---|
| **Reeb Graph** | 1D graph | Global shape, branching structure |
| **Persistence Diagram** | 2D scatter plot | Feature ranking, noise filtering |
| **Morse-Smale Complex** | Graph + segmentation | Complete topological decomposition |

Used together, these three methods provide a multi-resolution, quantitative understanding of any scalar field dataset.

---

## References

- Edelsbrunner, H., & Harer, J. (2010). *Computational Topology: An Introduction*. American Mathematical Society.
- Tierny, J. et al. (2018). *The Topology ToolKit*. IEEE TVCG.
- Forman, R. (1998). *Morse Theory for Cell Complexes*. Advances in Mathematics.
- ParaView Documentation: https://docs.paraview.org/
- TTK Documentation: https://topology-tool-kit.github.io/
