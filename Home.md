Welcome to the fort-pymdwizard wiki!

Instructions for installing pymdwizard from source (on Windows).  These are intended for someone with at least a basic familiarity with Python and Python installations, but should be easy for someone with minimal experience to follow.

1. #### Install Anaconda or Miniconda (https://www.continuum.io/downloads or https://conda.io/miniconda.html).  While the code is 2-3 compatible I would recommend installing the Python 3 version (64x), as 2.7 is being phased out.

2. #### Open the Anaconda command window

3. #### Add the conda-forge channel:#
   ``conda config --add channels conda-forge``




1) 

2) 

3) 

4) Install the optional conda developer tools

    `conda install conda-build`

4) Create a pymdwizard environment:
   _conda create --name pymdwizard python=3.5 pyqt=5.6.0_

5) Activate this environment:
    activate pymdwizard

6) Install git:
    _conda install git_

7) CD to the directory you want to install the actual wizard in:
    *cd c:\projects*

8) clone our pymdwizard project:
    _git clone https://github.com/talbertc-usgs/fort-pymdwizard.git_

9) CD into our project folder:
    _cd fort-pymdwizard_

10) Install the rest of our requirements:
    _conda install --yes --file requirements.txt_

11) add our git folder to the pythonpath:
    _conda develop C:\projects\fort-pymdwizard_

12) Launch the Wizard:
    _python pymdwizard\gui\MainWindow.py_
