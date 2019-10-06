**Steps which needs to be done to install `naoqi`** 
This library contains all functions necessary to reach connection witch Pepper modules. 
This is instruction for Linux systems.

1. Download SDK from here:

[Python Naoqi SDK](https://community.ald.softbankrobotics.com/en/resources/software/former-nao-versions-python-naoqi-sdk)

2. Extract downloaded file.
3. `export PYTHONPATH=$PYTHONPATH:/path/to/naoqi/python/sdk` 
or add it to `.bashrc`
`export PYTHONPATH=/path/to/naoqi/python/sdk`


After this step, try to execute `import naoqi` with use Python 2.7. 
If succeed, you are done, be happy! 

If following error occurred you are not done yet :(  
`ImportError: libqipython.so: cannot open shared object file: No such file or directory.`
Keep going! 

Your `boost` library version is probably incorrect in this case, highest supported version which can be used is **1.55**.

4. You nedd `g++-4.8` (you probably have higher version). Remember that is not recommended for your operating system to change `g++-` version so install is only as alternative. 

`sudo apt install gcc-4.8 g++-4.8`  
`sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.8 90 --slave /usr/bin/g++ g++ /usr/bin/g++-4.8 --slave /usr/bin/gcov gcov /usr/bin/gcov-4.8`

and to choose version you need use: `sudo update-alternatives --config gcc`
* Download `boost` from [here](https://www.boost.org/users/history/version_1_55_0.html)
* Extract: `$ tar --bzip2 -xf boost_1_55.tar.gz2`
* create `user-config.jam` in `tools/build/src/` and then `$ echo "using gcc : 4.8 g++-4.8 ; " >> tools/build/src/user-config.jam`
* ` $ ./bootstrap.sh --prefix=/path/to/installation`
* ` $ ./b2 --toolset=gcc-4.8 install`
* ` $ export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:/path/to/installation` here again you can add it to `.bashrc`
 
Now, I hope, it works! 
