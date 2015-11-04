How to compile on Ubuntu 14.04 (and hopefully similar, like Mint)

Compiling from source requires the wine1.7-dev package: sudo apt-get install wine1.7-dev
(from the wine PPA)
Compiling the 32 bit dll on 64 bit systems requires a 32bit c-compiler:
sudo apt-get install gcc-multilib

compiling the 32bit dll goes like this:

    vrm@zivatar:~/git$ git clone https://github.com/jazzkutya/sdrplay-wine-fakedll.git
    Cloning into 'sdrplay-wine-fakedll'...
    remote: Counting objects: 21, done.
    remote: Compressing objects: 100% (15/15), done.
    remote: Total 21 (delta 6), reused 17 (delta 4), pack-reused 0
    Unpacking objects: 100% (21/21), done.
    Checking connectivity... done.
    vrm@zivatar:~/git$ cd sdrplay-wine-fakedll/mir_sdr_api/
    vrm@zivatar:~/git/sdrplay-wine-fakedll/mir_sdr_api$ make
    winegcc -c  -mno-cygwin -m32 -I.   -o mir_sdr_api_main.o mir_sdr_api_main.c
    winegcc -shared mir_sdr_api.spec -mno-cygwin -m32 -o mir_sdr_api.dll.so mir_sdr_api_main.o  -lmirsdrapi-rsp   -lodbc32 -lole32 -loleaut32 -lwinspool -lodbccp32 -luuid 
    vrm@zivatar:~/git/sdrplay-wine-fakedll/mir_sdr_api$

to compile 64bit dll use make -f Makefile-64bit
The result is a mir_sdr_api.dll.so file in the same directory. Rename it to mir_sdr_api.dll and put in a place where it's needed.
