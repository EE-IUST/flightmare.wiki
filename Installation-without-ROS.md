### Get Git
For the following installation instructions you will need git which you can set up with the following commands:

```bash
sudo apt-get install git
git config --global user.name "Your Name Here"
git config --global user.email "Same e-mail as used for github"
git config --global color.ui true
```
### Prerequisites

Flightmare requires CMake and GCC compiler. You will also need system packages python3, OpenMPI, and OpenCV.

#### Ubuntu
```bash
apt-get update && apt-get install -y --no-install-recommends \
   build-essential \
   cmake \
   libzmqpp-dev \
   libopencv-dev 
```

### Installation
- Clone the repo and cd into it:
    ```bash 
    git clone https://github.com/uzh-rpg/flightmare.git
    cd flightmare
    ```
- Compile the flightlib
    ```bash
    cd flightlib/build
    cmake -DCMAKE_BUILD_TYPE=Release ..
    make -j10
    ```

### Run Testing
    ```bash
     ./test_lib
    ```
    


