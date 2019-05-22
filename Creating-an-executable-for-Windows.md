We use [cx_freeze](https://pypi.org/project/cx_Freeze/) to create an executable for RefCurv.

Following steps are necessary:

1. Find the setup file [pkg/setup.py](https://github.com/xi2pi/RefCurv/tree/master/pkg)
2. setup.py must be copied into the main RefCurv folder (with refcurv.py) and run there (`python setup.py build`)
3. R must be included manually (as "R-3.3.2") into the main folder
4. setup_exe.bat automatizes this process

[All required Python and R packages](https://github.com/xi2pi/RefCurv/wiki/Installation-on-Windows-(for-developers)) should be installed on your machine.

We tested the method with Python 3.4.0 32-bit and R 3.5.2 32-bit.