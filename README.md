# Mesh generation

Building triangular meshes that are as regular as possible on (almost) any 2D domain, the kind of mesh used by finite element methods.

- The domain is given by a level-set function f (inside when f < 0)
- Point cloud in the bounding box, then **Delaunay triangulation**
- Edges of the mesh, **Newton projection** of points back onto the boundary
- Moving the points (spring-like relaxation) to make the triangles more regular

Everything is in [`mesh_generation.ipynb`](mesh_generation.ipynb) (written in French).

## Run
```bash
pip install numpy scipy matplotlib jupyter
jupyter notebook mesh_generation.ipynb
```
