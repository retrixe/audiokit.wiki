## Frozen binaries for ARMv7 devices (Raspberry Pi 2) available!
## Important README for using binaries!
These binaries were built by cx_freexe on Ubuntu MATE 15.04 (Python 3.4).
Compatible with all ARMv7 devices with *nix OSes (includes Raspbian).
Depends on pyglet and avlib (installed during installation).
These binaries are not compatible with Pi 1st gen and other ARMv6 devices.
No desktop shortcut available and Pi 1 binaries will be available later.

# Instructions (for binaries)
1) To install them, download the tarball from the latest version and unpack it.

2) Open the terminal and navigate to the directory in which it is unpacked.

3) Type ./install.sh to install raspbian-music into /usr/local/bin and install dependencies.

# Instructions (for simple Python file)
1) Move raspbian-music.py to /usr/local/bin.

2) Install dependencies by running this code in the terminal 
```
sudo apt-get install libavbin0 libav-tools python3-tk
sudo pip3 install pyglet
```

# Compilation (this is a little tricky)
1) Download install.sh from binary-waterfall and raspbian-music.py.

2) Install cx_freeze by typing ```sudo pip3 install cx_freeze```

3) Navigate to the folder where the files are downloaded in the terminal and type ```cxfreeze raspbian-music.py```

4) Move the raspbian-music file out of the dist folder created and move it next to install.sh

5) Run step 3 in "Installation (for binaries)" to automatically install the newly created binary.