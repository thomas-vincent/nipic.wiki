Download & installation: [http://freesurfer.net/fswiki/DownloadAndInstall](http://freesurfer.net/fswiki/DownloadAndInstall) 
tcsh is a dependency: `sudo aptitude install tcsh`

A licence file is required, register at: [http://surfer.nmr.mgh.harvard.edu/registration.html](http://surfer.nmr.mgh.harvard.edu/registration.html) to get it.

`SUBJECT_DIR` should be study-dependent, so it should be set before data processing.

In bash:
`export SUBJECTS_DIR=/path/to/subject/directory`


In python:
```python
import os
from subprocess import call
os.environ["SUBJECTS_DIR"] = "<path to subject directory>"
call(["freesurfer_command", "-option"])
```


Perform reconstruction (automatic full pipeline): http://freesurfer.net/fswiki/RecommendedReconstruction