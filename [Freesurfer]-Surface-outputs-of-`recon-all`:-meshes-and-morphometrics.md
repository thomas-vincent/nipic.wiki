# Cortical structures

* surf/?h.white : inner surface, between gray and white matter
* surf/?h.pial  : outer surface, gyral contour

A given vertex in a given cortical mesh is aligned to a corresponding vertex in the other cortical meshes. 
So we can load the same annotation file on both surfaces.

<img src="https://raw.githubusercontent.com/thomas-vincent/nipic/master/images/freesurfer_cortical_surfaces.png" height="400">

Vertex-wise morphometrics descriptors can be mapped on these surfaces, using "Overlay" under Freeview.

* surf/?h.thickness : thickness of the cortical ribon at each vertex (mm).

<img src="https://raw.githubusercontent.com/thomas-vincent/nipic/master/images/freesurfer_cortical_surfaces_thickness.png" height="250">

* surf/?h.sulc : distance (depth) between each vertex and virtual middle cortical surface (mm).

<img src="https://raw.githubusercontent.com/thomas-vincent/nipic/master/images/freesurfer_cortical_surfaces_sulc.png" height="250">

* surf/?h.curvature : curvature index (no unit) of the surface at each vertex. Positive is convex, negative is concave.

<img src="https://raw.githubusercontent.com/thomas-vincent/nipic/master/images/freesurfer_cortical_surfaces_curvature.png" height="250">

* surf/?h.volume : volume around each vertex (element surface times thickness). Maybe not very informative since it is very local and depends on the mesh resolution. 

Surfaces can be annotated to show partitioning into regions of interest (parcellation / atlas). 
See [https://surfer.nmr.mgh.harvard.edu/fswiki/CorticalParcellation](https://surfer.nmr.mgh.harvard.edu/fswiki/CorticalParcellation).

Annotation data files are located in the label/ subfolder. To display one atlas over a given surface, use "Annotation" in Freeview.

<img src="https://raw.githubusercontent.com/thomas-vincent/nipic/master/images/freesurfer_cortical_surfaces_aparc_a2009s.png" height="250">

Parcel-wise morphometrics data files are located in `stats/` subfolder. Each file is in plain text format:
`?h.aparc.stats`, `?h.aparc.a2009s.stats`, `?h.aparc.DKTatrlas.stats` (one for each parcellation). There is also `?h.aparc.pial.stats` TOCHECK. Each file contains a table with various morphometrics (NumVert SurfArea GrayVol ThickAvg ThickStd MeanCurv GausCurv FoldInd CurvInd) for each structure in the associated parcellation. 
These stats cannot be directly mapped using Freeview. The script [gen_mappable_cortical_parcel_stats.py](https://github.com/thomas-vincent/nipic/blob/master/sandbox/freesurfer_helpers/gen_mappable_cortical_parcel_stats.py) does that.

<img src="https://raw.githubusercontent.com/thomas-vincent/nipic/master/images/freesurfer_cortical_surfaces_aparc_a2009s_thickness.png" height="250">

Note also that there is a matlab function:
[https://developmentalimagingmcri.github.io/freesurfer_statsurf_display/](https://developmentalimagingmcri.github.io/freesurfer_statsurf_display/). But it does not handle sub cortical structures. For such template-based representation, it would more convenient to forge a nice SVG template and tweak it with a script to show specific results (TODO).

# Sub-cortical structures

`recon-all` does not automatically provide meshes of subcortical structures, only a segmented volume: mri/aseg.mgz. See this [this wiki's page](https://github.com/thomas-vincent/nipic/wiki/%5BFreesurfer%5D-Get-surfaces-of-subcortical-structures) to generate them, as well as corresponding mappable morphometrics.

Volumetry of sub-cortical structures (front view):

<img src="https://raw.githubusercontent.com/thomas-vincent/nipic/master/images/freesurfer_subcortical_surfaces_volumetry.png" height="300">

# Freeview automatic snapshots from command line

Generate a plot of cortical thickness with a right side-view::

`freeview -f surf/lh.pial:overlay=surf/lh.aparc.a2009s.ThickAvg:overlay_color=colorwheel,inverse:overlay_threshold=1.5,3.2 -f SYN_MTL_001_T0/surf/rh.pial:overlay=surf/rh.aparc.a2009s.ThickAvg:overlay_color=colorwheel,inverse:overlay_threshold=1.5,3.2 --layout 1 --viewport 3d --colorscale --zoom 1.5 --viewsize 1000 1000 --nocursor --hide-3d-slices -cam azimuth 180 --screenshot cortical_thickness_right.png`

This is a bit tedious and also the centering and zooming of the mesh on the final plot is difficult to control.
Freeview is more intended to use interactively. To produce plots non-interactively, eg. inside a script, Pysurfer is more suitable.

# ROI-based vs vertex-based descriptors

While performing inter-subject or group comparisons, working in the vertex space faces the problem of aligning all subjects together. It is classically performed via spatial normalization, where the surface of every subject is wrapped and remeshed onto a template. Then any given vertex is aligned across subjects, ie it corresponds to the same normalized location.
However, the wrapping procedure involves geometrical deformations that may compromise morphometric measures.

A safer choice would be to stay in the native space of each subject, ie not to perform spatial normalization and make the comparison between landmark regions. To do so, each subject's anatomy undergoes a parcellation process to delineate known anatomical structures from a given atlas. Then region-specific morphometric descriptors are computed and can be compared across subjects. 
Note that the parcellation process may also involve a normalization step to wrap the given atlas.
TODO: clarify all this.  

