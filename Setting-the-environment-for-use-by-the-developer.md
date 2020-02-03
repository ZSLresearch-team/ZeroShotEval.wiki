## Setting the environment for use by the developer
[Installation here](https://www.draw.io/#G15vlbcPuDeftojYPo18hu9mE0RcfmdK9c)

0. Working operating systems
 - Microsoft Windows 7, 10
 - Linux
 - Mac OS X
 - Other platforms check if there is a site [Go to the site python](https://www.python.org/).
 - On Windows XP or earlier does not work!
1. Install python
   1. [Go to the site python](https://www.python.org/).
   2. Find the tab "downloads" . Choose the OS that is on the device.
   3. The python version is from 3.7.0 and higher.
   4. After downloading, install.
      1. Set the flag to "Add Python X.Y to PATH" in the setup wizard. Without it, the command line is not available for the Python installer.
      2. Click "Install" to start the installation. It should go quickly, after which Python is ready to run.
   5.Check installation
      1. Run the command line (cmd).
      2. Enter C: \ Users \ ... username ...> pip
      3. If everything is correct, then in the command line we will see:
    Commands:

    - ...

    General options:

    - ...
2. Install [git](https://git-scm.com/downloads) for the installed OS.
3. Via git [download repository](https://github.com/ZSLresearch-team/ZeroShotEval).
4. Install the virtual environment install_to_venv.sh
  * Open a command line or terminal (depending on the system) and write there:
```bash
chmod 755 install_to_venv.sh
./install_to_venv.sh
```

### Important!

#### For VAE networks we use the PyTorch framework.

#### For GAN networks we use the TensorFlow framework.