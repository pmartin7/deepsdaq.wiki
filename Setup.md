## Setting up a Keras environment with Python 3.4 on Windows
1. Install TMD Gcc (http://tdm-gcc.tdragon.net/)
2. Install Anaconda 3 (32 bit)
3. Open the Anaconda Command Prompt (from Windows Start Menu) as an Admin
4. Run `conda update conda`
5. Run `conda update --all`
6. create a Python 3.4 environment. Run `conda create --name py34keras python=3.4`
7. activate the environment: `activate py34keras`
8. `conda install mingw`
9. `conda install libpython`
10. `conda install numpy`
11. `conda install scipy`
12. `pip install git+git://github.com/Theano/Theano.git`
13. `pip install git+git://github.com/fchollet/keras.git`

