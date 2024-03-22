# Installation

Make sure to have some sort of Linux distro installed. ***THIS SOFTWARE DOES NOT RUN ON WINDOWS***

The software depends on many packages. The few basic ones are:
 - Python
 - GnuRadio
 - gr-LoRa-sdr
 - ssdv

Hence, the first installation steps would be to grab everything necessary:

1. Install python (usually a simple apt command)
2. Install gnuradio (usually a simple apt command)
3. Install gr-LoRa (this is the most complicated part - check out [the git repo](https://github.com/tapparelj/gr-lora_sdr))
4. Install the ssdv protocol. Go ahead and clone [the repo](https://github.com/fsphil/ssdv) and then run make to build it. ***You will need to move this binary into the main directory later for the imagery decoding to work***

From there, you will need to install the following python packages with pip (or pip3):

```
PysimpleGUI
psutil
platform
pyperclip
pysondehub
pillow
pyserial
```

Now, you need to install many misc. packages with apt:
```
rtl-sdr
libhackrf
hackrf
xsel
xclip
```
Now, clone this git repo, move the SSDV binary into the directory, and run `./start_rx.sh`. A GUI should start up, and in a moment another window should pop up regarding the demodulator spectrum view. 

If the above works, you have successfully installed the software! **HOWEVER, you still need to configure some stuff**

Run `sudo nano sondehub_config.py`. 

There will be many options regarding how telemetry data is uploaded and processed. The main things to change are the callsign field and the station location. **Please do not leave any of those fields at default**. **Make one-hundred percent sure that all offsets are set to zero.** These are used for testing and should not be used on an actual flight. 

Here is the default configuration:
```
CALLSIGN = "Ground Station Name"
LAT = 0.000
LONG = 0.000
ALT = 150
RADIO = "Radio information goes here"
ANTENNA = "Antenna information goes here"
#Danger mode:
ENABLE_DEV = False #Do not touch for regular flights! Only for testing the SondeHub connetion!
LAT_OFFSET = 0 #Do not change! Make sure this is zero!
LONG_OFFSET = 0 #Do not change! Make sure this is zero!
ALT_OFFSET = 0 #Do not change! Make sure this is zero!
```

From there, you can rerun `./start_rx.sh` and the software will take the config changes into account. Next time you run it, you do not need to configure anything. Simply run `./start_rx.sh`. 
