|Work in progress|
| --- |

# Installation
## Dependencies
`numpy` is the only strict dependency of `gustaf`. 
Further, `gustaf` uses `vedo` for visualization, `scipy`, and [`splinepy`](https://github.com/tataratat/splinepy) for all spline related functionality.

In order to install these dependencies, there are several options:
1. using __`pip`__.
```
pip install vedo scipy splinepy
```
2. using __`conda`__ & __`pip`__
```
conda install -c anaconda numpy scipy
conda install -c conda-forge vedo 
```

_Note_:
 -  `splinepy` is developed in the same project as gustaf. In order to use all of the newest features, consider building splinepy yourself, using the installation guide on `splinepy`'s github page.
 - we recommend `vtk` version > 9
 - _ for Linux-users:_ If there are problems with the vtk version not finding libopenh264.so.5 create a soft link in the anaconda lib
directory_
```
cd <anaconda-directory>/envs/<your conda env>/lib/
ln -s libopenh264.so.2.1.1 libopenh264.so.5
```
## Installing 
In order to use gustaf from any directory and project you will have to install it. Try one of the following:
1. Installation via __*`pip`*__
```
pip install gustaf
```
2. Installation from source
```
# Clone the repository
git clone git@github.com:tataratat/gustaf.git
cd gustaf
# Install it using the current python version
python setup.py install
```
... and you are good to go.

# Build your first examples
In this chapter we will provide some jupyter notebooks, that you can follow along in order to get used to `gustaf`, for more in-depth topics please check out our documentation

## Splines
Using its dependency `splinepy`, gustaf can interpret, modify and export (rational) Bezier-Splines, BSplines and NURBS. Check out the [Jupyter Notebook on Splines](files/GettingStartedWithSplines.ipynb "GettingStartedWithSplines.ipynb")