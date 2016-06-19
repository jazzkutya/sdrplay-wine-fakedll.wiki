Welcome to the sdrplay-wine-fakedll wiki!

Use SDRplay RSP with sdr-radio.com SDR Console and HDSDR on linux with wine.

These are 2 wine fake-dll files (32 bit and 64 bit) that allows windows program running in wine to access the linux version of the SDRPlay API (the "driver").

This is tested on Ubuntu 14.04 LTS and wine from the wine PPA:  
https://launchpad.net/~ubuntu-wine/+archive/ubuntu/ppa

## Do not ask the authors of windows software for support. Running these software on linux is not supported by them. Open an issue here and I will try to help if I can.

## Before using this, you have to install the linux api from sdrplay.com.

## Please support opensource software development and also try CubicSDR http://cubicsdr.com/ This is developing quickly to be a nice SDR software.

HDSDR by DG0JBJ and LC. HDSDR is based on Winrad by Alberto di Bene, I2PHD. No part of HDSDR is included and distributed in this GitHub repository.

SDR-Radio.com SDRConsole is Copyright (C) 2015 by SDR-Radio.com Limited.  
SDR-Radio.com SDRConsole is available free of charge only for hobby users such as  radio amateurs and shortwave enthusiasts.  
No part of any software by SDR-Radio.com Limited is included and distributed in this GitHub repository.

# How to use with HDSDR (also works for SDRuno with extio, crippled functinality: max 1MHz sample rate, use low IF in EXTIO)

**To upgrade the SDRPlay API do all these steps again after the basic install of the sdrplay package, except the steps that say to skip.**

The linux SDRPlay API installer does not install 32 bit library on 64bit systems, you have to do this manually.

If you installed the 32bit libs earlier with these instructions you first need to do some clean up:

        sudo rm -f /usr/local/lib/i386-linux-gnu/libmirsdrapi-rsp.so
        sudo rm -f /usr/local/lib/i386-linux-gnu/libmir_sdr.so

And then:

	./SDRplay_RSP_MiricsAPI-1.9.4.run --noexec --keep
	cd package/
	sudo mkdir /usr/local/lib/i386-linux-gnu
	sudo cp libmirsdrapi-rsp-i686-1.8.1.so /usr/local/lib/i386-linux-gnu
	sudo ln -s /usr/local/lib/i386-linux-gnu/libmirsdrapi-rsp-i686-1.8.1.so /usr/local/lib/i386-linux-gnu/libmirsdrapi-rsp.so
        sudo chmod 644 /usr/local/lib/i386-linux-gnu/libmirsdrapi-rsp-i686-1.8.1.so

After this, as root, create file /etc/ld.so.conf.d/local32.conf with this one line. **Only if you did not do this earlier**.:

    /usr/local/lib/i386-linux-gnu

And now run sudo ldconfig.

Download and run the Windows version of SDRPlay API Installer with wine.

Download and install HDSDR with wine. **Skip this if you are just upgrading the SDRPlay API.**

Download and run the SDRPlay EXTIO Installer (for Windows) for SDRPlay with wine. In this installer go to the folder you installed HDSDR into and select HDSDR.exe

Download my dll files: sdrplay-wine-fakedlls-ubuntu14-1.8.1-0.tar.bz2 from here: https://github.com/jazzkutya/sdrplay-wine-fakedll/releases/tag/v1.8.1-0

Unpack the downloaded archive file. There are 2 DLL files, one 32bit and one 64bit. Both are named mir_sdr_api.dll. They are actually .so files (wine fake-dll files).

Copy the 32bit dll file to Program Files/MiricsSDR/API/x86 inside your wine C: folder. This by default is .wine/drive_c so the full path will likely be  
~/.wine/drive_c/Program Files/MiricsSDR/API/x86

# How to use with SDRConsole

Currently there is no Wine PPA for ubuntu 15.10. SDRConsole probably only works with wine1.7. For most things with Ubuntu I'd recommend to always stick to the latest LTS release.

Download and run the Windows version of SDRPlay API Installer with wine.

Download and install sdr-radio.com SDRConsole with wine.

Download winetricks from http://wiki.winehq.org/winetricks and install Visual C runtime with this command line  
./winetricks --force -q vcrun2010  
(--force is needed because SDRConsole already installed a VC2010 runtime but winetricks is needed to properly install it on wine)

Download my dll files: sdrplay-wine-fakedlls-ubuntu14-1.8.1-0.tar.bz2 from here: https://github.com/jazzkutya/sdrplay-wine-fakedll/releases/tag/v1.8.1-0

Unpack the downloaded archive file. There are 2 DLL files, one 32bit and one 64bit. Both are named mir_sdr_api.dll. There are actually .so files (wine fake-dll files).

In .wine/drive_c/Program Files/SDR-RADIO-PRO.com there is a mir_sdr_api.dll file installed by SDRConsole itself. Overwrite this with my 64 bit dll you downloaded and extracted before.
