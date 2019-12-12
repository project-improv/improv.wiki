# Prerequisites

`improv` depends on certain OS-specific libraries and these can be installed as followed.

### Ubuntu
   ```bash
   apt-get update
   apt-get install -y gcc g++ libgl1 libgl1-mesa-glx libqt5x11extras5
   ```

### macOS
   ```bash
   xcode-select install
   ```

### Windows
One of the primary dependencies of this project, Apache Arrow Plasma, does not have Windows support. However, in the 2017 Windows 10 Fall Creators Update, Microsoft released the Windows Subsystem for Linux (WSL) system, which enabled the use of Linux software on Windows.

1. Start Windows PowerShell as an Administrator (accessible by right clicking the `Start` button on the taskbar and choosing `Windows PowerShell (Admin)`.
2. Copy in the following command and Press Enter on the keyboard.
   ```
   Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
   ```
3. Restart the system when prompted.
4. Install Ubuntu 18.04 LTS from the [Windows Store](https://www.microsoft.com/en-us/p/ubuntu-1804-lts/9n9tngvndl3q)
5. After installation, launch the `Ubuntu 18.04 LTS` app from the Start menu. This finalizes the installation.
6. When prompted, set up the username and password of the Ubuntu system.
7. WSL can be accessed by starting Windows PowerShell and typing `wsl`.

# Installation

1. Install [Miniconda](https://docs.conda.io/en/latest/miniconda.html) (a package manager for Python).

2. Install `CaImAn`.
    ```bash
    git clone https://github.com/pearsonlab/CaImAn/
    cd CaImAn
    git checkout lite
    conda env create -n improv -f environment.yml
    conda activate improv
    pip install .
    cd ..
    ```

3. Install `improv`
    ```bash
    conda install pyqtgraph
    pip install lmdb pyarrow==0.13
    git clone https://github.com/pearsonlab/improv
    ````

4. Set the environmental variables for proper `CaImAn` functionality.
   ```bash
   export MKL_NUM_THREADS=1
   export OPENBLAS_NUM_THREADS=1
   ```

5. Add `improv` to `PYTHONPATH`.
   An absolute path is needed as shown in the example below.
   ```bash
   export PYTHONPATH=$PYTHONPATH:/home/user/improv/src  # Example path to improv/src
   ```

Note that the environmental variables has to be redefined every time a new shell is started. A more permanent solution would be to include these commands into the `.bashrc` or `.zshrc` file so that the variables are automatically redefined.
```bash
echo "export MKL_NUM_THREADS=1" >> ~/.bashrc
echo "export OPENBLAS_NUM_THREADS=1" >> ~/.bashrc
```
