### Python environment
From the general python package sanity perspective, it is a good idea to use virtual environments (virtualenvs) or [Anaconda](https://www.anaconda.com/) to make sure packages from different projects do not interfere with each other. 
Check [here](https://docs.anaconda.com/anaconda/install/linux) for Anaconda installation.

1. To create an environment with python3.6
```bash
conda create --name ENVNAME python3.6
```
2. Activate a named Conda environment
```bash
conda activate ENVNAME
```

### Install Flightmare
Clone the project to your desktop (or any other directory)
```bash
cd ~/Desktop
git clone https://github.com/uzh-rpg/flightmare.git
```

### Pip install 
```bash
cd flightmare/flightlib
pip install .
```

