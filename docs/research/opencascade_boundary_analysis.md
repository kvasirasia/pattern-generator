# Research Findings: Open CASCADE Technology - GeomFill_ConstrainedFilling

**Source:** [Open CASCADE Technology: GeomFill_ConstrainedFilling Class Reference](https://dev.opencascade.org/doc/refman/html/class_geom_fill___constrained_filling.html)

## Overview

The `GeomFill_ConstrainedFilling` class in Open CASCADE Technology (a powerful open-source 3D modeling kernel) provides an algorithm for constructing a **BSpline surface** filled from a series of boundaries. These boundaries serve as **path constraints** and, optionally, as **tangency constraints**.

## Key Features and Relevance

*   **Boundary Constraints:** The algorithm accepts three or four curves as the boundaries of the target surface. This is directly relevant to the user's requirement for generating patterns within **predefined shapes** (boundary-constrained filling).
*   **Filling Style:** The only `FillingStyle` used is **Coons**. A Coons patch is a type of surface used in computer graphics to smoothly join other surfaces.
*   **Output:** The result is a `Geom_BSplineSurface`, which is a mathematical representation of a surface. This surface can then be used as the domain for generating the infill pattern.
*   **Warning:** The documentation notes that this algorithm is specifically designed for use with fillets, and satisfactory results cannot be guaranteed for other uses. However, the concept of using boundary curves to define a fillable surface is a core component of the required system architecture.

## Role in Development Roadmap

This technology is a strong candidate for the **Shape boundary detection and constraint handling** phase of the roadmap. The Open CASCADE library, being open-source and robust, can be used to:
1.  Read the user's predefined shape (e.g., a knife handle outline).
2.  Represent the shape's boundary as a series of curves.
3.  Use the `GeomFill_ConstrainedFilling` concept (or similar tools within the library) to define the interior surface that the decorative pattern will be projected onto or generated within.

The next step in the research is to find more direct examples of pattern generation and boundary filling, particularly for the decorative patterns requested (Arabic, Gaelic knots, etc.).
