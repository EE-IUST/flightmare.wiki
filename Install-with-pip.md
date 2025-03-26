### Prerequisites
If you did not do it already, please install the following packages.

```bash
sudo apt-get update && apt-get install -y --no-install-recommends \
   build-essential \
   cmake \
   libzmqpp-dev \
   libopencv-dev 
```

### Python3.6
If you are using ubuntu 20.04 (and you are **not** using conda), after installing python 3.6 you can acceess that through pip3 and python3 commands.
If you are using ubuntu 20.04 (and you are using conda), after installing python 3.6 you can acceess that through pip3.6 and python3.6 commands.

In case you want to use virtual environments:
It is a good idea to use virtual environments (virtualenvs) or [Anaconda](https://www.anaconda.com/) to make sure packages from different projects do not interfere with each other. 
Check [here](https://docs.anaconda.com/anaconda/install/linux) for Anaconda installation.

1. To create an environment with python3.6
```bash
conda create --name ENVNAME python=3.6
```
2. Activate a named Conda environment
```bash
conda activate ENVNAME
```

### Install Flightmare
Clone the project to your home (or any other <my_dir> directory)
```bash
cd ~/<my_dir>
git clone https://github.com/EE-IUST/flightmare.git
```

### Add Environment Variable

Add **FLIGHTMARE_PATH** environment variable to your `.bashrc` file:
```
echo "export FLIGHTMARE_PATH=~/<my_dir>/flightmare" >> ~/.bashrc
source ~/.bashrc
```

### Install dependencies

```bash
conda activate ENVNAME
cd flightmare/
# install tensorflow GPU (for non-gpu user, use pip install tensorflow==1.14)
pip install tensorflow-gpu==1.14
 
# install scikit
pip install scikit-build

#install opencv-python
pip install opencv-python==4.6.*
pip install opencv-python-headless==4.6.*
```

### Install flighmare (flightlib) 
```bash
cd flightmare/flightlib
# it first compile the flightlib and then install it as a python package.
pip install .
```


After installing flightlib, you can following the [[Basic Usage with Python|Basic-Usage-with-Python]] for some Reinforcement learning examples. 