There is a bash script called ["aseg2srf"](https://github.com/andersonwinkler/toolbox/blob/master/bin/aseg2srf) developed by people from brainder.org.
It calls the following freesurfer commands:
* `mri_pretess`
* `mri_tessellate`
* `mris_smooth`
* `mris_convert`

Wiki page with explanation:
[https://brainder.org/2012/05/08/importing-freesurfer-subcortical-structures-into-blender/](https://brainder.org/2012/05/08/importing-freesurfer-subcortical-structures-into-blender/)

To extract all sub-cortical structures for some given subjects:

`aseg2srf -s <list of subjects or text file with 1 subject per line>`
(Takes between 1 and 2 minutes).

Produces 1 surface file (.srf) per subcortical structure in folder ascii (but they are not in ascii format...). Not convenient to map stats onto them, it would be better to merge all surfaces into one and produce corresponding mappable stats files. 