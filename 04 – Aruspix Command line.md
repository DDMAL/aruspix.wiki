This section outlines the steps involved in compiling the Command-line version of Aruspix. The library dependencies are identical as to the ones for the GUI version, with the exception of wxWidgets for which only the wxbase module is necessary. 

## Mac OS X ##

### wxWidgets Library (base) ###
	
* Create one directory within the wxWidgets directory: osx-static-base
* In the osx-static-base directory run the following commands:

Configure command:

	cd osx-static-base
	../configure LDFLAGS="-arch i386" OBJCFLAGS="-arch i386" OBJCXXFLAGS="-arch i386" CFLAGS="-arch i386" CXXFLAGS="-arch i386" CPPFLAGS="-arch i386" --disable-shared --with-libjpeg=builtin --with-libpng=builtin --disable-universal-binary --enable-debug --disable-gui --disable-unicode
	make clean (if necessary)
	make

###  Compilation of with XCode ###

For compiling the Command-line tool with XCode, you need to set the environment variables as for the GUI version. The values can refer to the GUI version ones of to other values if necessary. From OS X 10.9, they have to be set in the /etc/launchd.conf. 

Example:

    setenv ARUSPIX_WX_VERSION_CL 3.0
    # setenv ARUSPIX_WX_CL ARUSPIX_WX
    setenv ARUSPIX_WX_CL /Path/to/libs/wx3.0.1
    # setenv ARUSPIX_IMLIB_CL ARUSPIX_IMLIB 
    setenv ARUSPIX_IMLIB_CL /Path/to/libs/imlib3.6_10.6
    # setenv ARUSPIX_TORCH_CL ARUSPIX_TORCH
    setenv ARUSPIX_TORCH_CL /Path/to/libs/Torch3_10.6 

After the modification of the /etc/launchd.conf file, you need to restart your machine. Then open aruspix/osx/aruspix.xcodeproj with Xcode and select the aruspix-cmdline scheme. Aruspix should be ready to be compiled in both Debug and Release mode.

### Compilation with CMake ###

With CMake on OS X, you need to specify the paths to the libraries using -D parameters.

Run:

    cd cmd-line
    cmake . -DwxDir=/Path/to/libs/wx3.0.1/osx-static-base -DimDir=/Path/to/libs/imlib3.6_10.6 -DtorchDir=/Path/to/libs/Torch3_10.6
    make

## Linux (Ubuntu 12.04) Set Up ##

For building the Command-line version on Linux, you have to run:

	cd cmd-line
	cmake . -DwxDir=/usr/local/bin -DimDir=/path/to/imlib -DimDir=/path/to/torch
	make

## Using the Command-line version ##

The Command-line version simply takes a TIFF image as input and generates an Aruspix file with the recognition content. Using the sample image sample/test.tiff in ./cmd-line, you can run:

	./aruspix-cmdline sample/test.tiff

This should generate a sample/test.axz Aruspix recognition file. The file can be edited using the Aruspix GUI version. It is also possible to extract its content for other uses. Since Aruspix files are ZIP archives, you need to run:

	cd sample
	unzip test.axz page.mei

This will extract the MEI file for the page.