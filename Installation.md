# Installation

### Prerequisites

SUave is a platform-independent Python module with a minimal set of requirements typical of scientific computing in Python. In addition to SUave itself, you will need: 
* Python: We develop and test with version 2.7.3 but don't use version-specific features so any version 2.7+ should be compatible. 
* Numpy: Used for numerical operations throughout SUave (latest version recommended).
* Scipy: Used in core solver algorithms (latest version recommended).
* Matplotlib: strictly optional (not required to run SUave solutions) but required for plotting of results (used by the examples).

Please install and test each of these prior to installing SUave. 
(For Windows users, a handy repository of easily-installed Python packages is maintained here.)

### Recommended

These python packages are not required, but are recommended if you will be developing in SUave.

* setuptools: Used for installing developer versions of SUave.  
* pip: Useful for uninstalling SUave

Note: setuptools and pip can be installed using the same 'Command Line' instructions below.
Note: setuptools must be installed first, and pip second

### Installation

SUave is installed in a similar fashion to many Python modules via distutils. Upon installation SUave will automatically be added to the "site-packages" portion of your Python installation.

* **Windows**

 If you are using the Windows installer, double-click on the installer package and follow the instructions in the installation wizard (currently only 64-bit available).

* **Command Line Installation**

 1 - Extract the source code and navigate to the extracted directory. 
 2 - Assuming python is in your path, the entirety of the installation is: `python setup.py install`

### Test

To test that SUave is installed properly, start an interactive Python shell and check the version with the following commands:

`import SUAVE`

`print help(SUAVE)`

A list of the SUAVE package contents should be printed.
 
### Uninstalling & Upgrading

In order to upgrade to a new version of SUave, all previous versions should be uninstalled. Depending on our platform, follow the instructions below: 

* **Windows:** If you are using the Windows installer, SUave can be uninstalled in the usual way via Control Panel ---> Programs & Features ---> right click on SUave and select uninstall. 

* **Command Line Installation (Linux and Mac platforms):** Distutils does not, unfortunately, provide automatic uninstall or upgrade functionality. To manually remove SUave or upgrade to a new version:

 1 - delete the current SUave installation. This is located in your python's "site-packages".   You can test this location by 

 `import SUAVE`

 `print SUAVE.__file__`

 2 - Once deleted, simply run the installer for the new version per the instructions above. While it should be possible to install and run multiple versions of SUave simultaneously, we don't recommend this. 

Our setup.py supports setuptools and pip, which allows you to use their advanced installers and uninstallers.  See the developer installation documentation for more details.