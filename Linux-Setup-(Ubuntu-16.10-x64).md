# Ubuntu 16.10 64bits - Distrib Packages

Firstly, you need to clone this repo and get into the main directory (for example `/home/my_user/PySimulator`). Then, you have to enter the next instructions through a terminal:

- `python setup.py build`
- `sudo python setup.py install` (sudo is used to enter those commands as root)
- as many dependencies are missing, you have to add: `sudo apt-get install python-numpy gfortran python-nose python-h5py g++ libblas-dev liblapack-dev libblas3 liblapack3  python-scipy libfreetype6 libfreetype6-dev libpng-dev make gcc python-dev libxft-dev python-chaco cmake python-pyside python-qt4 python-qt4-dev libqt4-dev libqt4-dev-bin  cython`
- `pip install kiwisolver`
- `pip install pyrecon` does not work because of a missing file (README.md) in the package, so install from github sources (https://github.com/xogeny/recon/ ▶️ unzip ▶️ `python setup install`)

Why those "python-*" dependencies instead of usig the requires.txt with `pip install -r PySimulator.egg-info/requires.txt` (or just the setup.py install) ? because some packages from pip didn't want to compile, so I used the distrib packages.

- `sudo python setup.py install`

And... `Finished processing dependencies for PySimulator==0.6`appeared !! 


# FMI setup

If you want to use FMU, you then need to install sundials and Assimulo:
- sundials (`sudo apt-get install libsundials-serial libsundials-serial-dev`)
- assimulo (from jmodelica sources or via anaconda thanks to http://www.jmodelica.org/25808 or via `pip install Assimulo` but you can get an error linked to distrib package. If you want to build it correctly from PyPI sources, wget them, in the setup.py file change all the "StrictVersion" statements to "LooseVersion" and do the `python setup.py install`)


# Launching PySimulator
Create a "script" that launches `python -m PySimulator` from the "/usr/local/lib/python2.7/dist-packages/PySimulator-0.6-py2.7.egg/PySimulator" folder.

Now, you get in the PySimulator console: 
```
FMUSimulator plug-in loading
OpenModelica plug-in loading
SimulationX plug-in loading
SimulationX plug-in could not be loaded. Error message: 'No module named pythoncom'
Wolfram plug-in loading
Wolfram plug-in could not be loaded. Error message: 'No module named mathlink'
Dymola plug-in loading
Csv plug-in loading
Mtsf plug-in loading
DymolaMat plug-in loading
SimulationXIsx plug-in loading
SimulationXCsv plug-in loading
ReconMeld plug-in loading
Testing plug-in loading
MinMax plug-in loading
FMU plug-in loading
SignalProcessing plug-in loading
EigenvalueAnalysis plug-in loading
LinearSystemAnalysis plug-in loading
```

> As a remark in case of sundials failure during apt-get or so on: (it's not necessary to recompile sundials lib from Ubuntu sources, just correct the assimulo compilation commad to specify solvers locations with regarding the sundials location to /usr)
> Get no sundials error nor OMPython as buidling the sundials from Ubuntu sources to change the compilation flags as:
> - `apt-get build-dep sundials`
> - `apt-get source sundials`
> - `cd sundials-2.5.0`
> - as declared an env vars: `CFLAGS="-g -O2 -fPIC"` then `dpkg-buildpackage -rfakeroot -uc -b` to create the deb packages (the idea is to overload the default ones)
> - `dpkg -i libsundials-*.deb`

- get back into Assimulo sources folder and delete the build directory. Recompile/install it via `python setup.py install --lapack-home=/usr/lib/lapack/ --blas-home=/usr/lib/libblas/ --sundials-home=/usr/`

For OMPython, the `pip install ompython` command does the magic. But you need to `apt-get install omniidl-python` to succeed this command. (maybe it's because I'm running a 64bits platform?)


Let's have a look at PySimulator finally 😃 