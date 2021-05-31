# Overview

TubeTK is being developed to host algorithms for applications involving images of tubes (blood vessel in medical images, roads in satellite images, etc.). It also offers methods for handling other geometries (points, surfaces, and densities) in images.

By focusing on local geometric structure, the algorithms are able to accomplish segmentations, registrations, and other analyses that consider the physicial properties of objects and their variations, while not requiring limiting assumptions on the specific arrangement or general shape of the objects in the images. We are applying these techniques to push image understanding in new directions such as:

1. registration of abdominal images even when organs slides against one another
2. forming statistical atlases of intra-canrial vessel network topology even when that topology changes between subjects
3. segmentation of arbitrary objects in images even when intensity statistics of those objects, and the objects around them, vary from image to image.

## Features

* Centerline vascular segmentation
* Vascular atlas formation
* Vascular network to image registration
* Organ segmentation
* Vascular-ness measures
* Multi-modality support

## Driving Applications

* [ NeuralNav: Brain tumor resection guidance via intra-operative registration](https://public.kitware.com/Wiki/NeuralNav)
* Diagnosis of retinopathy of prematurity
* Analysis of vascular differences within and between populations to identify focal (e.g., stroke) and diffuse (e.g., schizophrenia) diseases.
* Vascular atlas formation
* Radiofrequency ablation guidance via intra-operative registration of pre-op CT with intra-op Ultrasound
* Quantifying tumor micro-environments

## Technical Focus

* [ Vascular pattern analysis](https://public.kitware.com/Wiki/TubeTK/Vascular_Pattern_Analysis) is the characterization and comparison of individuals and populations based on "spatial graphs" as representations of vascular networks.
* [ Sliding organ registration](https://public.kitware.com/Wiki/TubeTK/Sliding_Organ_Registration) are methods for registering images of multiple organs in which the organs may have shifted, expanded, or compressed independently.
* [ Intra-operative ultrasound registration](https://public.kitware.com/Wiki/TubeTK/Intra-operative_Ultrasound_Registration) is the grand challenge of real-time transcription of pre-operative surgical plans into intra-operative ultrasound images.

## Acknowledgement

If you find TubeTK useful for your work and publications, please include a reference to this website and to

* S. R. Aylward and E. Bullitt, “Initialization, noise, singularities, and scale in height ridge traversal for tubular object centerline extraction,” Medical Imaging, IEEE Transactions on, vol. 21, no. 2, pp. 61–75, 2002.

Thank you!

## External Links

* [TubeTK Dashboard](http://open.cdash.org/index.php?project=TubeTK)
* [TubeTK GitHub Issues](https://github.com/InsightSoftwareConsortium/TubeTK/issues)
* [TubeTK GitHub Repository](https://github.com/InsightSoftwareConsortium/TubeTK)
* [TubeTK Testing Data](https://data.kitware.com/#collection/5888b7d38d777f4f3f3085a8/folder/58a3abf08d777f0721a65b16)
