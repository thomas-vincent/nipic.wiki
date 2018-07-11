The function [gen_subcortical_meshes.py](https://github.com/thomas-vincent/nipic/blob/master/sandbox/freesurfer_helpers/gen_subcortical_meshes.py) generates the meshes of subcortical structures, as well as mappable morphometrics.

It takes a list of subjects as input and produces the following files in subfolder `surf`:

* `aseg.surf.gii`: meshes of all sub-cortical structures (joined in one file). With the option --split, one can obtain one mesh per sub-cortical structure. The gifti format is used because the internal mesh format of freesurfer is undocumented and there is no convenient python writer for it. However, freesurfer works very fine with gifti.
* `aseg.Volume_mm3`, `aseg.NVoxels`, `aseg.normMean` ...: stats values mappable onto `aseg.surf.gii`, as extracted from `stats/aseg.stats`.

By default, all sub-cortical structures are processed, except for the ventricules. The options `--labels` can be used to specify the indexes of the structures to extract.
 
The annotation file (from ?h.aparc.annot) could not be forged so the structure labels will not be available in freeview. Indeed the .annot format is undocumented and quite difficult to understand. There is a function [`nibabel.freesurfer.write_annot`](https://github.com/nipy/nibabel/blob/ee4ce2a646cd49ea382d24f73e58b429d4795a49/nibabel/freesurfer/io.py#L375) but it's not fully functional. See this [thread](https://github.com/nipy/nibabel/issues/535).

Finally, note that meshes produced here are not well registered onto the MRI by anatomist (using the nifti brain file obtained via `mri_convert mri/brain.mgz mri/brain.nii`). The coordinate system is either not well written by freesurfer while exporting or not well read by anatomist.