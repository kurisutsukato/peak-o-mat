peak-o-mat is a data analysis and curve fitting program written in 100% Python.  It
is especially designed to fit spectroscopic data but should be suited for any
other fitting task.  It allows for clearing, transforming, fitting, calibrating,
etc. of spectra with few mouse clicks. peak-o-mat can easily be extended by
writing modules, it has been tested on windows, linux and OSX.

Installation
=============

Download the program as zip-file from https://github.com/kurisutsukato/peak-o-mat/archive/refs/heads/master.zip und unzip.
  
peak-o-mat works with all recent python versions. On window, all necessary packages can be installed by pip. Using powershell, create a virtual environment inside the peak-o-mat folder

    python3 -m venv .venv
    .venv/scripts/activate.ps1

and install the necessary packages 

    pip install -r requirements_win.txt

On ubuntu/mint base linux distributions install the venv and wxpython packages:

    sudo apt install python3-venv 
    sudo apt install python3-wxgtk4.0

create a virtual environment in the peak-o-mat folder

     python3 -m venv .venv --system-site-packages
     . .venv/bin/activate

and install the necessary packages 

     pip install -r requirements_lin.txt

Running
=======

To run peak-o-mat you have to activate the python virtual environment. Open a powershell on windows or terminal window on linux. Then, on windows:

     .venv/scripts/activate.ps1
     python peak-o-mat.py

on linux:

     . .venv/bin/activate
     python peak-o-mat.py


