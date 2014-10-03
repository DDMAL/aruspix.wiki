## MacOS X ##

For building Aruspix with XCode on MacOS X, you need to have a set of environment variables. On MacOS X 10.7, they have to be set in the ~/.MacOS/environment.plist file. In the aruspix/osx directory you will find an example of it in the XML file named sample_enviroment.plist. This file is used by Xcode to set the following environment variables for linking purposes:
	
* ARUSPIX_IMLIB: Location of IM library.
* ARUSPIX_TORCH: Location of Torch library.
* ARUSPIX_WX: Location of wxWidgets library.
* ARUSPIX_WX_VERSION: wxWidgets library version number.

environment.plist prototype:

	<?xml version="1.0" encoding="UTF-8"?>
	<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
	<plist version="1.0">
	<dict>
	    <key>ARUSPIX_IMLIB</key>
	    <string>/Users/puginl/libs/imlib</string>
	    <key>ARUSPIX_TORCH</key>
	    <string>/Users/puginl/libs/Torch3</string>
	    <key>ARUSPIX_WX</key>
	    <string>/Users/puginl/libs/wx2.8.11</string>
	    <key>ARUSPIX_WX_VERSION</key>
	    <string>2.8</string>
	</dict>
	</plist>

* You must modify the paths within this file to match your directory structure and rename it environment.plist.
* In your home directory create the following hidden directory: .MacOSX.
* Now copy the modified environment.plist file into the .MacOSX directory.
* You must now log out and log back in.

From MacOS X 10.9, they have to be set in the /etc/launchd.conf. 

Example:

    setenv ARUSPIX_WX_VERSION 2.8
    setenv ARUSPIX_WX /Path/to/libs/wx2.8.12
    setenv ARUSPIX_IMLIB /Path/to/libs/imlib3.6_10.6
    setenv ARUSPIX_TORCH /Path/to/libs/Torch3_10.6 

After the modification of the /etc/launchd.conf file, you need to restart your machine.

### Compilation of Machine Learning Executables used by Aruspix ###

* Open aruspix/osx/torch.xcodeproj with XCode.
* Compile the following executables in both release and debug mode: adapt, decoder, ngram.

### Compilation of Aruspix ###

Open aruspix/osx/aruspix.xcodeproj with XCode.
Aruspix should be ready to be compiled in Debug mode.

## Linux ##

	mkdir build
	cd build
	cmake ../linux -DwxDir=/usr/local/bin -DimDir=/path/to/imlib -DtorchDir=/path/to/torch
	make