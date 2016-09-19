# OBD Logger Wiki

## Build & Install
Generated .apks for Android are available for both [ARM] (https://dl.dropboxusercontent.com/u/238962768/cordova_project-armv7.android.apk) and [x86] (https://dl.dropboxusercontent.com/u/238962768/cordova_project-x86.apk). 
If you want to generate your own installers (no need to install cordova toolchain):

1. Download [Intel XDK] (https://software.intel.com/en-us/intel-xdk), this is the application used for coding this mobile app, can also used just for generating the installers. There are installers for Intel XDK in Linux, Mac and Windows.
1. Check out the source code for this app, open the project in Intel XDK.
1. Go to Build Tab, select the target OS, click on Start Builds
1. Once build is generated download and install it manually on the device. 

## Hardware
Running the app requires a OBD bluetooth connector plugged in the OBD-CAN connector of the car. ELM 327 is the model tested with this version of the app, it costs USD 10-15 in [Amazon] (https://www.amazon.com/Bluetooth-Scanner-Adapter-Diagnostic-Android/dp/B019SURWYO).

## Configuration
1. Plug the OBD connector.
1. Search Bluetooth devices, connect from the mobile phone to it (follow instructions from manufacturer).
1. Run the OBD Logger app, in "Configuration" select the Bluetooth device from the drop-down combo and select the metrics to read, e.g. RPM, Speed, etc.
1. Select the Main screen, wait until the message showing connection was OK.
1. The metrics will start to show up, updated every second.

## Testing with a simulator

If a OBD reader device is not available, it can be simulated using a special simulator [ObdSim] (https://icculus.org/obdgpslogger/obdsim.html):
For Linux/Mac, follow instructions on the [website] (https://icculus.org/obdgpslogger/obdsim.html).
For Windows:

1. Download .zip from [here] (https://icculus.org/obdgpslogger/downloads/obdsimwindows-latest.zip)
1. Unzip to any folder
1. Open Bluetooth Settings, click on "COM Ports"
1. Click "Add...", then "Inbound"
1. Open a command line window, go to folder where obdsim was unzipped
1. `odbsim -w COMx`   Replace x with the specific COM port created in previous step.
1. A window is opened showing 5 dials that can be changed manually, those will be the values offered to the device
1. On the mobile device, pair the Bluetooth connection to the Windows PC where the simulator is running.
1. Configure the OBD Logger app to use this alternate Bluetooth Connector, select metrics
1. Play with the dials and see how the values change in the OBD logger app.

## Usage: Uploading data to Google Sheets

Additionally to displaying the OBD sensor data live as it is received, the mobile app can store the data locally on the device and upload it in raw mode to a Google Sheet whenever a WIFI connection is enabled (this is to prevent using mobile data usage).
To enable the data upload, in the app Configuration, a valid URL shall be provided for the _Google Web APP Url for log uploading_ property.
Refer to this [wiki](https://github.com/jenavarro/obdlogger/wiki/Configuring-Data-upload) for additional information.

## Acknowledgements