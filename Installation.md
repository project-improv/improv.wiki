# Windows
One of the primary dependencies of this project, Apache Arrow Plasma, does not have Windows support. However, in the 2017 Windows 10 Fall Creators Update, Microsoft released the Windows Subsystem for Linux (WSL) system, which enabled the use of Linux software on Windows.

## Materials
* Windows 10 Fall Creators (Build 1709) or later

## Procedure
1. Start Windows PowerShell as an Administrator (accessible by right clicking the `Start` button on the taskbar and choosing `Windows PowerShell (Admin)`.
2. Copy in the following command and Press Enter on the keyboard.
```
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
```
3. Restart the system when prompted.
4. Install Ubuntu 18.04 LTS from the [Windows Store](https://www.microsoft.com/en-us/p/ubuntu-1804-lts/9n9tngvndl3q)
5. After installation, launch the `Ubuntu 18.04 LTS` app from the Start menu. This finalizes the installation.
6. When prompted, set up the username and password of the Ubuntu system.
7. Update Ubuntu softwares and install required programs by typing the following commands into the shell.
```bash
apt update
apt upgrade
apt install build-essential libgl1-mesa-glx libqt5x11extras5
```
8. Install Miniconda (a package manager for Python).
```bash
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
chmod +x Miniconda3-latest-Linux-x86_64.sh
./Miniconda3-latest-Linux-x86_64.sh
```
9. Read the license agreement carefully and state your agreement (say yes to everything).
10. Close the shell.
11. Download `CaImAn` and `improv`, either from GitHub or using the `git` command. Note that `git clone` does not work in WSL without root permission due to differences in file system.
12. Start WSL by starting Windows PowerShell and typing `wsl`. There should be a `(base)` in front of each new line.
13. Go to the `CaImAn` directory using `cd`. Windows directory are located in `\mnt`.
14. Create the `conda` environment using the following commands.
```
conda env create -n caiman -f environment.yml
```
15. Install the remaining packages.
```
conda activate caiman
conda install pyqtgraph pyarrow
pip install -e .
python caimanmanager.py --inplace install
```
