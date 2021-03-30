# Overview

TubeTK is being developed to host algorithms for applications involving images of tubes (blood vessel in medical images, roads in satellite images, etc.). It also offers methods for handling other geometries (points, surfaces, and densities) in images.

By focusing on local geometric structure, the algorithms are able to accomplish segmentations, registrations, and other analyses that consider the physicial properties of objects and their variations, while not requiring limiting assumptions on the specific arrangement or general shape of the objects in the images. We are applying these techniques to push image understanding in new directions such as:

1. registration of abdominal images even when organs slides against one another
2. forming statistical atlases of intra-canrial vessel network topology even when that topology changes between subjects
3. segmentation of arbitrary objects in images even when intensity statistics of those objects, and the objects around them, vary from image to image.

At this time TubeTK is targeted for

1. Software developers who wish to write code to integrate our algorithms into their applications
2. Researchers who can write bash and other scripts to string together TubeTK's command-line tools

TubeTK offers various interface layers:

* **TubeTK/Base:** This is the algorithms library. It is the lowest level of access to the methods of TubeTK. It is only available via C++, and it requires considerable expertise to effectively combine and call its methods to do anything useful. Iterfacing directly with these algorithms is not recommended and is not well supported. Unit-level testing is performed continuously on these methods.
* **TubeTK/ITKModules:** This is the ITK interface to select methods in TubeTK/Base. This level of interface is intended for ITK users and Python scripts writers. The methods exposed represent a level of modularization that invites experimentation, integration with other toolkits (e.g., Scikit-Learn), and development of processing pipelines that accomplish significant image analysis goals. The interface is available as an ITK Extension and thereby available via Python using Wrapped ITK.
* **TubeTK/Applications:** These are the command-line interface (CLI) equivalents to the methods available via TubeTK/ITKModules. This is intended for bash, bat, and other system-call scripts. The level of modularization and intended users are similar to those of TubeTK/ITKModules. C++ and python-based CLIs are provided. Continuous, unit-level testing of TubeTK/ITKModules is provided via these applications.
* **TubeTK/Experiments:** These are Python Jupyter notebooks that combine many TubeTK/ITKModules into Python scripts that show how to accomplish high-level image analysis goals with TubeTK. They are intended to be an interactive basis for exploring TubeTK. Python and Jypter notebooks packages must be installed on your computer to run these. These can also be (and are) run as tests to check performance (whereas the unit-level tests focus on regression).
* **TubeTK/SlicerModules:** These are Slicer modules that combine many of the TubeTK/ITKMoudles into Slicer elements that accomplish select high-level image analysis tasks using TubeTK.

If you have questions regarding or suggestions for improving TubeTK, please do not hesitate to [contact the development team](https://public.kitware.com/Wiki/TubeTK/Contact).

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
* [TubeTK GitHub Issues](https://github.com/KitwareMedical/TubeTK/issues)
* [TubeTK GitHub Repository](https://github.com/KitwareMedical/TubeTK)
* [TubeTK Midas Platform Community](http://midas3.kitware.com/midas/community/7)
* [KitwareMedical GitHub](https://github.com/KitwareMedical)
