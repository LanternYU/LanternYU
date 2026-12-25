# Zhenglong Yu · 于正龙

[Research portfolio](https://lanternyu.github.io/) · [CV (PDF)](https://lanternyu.github.io/Zhenglong-Yu-CV.pdf) · [lanternyua@gmail.com](mailto:lanternyua@gmail.com)

I'm a master's student in Intelligent Science and Technology at Beijing University of Civil Engineering and Architecture. I build 3D reconstructions of urban streets for driving simulation.

**How can we tell if a reconstructed road is accurate between LiDAR samples?** That's the question behind my work on 3D Gaussian Splatting and geometric evaluation.

## Open-source software

[**3dgs-geometry-eval**](https://github.com/LanternYU/3dgs-geometry-eval) · Python, NumPy, MIT

Compare rendered depth with LiDAR points or a dense reference. The CPU demo shows how two predictions can switch places when you score the pixels between scan lines.

## Selected research

### [Urban Scene Reconstruction with 3D Gaussian Splatting](https://lanternyu.github.io/urban.html)

I reimplemented three components of [WildCity](https://github.com/han-xiangyu/Wild-City) in PyTorch and gsplat — camera rig refinement, sky rendering and ground regularization. I then added LiDAR depth supervision and trained a single Gaussian field on six camera streams.

The project page lets you explore the scene and compare depth errors across **600 held-out views**. A blended local model still had lower road depth error than my single field. [Watch two more reconstructions from Grand Rapids and Arlington](https://lanternyu.github.io/urban.html#more-scenes).

### [What Happens Between LiDAR Samples?](https://lanternyu.github.io/depth.html)

I align camera rays and vary Gaussian opacity to study where predicted road depth changes. The aim is to find errors that a score computed only at measured points can miss.
