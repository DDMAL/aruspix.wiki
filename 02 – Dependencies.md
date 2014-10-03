Aruspix uses three libraries that have to be installed on your system for it to compile. 
They are the following:

* IM 3.x ([http://www.tecgraf.puc-rio.br/im/](http://www.tecgraf.puc-rio.br/im/)) 
* Torch 3.0 ([http://www.torch.ch/](http://www.torch.ch/))
* wxWidgets 2.8.x or 3.0.x ([http://www.wxwidgets.org/](http://www.wxwidgets.org/))

This document will outline the steps involved in compiling these libraries for MacOS X and Linux operating systems.

## MacOS X ##

This was tested on MacOS X 10.7 and 10.9.

### IM Lib (3.6) ###

For MacOS X, IM Lib (3.6) is available pre-compiled:

* [https://github.com/downloads/DDMAL/aruspix/imlib_osx10.6.tar.gz](https://github.com/downloads/DDMAL/aruspix/imlib_osx10.6.tar.gz)

Other pre-compiled versions of the library are also available from the ([http://www.tecgraf.puc-rio.br/im/](http://www.tecgraf.puc-rio.br/im/)) website. Just ensure that the library you've downloaded has a file structure that matches the following example:

	\imlib
		\include : should contain all include files
		\lib : should contain all library files (libim.a, libim_process.a and libim_fftw.a)

### Torch 3 ###

For MacOS X, Torch 3 is available pre-compiled:

* [https://github.com/downloads/DDMAL/aruspix/torch3_osx10.6.tar.gz](https://github.com/downloads/DDMAL/aruspix/torch3_osx10.6.tar.gz)

For building Torch 3 from the sources see the Linux section below.

### wxWidgets ###
	
* Create two directories within the wxWidgets directory: osx-static, osx-static-debug.
* In the osx-static-debug directory run the following commands to compile for debug mode:

NOTE: this was tested with xcode 4.3, with command line tools installed (or wx will not compile).

Configure command:

	cd osx-static-debug
	../configure CFLAGS="-arch i386" CXXFLAGS="-arch i386" CPPFLAGS="-arch i386" \
		LDFLAGS="-arch i386" OBJCFLAGS="-arch i386" OBJCXXFLAGS="-arch i386" \
		--disable-shared --with-libjpeg=builtin --with-libpng=builtin --disable-universal-binary \
		--enable-debug --disable-unicode
	make clean (if necessary)
	make

In the osx-static directory, run the same commands but with:

	--disable-debug

## Linux ##

This was tested on Ubuntu 12.04.

### IM Lib (3.6) ###

IM Lib is available from [http://www.tecgraf.puc-rio.br/im/](http://www.tecgraf.puc-rio.br/im/). The version currently used (3.6) is available from [SourceForge](http://downloads.sourceforge.net/project/imtoolkit/3.6.3/Docs%20and%20Sources/im-3.6.3_Sources.tar.gz).

Make sure the that the library (pre-compiled or built from sources) has the following sturcture:

	\imlib
		\include : should contain all include files
		\lib : should contain all library files (libim.a, libim_process.a and libim_fftw.a)

### Torch 3 ###

Torch 3 is available from [http://torch.ch/torch3/downloads.html](http://torch.ch/torch3/downloads.html). For building the library, you also need xmake ([http://www.backplane.com/xmake/](http://www.backplane.com/xmake/)).

The a sample configuration file is available [here](https://github.com/DDMAL/aruspix/tree/master/doc/torch/Makefile_options_SAMPLE). The file needs to be copied in the root of the library directory and renamed according to the platform on which the library is being build (uname -s). That is, on Makefile_options_Linux on Ubuntu or Makefile_options_Darwin on MacOS X. Then run:

	make depend
	make

Make sure the that the library (pre-compiled or built from sources) has a file structure that matches the following example:

	\torch
		\include : should contain all include files
		\lib : should contain all library files (libim.a, libim_process.a and libim_fftw.a)

the \include directory is not by default in the Torch3 source package. You might need to run:

	mkdir include
	cp */*.h include


### wxWidgets ###

Because Aruspix is not a Unicode application, wxWidgets cannot be installed using apt-get and needs to be compiled. The latest 2.8 version is available from [SourceForge](http://sourceforge.net/projects/wxwindows/files/2.8.12/wxGTK-2.8.12.tar.gz/download). Version 3.0 should work as well.	

Configure command:

	mkdir gtk-build
	cd gtk-build
	../configure --disable-unicode --disable-shared
	make
	sudo make install

Note: if you are working a machine with an x86_64 architecture, you will need to force i386 by adding the following parameters to the ..configure command:

	LDFLAGS="-arch i386" OBJCFLAGS="-arch i386" OBJCXXFLAGS="-arch i386" CFLAGS="-arch i386" CXXFLAGS="-arch i386" CPPFLAGS="-arch i386"

### Other dependencies ###

Aside from the typical development utilities, a few additional libraries might have to be installed

	sudo apt-get install libgtk2.0-dev libxml2-dev libuuid-dev




