![gestaltrevision](http://nbviewer.ipython.org/github/gestaltrevision/python_for_visres/blob/master/logo.png)


<http://nbviewer.ipython.org/github/gestaltrevision/python_for_visres/blob/master/index.ipynb>



Interesting tool created by Gestaltrevision for running Psychopy experiments
<https://github.com/qbilius/psychopy_ext>


##Installing this repo 

Psychopy standalone will run an experiment fine, but to have a better development environment we need something a bit more.

Luckily the GestaltRevision people have done a lot of work on this. If you clone the Repo (ask and I'll detail that step) you will have a python script that will check for all the dependancies.

The first step would be to create a Python 2.7 environment that is separate from your normal Python 3 environment. This isn't as hard as it might sound with conda.

```{Python}
conda create -n psychopy anaconda python=2.7
```