The function [gen_subcortical_meshes.py](https://github.com/thomas-vincent/nipic/blob/master/sandbox/freesurfer_helpers/gen_subcortical_meshes.py) generates the meshes of subcortical structures, as well as mappable morphometrics.

It takes a list of subjects as input and produces the following files in subfolder `surf`:

* `aseg.surf.gii`: meshes of all sub-cortical structures (joined in one file). With the option --split, one can obtain one mesh per sub-cortical structure. The gifti format is used because the internal mesh format of freesurfer is undocumented and there is no convenient python writer for it. However, freesurfer works very fine with gifti.
* `aseg.Volume_mm3`, `aseg.NVoxels`, `aseg.normMean` ...: stats values mappable onto `aseg.surf.gii`, as read from `stats/aseg.stats`.

By default, all sub-cortical structures are processed, except for the ventricules. The options --labels can be used to specify the indexes of the structures to extract.
 
The annotation file file, similar to ?h.aparc.annot could not be forged so that we conveniently have the structure labels in freeview. Indeed the .annot is undocumented and quite difficult to understand. There is a function `nibabel.freesurfer.write_annot` but it's not fully functional.