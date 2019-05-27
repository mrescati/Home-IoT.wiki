# Demo IoT installation.
## IoT Demo
### Step 1 
Prepare the compact camera [Stv991](https://github.com/mrescati/Home-IoT/wiki/Stv991). After the plug in to the power connection (see the Stv991 camera guide) one has to set up the camera from the USB cable on a Personal computer with the required software (more of that in the Guide for the Stv991 camera).

### Step 2
Start up the AWS instance (or any other Linux instance) and start the server python script as described in the document “AWS”

`python Server.py`

### Step 3
Boot up the Nvidia Jetson TX2.
One must connect the Nvidia Jetson to the same wireless network the B2260 will be connected. 
A smartphone hotspot could do the job, the Jetson TX2 is never actually connected to the internet.
Connect the Eth cable of the Stv991 to the Ethernet port present on the Jetson TX2.
Run the following commands on a terminal session: 

`cd darknet` 

`python Fog.py` 

or

`python Fog_Automotive.py`

### Step 4
Boot up the B2260 board.
Make sure the script are present on the memory on board and the system is connected to the internet (either wireless or wireline with an eth0 cable).
Connect to the board using an ssh connection:

`ssh IP-ADDRESS`

Power-up the Bluetooth on the board. Eventually send the script folder

`scp -r FOLDER name root@ip-address`

### Step 5
Power up all the BLE devices, are mandatory to run the demo the following: 
1. Sensortile
2. “Fitbit”
3. Bio2Bit
Probably all of them will need to be charged using the USB cable.

### Step 6
Start the python script 

`
nohup python Client.py C0:82:3C:30:5B:4D F8:46:32:92:93:56
`
