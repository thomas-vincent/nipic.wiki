See: 

[https://brainder.org/2012/05/08/importing-freesurfer-subcortical-structures-into-blender/](https://brainder.org/2012/05/08/importing-freesurfer-subcortical-structures-into-blender/)

[https://github.com/aestrivex/inaivu/blob/master/aseg2srf](https://github.com/aestrivex/inaivu/blob/master/aseg2srf)

Newer repository:
[https://github.com/andersonwinkler/toolbox](https://github.com/andersonwinkler/toolbox)

To extract all subcortical structures for some given subjects:

`aseg2srf -s <list of subjects or text file with 1 subject per line>`
(Takes between 1 and 2 minutes).

Produces 1 surface file (.srf) per subcortical structure in folder ascii 