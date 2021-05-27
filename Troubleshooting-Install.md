## PyQt5 Errors
### "DLL load failed: The specified module could not be found."
In our experience this typically has to do with competing versions of python on the same computer and generally occurs when you use `pip install pyqt5` or `pip install -r python_requirements.txt`. By using the following command you ensure that the version of python you are installing pyqt5 to is the same version you will be using to launch beams.

`python -m pip install pyqt5` or `python -m pip install -r python_requirements.txt`

If you typically invoke python with `python3` use that instead.

### (Conda) "PackagesNotFoundError"
In Anaconda, PyQt5 is simply called PyQt. So instead of `conda install pyqt5` you should use `conda install pyqt`. 
https://anaconda.org/anaconda/pyqt