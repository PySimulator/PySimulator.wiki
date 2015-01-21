## Python requirements
### Mandatory libraries and extension packages
 * The (32-bit-only) all-inclusive option: [Python(x,y)](http://www.pythonxy.org) >= 2.7.5
 * The manual way using provided binaries for 32 and 64-bit Python:
  * [Python 2](http://www.python.org) >= 2.7.5
  * [Setuptools](http://www.lfd.uci.edu/~gohlke/pythonlibs/#setuptools)
  * [Backports.ssl_match_hostname](http://www.lfd.uci.edu/~gohlke/pythonlibs/#backports)
  * [Tornado](http://www.lfd.uci.edu/~gohlke/pythonlibs/#tornado)
  * [PySide](http://qt-project.org/wiki/PySide_Binaries_Windows) >= 1.1
  * [NumPy](http://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy) >= 1.6
  * [Six](http://www.lfd.uci.edu/~gohlke/pythonlibs/#six)
  * [Python-Dateutil](http://www.lfd.uci.edu/~gohlke/pythonlibs/#python-dateutil)
  * [Pytz](http://www.lfd.uci.edu/~gohlke/pythonlibs/#pytz)
  * [Pyparsing](http://www.lfd.uci.edu/~gohlke/pythonlibs/#pyparsing)
  * [Matplotlib](http://www.lfd.uci.edu/~gohlke/pythonlibs/#matplotlib) >= 1.0
  * [ETS](http://www.lfd.uci.edu/~gohlke/pythonlibs/#ets) >= 4.2 (includes Traits, Chaco)
  * [PIL](http://cs101.kaist.ac.kr/2014_spring/xe/index.php?document_srl=5567) == 1.1.7 ([mirror](http://tbeu.de/py))
  * [SciPy](http://www.lfd.uci.edu/~gohlke/pythonlibs/#scipy)
  * [H5py](http://www.lfd.uci.edu/~gohlke/pythonlibs/#h5py)
  * [Pillow](http://www.lfd.uci.edu/~gohlke/pythonlibs/#pil)

### Optional libraries and extension packages
 * Some plugins have additional package dependencies:
  * [Python-sundials](http://www.lfd.uci.edu/~gohlke/pythonlibs/#python-sundials) == 0.5 (required by FMUSimulatorDLR plugin, [mirror](http://tbeu.de/py))
  * [Assimulo](http://www.lfd.uci.edu/~gohlke/pythonlibs/#assimulo) >= 2.3 (required by FMUSimulator and FMUSimulatorDLR plugin, [mirror](http://tbeu.de/py))
  * [PyWin32](http://www.lfd.uci.edu/~gohlke/pythonlibs/#pywin32) (required by SimulationX plugin)
  * [PyRecon](https://pypi.python.org/pypi/pyrecon) >= 0.3 (required by ReconMeld plugin)
  * [Msgpack-python](http://www.lfd.uci.edu/~gohlke/pythonlibs/#msgpack) >= 0.4 (required by ReconMeld plugin)
  * [DyMat](http://www.j-raedler.de/projects/DyMat) >= 0.5 (required by ReconMeld plugin)
  * [OMPython](https://pypi.python.org/pypi/OMPython) >= 2.0 (required by OpenModelica plugin)
  * [BeautifulSoup](http://www.crummy.com/software/BeautifulSoup) >= 4.3.2  (required by Testing plugin)

## Setup steps
 * Start "Install PySimulator.bat".
 * Download and install python-sundials and Assimulo packages if not yet downloaded or installed.
 * Run PySimulator by clicking on the desktop icon after the installation.

## Known problems
 * What to do if PySimulator fails to export charts as rasterized images? See [#9](../issues/9) for a possible solution.