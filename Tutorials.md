The section gives brief description of tutorials from the `tutorials` directory. Tutorials are sorted into sub-directories according to solvers.

**Warning:** the tutorials are not updated regularly and therefore it may happen that some setup will be out-of date. Next, the repository uses several branches, so the case can be relevant to different branch.

# Tutorials for `myLusgsFoam`

## `transonicChannel`
This tutorial shows the setup for 2D inviscid transonic flows through a channel with a circular arc bump at the lower wall.

### Geometry & mesh
The length of the channel is _L_ = 3m and the height is _H_ = 1m. There is a 1m long circular arc bump at the lower wall located 1m from the channel inlet. The height of the bump is _h_ = 0.1m.

![image](https://user-images.githubusercontent.com/2664966/222908506-45c28045-cd4c-438c-a361-7d0c263d5a7e.png)

The case uses structured mesh with 150x50 quadrilateral cells created with `blockMesh` (see `system/blockMeshDict`).
## `lowMachChannel`
This tutorial shows the setup for 2D inviscid low Mach number flows through a channel with a circular arc bump at the lower wall. The case uses the same geometry, mesh, and boundary condition setup as the `transonicChannel` case. The differences are in the value of outlet pressure and in the numerical flux.

## 2D inviscid hypersonic flow through over a cylinder - `hypersinocCylinder`
...

## 2D flow through ERCOFTAC pump, MRF approach - `ercoftacCentrifugalPump_MRF`
...

## 2D flow through ERCOFTAC pump, dynamic mesh approach - `ercoftacCentrifugalPump_DyM`
...
