# Overview
This package does not assemble to a single program like most software. Instead, this project is a collection of programs to be run on two arduinos and a external computer. 
## Arduino Code
To upload code to the two arduinos there are two options.
### Using the Arduino IDE
The simplest of the two options would be to just use the official Arduino IDE available [here](https://www.arduino.cc/en/Main/Software). To use this option, just open the folder named "src" in the downloaded code. From here, open the .cpp file with the IDE by selecting the "import" option on the toolbar of the IDE. From here, just upload the code to the correct board.
### Using VSCode and the PlatformIO IDE plugin
The option I recommend for doing any sort of serious modification to the code is to use the PlatformIO IDE plugin. This plugin can be installed from inside VSCode in the "extensions" tab. Wait for the extension to install and then go to the Home page of the IDE. Select the "Open Project" option. From here, navigate to the source directory and select either the folder "telescope_box" or "telescope_pendant". Do this for both folders. Using the tools provided by PIO you can build, upload and view the serial monitor for the connected board.  