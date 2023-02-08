
## Setup (Development, early preview)

### 1. Install raspberry-pi OS Lite.

### 2. ssh into it and run the following commands to update the system and install the required dependencies:
```
sudo apt update
sudo apt upgrade
sudo reboot
sudo apt-get install libgbm1 libgl1-mesa-dri libegl1-mesa libinput10
```
When facing issues, take a look at this more detailed guide [here](https://docs.avaloniaui.net/guides/deep-dives/running-on-raspbian-lite-via-drm)

### 3. Clone this repository
### 4. Restore dependencies
```
cd src/JAIS
dotnet restore
cd ../
```

### 5. Build the binary for the raspberry-pi

Run this script from the root of the repository.
```
./build.sh
```
this script will output a single binary file named "JAIS", located in the `Build` directory.

### 6. Copy the generated binary to the raspberry-pi
Copy `Build/JAIS` onto the raspberry pi

### 7. Run the program
ssh into the raspberry and start the program with the following command:
```
sudo ./JAIS --drm
```

### 8. Autostart (optional)
In order to start this program at every boot, you must add the following lines to `/etc/rc.local`
```
export DOTNET_BUNDLE_EXTRACT_BASE_DIR=/home/pi/.net/JAIS
/home/pi/JAIS --drm
```