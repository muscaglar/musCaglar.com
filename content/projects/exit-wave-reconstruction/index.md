---
title: "Exit wave reconstruction of TEM images"
date: 2019-05-01
summary: "Removing lens aberrations from transmission electron microscope images by reconstructing the exit wave from a focal series."
kind: research
tags: [Python, Image processing, Microscopy]
figure: figure.svg
figure_caption: "A focal series of images, taken above, in and below focus, is combined through the inverse of the contrast transfer function. The result is one image in which the atoms are resolved."
cover: focal-series.png
links:
  - name: Code on GitHub
    url: https://github.com/muscaglar/HRTEM_Recon
  - name: Paper (Nano Letters)
    url: https://doi.org/10.1021/acs.nanolett.9b03026
aliases:
  - /posts_tem_recon
  - /posts_tem_recon.html
---

Most of my research was on 2D materials, so I needed to study their surface morphology and defects. Raman spectroscopy let me infer some of their properties, such as the number of layers or how many holes or defects there are, but imaging the surface and the defects can be far more useful and convincing.

The highest resolution of an optical microscope is about 200 nm. Using electrons instead of photons can improve on that greatly: the scanning electron microscopes (SEM) we had in Cambridge brought it closer to 20 nm. An SEM detects mostly surface-scattered electrons; transmission electron microscopy (TEM) uses electrons that pass through the sample instead, and gets close to 0.5 nm. That resolution is held back mainly by aberrations in the lenses. With those corrected for, the theoretical information limit of TEM approaches 42 pm (0.04 nm).

The contrast transfer function (CTF) describes what degrades the final image. It can be found from the microscope's imaging conditions and the aberration factors. Applying its inverse to the image gets back the 'true', aberration-corrected image, so the more accurate the CTF, the better the resolution of the reconstruction. The CTF is found iteratively and needs a focal series of images, since the function is sensitive to phase.

![A stack of TEM images taken above, in and below focus is combined through the inverse contrast transfer function into a single reconstructed image.](focal-series.png "A focal series — images taken above, in and below focus — is combined through the inverse CTF.")

![Reconstructed TEM images of an atomic lattice with holes outlined in red; the two outlined holes measure about 9 and 8 square nanometres.](reconstructed.png "Exit wave reconstructed images.")

## Reference

Caglar, M., Pandya, R., Xiao, J., Foster, S., Divitini, G., Chen, R., Greenham, N., Franze, K., Rao, A. and Keyser, U. All-Optical Detection of Neuronal Membrane Depolarization in Live Cells Using Colloidal Quantum Dots. *Nano Letters*. [doi:10.1021/acs.nanolett.9b03026](https://doi.org/10.1021/acs.nanolett.9b03026)
