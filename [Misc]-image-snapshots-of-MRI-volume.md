For quality checks, it is recommended to visually inspect acquired MRI data before processing. 
This allows to check for major artifacts, orientation issues, contrast inversions, etc.

From 3D MRI data, the following images are generated:
- axial, coronal and sagittal views taken at the center of the volume
- Maximum Intensity Projection (MIP) in the coronal direction

4D data is also handled, by generating 3D volumes of mean and std deviation.

Usage::

    mri_snap VOL1 VOL2 VOL3 ... [--slice_axes <LIST_OF_AXES>
                                 --mip_axes <LIST_OF_AXES>
                                 --4d_reductions <LIST_OF_REDUCTORS>]



