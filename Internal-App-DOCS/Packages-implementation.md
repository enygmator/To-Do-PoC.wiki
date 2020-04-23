# Packages implementation
We are packaging our entire app to form a python package, so that we can implement it as an API if required, and also to reduce the number of files an average app user has to deal with directly.

Packages making is the combination of all the related files into one directory and making an interface for that directory so that we can talk to the app from within the python console. This is more or less like Data-Hiding feature of OOP.

This is implemented by the `setup.py` which helps to install the python module we created using PIP (The default python package manager).

Since this is a local Package this is how we install the `ToDo Package`:
1. Using CLI, navigate to the folder (using `cd`) where the `setup.py` is located
2. Then use `pip install .` to install that package
3. This is fine, but has a disadvantage to consider. If you are still testing and developing your module, you are going to change and alter its code base. However, you are going to modify only the source, not the compressed and installed module. If you want to reflect any change in the source immediately to anywhere the module is used, you need to use -e. This is known as symlink.
`pip install -e .`
4. To uninastall the package use `pip uninstall ToDo`
5. You can verify if the packages is installed using `pip list` command
> NEW FEATURE: Coming soon --> install using `pip install ToDo` directly from the web, that is from the python PyPi Database!

>For installation requisites go [HERE](https://packaging.python.org/tutorials/installing-packages/#installing-requirements)