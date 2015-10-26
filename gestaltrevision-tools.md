![gestaltrevision](http://nbviewer.ipython.org/github/gestaltrevision/python_for_visres/blob/master/logo.png)


<http://nbviewer.ipython.org/github/gestaltrevision/python_for_visres/blob/master/index.ipynb>



Interesting tool created by Gestaltrevision for running Psychopy experiments
<https://github.com/qbilius/psychopy_ext>

N.B The easiest way to achieve a dev environment and an experimental environment that is consistent might be with a linux environment on virtual box <http://neuro.debian.net/vm.html>

[Neurodebian Image for OSX](http://mirror.aarnet.edu.au/pub/neurodebian/vm/NeuroDebian_8.0.0_amd64.ova)


##Installing this repo 

Psychopy standalone will run an experiment fine, but to have a better development environment we need something a bit more.

Luckily the GestaltRevision people have done a lot of work on this. If you clone the Repo (ask and I'll detail that step) you will have a python script that will check for all the dependancies.

The first step would be to create a Python 2.7 environment that is separate from your normal Python 3 environment. This isn't as hard as it might sound with conda.

```{Python}
conda create -n psychopy anaconda python=2.7
```

then activate that environment 

```{Python}
source activate psychopy
```

then run the installation script (you'll need to be in the python_for_visres folder)

```{Python}
ipython check_install.py
```

This will run and give you a report on which parts are there and which are missing

MODULE CHECK

    Python: base installation
        OK
    Spyder: IDE
        OK
    NumPy: numerical computing
        OK
    SciPy: scientific functions
        OK
    Matplotlib: plot graphs
        OK
    PsychoPy_ext: streamline research
        Not found, please (re-)install
    Seaborn: statistical data visualization
        Not found, please (re-)install
    Docutils: documentation utilities
        OK
    Svgwrite: create svg images
        Not found, please (re-)install
    Pandas: data analysis toolkit
        OK
    NiBabel: access neuroimaging files
        Not found, please (re-)install
    h5py: store huge amounts of numerical data
        OK
    PyMVPA: fMRI MVPA package
        Not found, please (re-)install
    Pillow: handle images
        OK
    PsychoPy: build experiments
        Not found, please (re-)install
    IPython: interactive notebooks

So my install is missing psychopy_ext, seaborn, PyMVPA, NiBabel, Svgwrite, psychopy.

To fix that, I'll install seaborn with conda

```{Python}
conda install seaborn
```

I'll install the others with pip because conda doesn't have installs for them

``{Python}

pip install psychopy
pip install Psychopy_ext
pip install svgwrite
pip install nibabel

```

PyMVPA is a little more involved

from [](http://atmarkplant.com/install-swig-for-mac-os-x/)
install pcre and swig

*this works

http://www.jonaskaplan.com/pymvpainstallation.php#step6
*use 
brew install swig
 
  523  source activate psychopy
  517  cd PyMVPA-upstream-2.4.0.1
  519  sudo make 3rd
  520  sudo python setup.py build_ext
  521  sudo python setup.py install
  522  python

* instal wxpython too

```{Python}
conda install wxpython
```
