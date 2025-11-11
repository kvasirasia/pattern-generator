# Research Findings: ASLI (A Simple Lattice Infiller)

**Source:** [A flexible and easy-to-use open-source tool for designing functionally graded 3D porous structures](https://www.tandfonline.com/doi/full/10.1080/17452759.2022.2048956)

## Overview

ASLI (A Simple Lattice Infiller) is a cross-platform, open-source tool written in C++ for generating cellular solid structures. It allows users to create implicitly defined lattice infills within 3D objects by specifying local unit cell type, size, and features. While primarily developed for skeletal tissue engineering, ASLI's capabilities are applicable to any application requiring lattice infills, including decorative patterns for CNC/laser applications.

## Key Technologies and Algorithms

*   **Implicit Domain Discretization:** ASLI relies on the open-source libraries **Mmg** and **CGAL** to handle the implicit domain discretization. This allows for the conversion of the object with its infill into a surface triangulation or volume mesh.
*   **Level-Set Equations:** The lattice infill is described using level-set equations. This method involves solving implicit surface equations for various unit cells, such as:
    *   Skeletal-gyroid
    *   Sheet-gyroid
    *   Skeletal-diamond
    *   Sheet-diamond
    *   Skeletal-primitive
    *   Sheet-primitive
*   **Functionally Graded Scaffolds:** ASLI can generate functionally graded scaffold designs, allowing for local variation of unit cell type, size, and feature parameters throughout the volume. This is achieved through the use of linear Radial Basis Function (RBF) interpolation models.

## Applicability to Decorative Infill Patterns

The use of level-set equations and the ability to create functionally graded structures make ASLI a promising tool for generating decorative infill patterns. The flexibility of the system allows for the creation of complex, smooth, and highly customizable lattice structures that can be adapted for aesthetic purposes. The generated patterns can be exported as STL or MESH files, which are compatible with CNC and laser cutting software.

## Open Source

The code for ASLI is published under an open-source license and is available for download at [github.com/tpms-lattice/ASLI](https://github.com/tpms-lattice/ASLI).
