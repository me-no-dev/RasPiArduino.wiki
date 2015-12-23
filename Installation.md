Our goal is to end up with an Arduino IDE environment into which we can enter or load sketches, compile them and then run them on an instance of a Raspberry Pi.  We are currently assuming that you have access to a PC upon which you are running the Arduino IDE.  In time, we will support Windows and Mac but for just now, we will assume just a Linux based PC (or a guest Linux running on some other operating system).  We are also assuming that your Pi is network connected to your PC.

The configuration of our story will come in two parts.  There is configuration to be done on the PC and there is configuration to be done on the Pi.  Here is the list of logical steps we will be performing and then we will break those down into more detailed steps:

####On the PC
1. Install the latest Arduino IDE.
2. Configure the IDE to know about a new board type called "RaspberryPI"
3. Download and install an ARM cross compiler tool-chain used to compile Arduino sketches on the PC for execution on the Pi

####On the Pi
1. Configure the Pi to accept the application developed and compiled on the remote PC over the network.

----

####Install the latest Arduino IDE
In this step you need to install the latest Arduino IDE.  This can be freely downloaded from the [Arduino](https://www.arduino.cc/en/Main/Software) website.  Since we are illustrating Linux here, download one of either the 32 bit or 64 bit Linux variants.  I am going to assume the 64 bit version.  At the time of writing, the download arrived as a single file called `arduino-1.6.7-linux64.tar.xz`.  Our goal is to install our Arduino IDE into the directory `/usr/local/bin`.  Now we execute the command:

```
$ sudo tar -xvf arduino-1.6.7-linux64.tar.xz --directory /usr/local/bin
```

The result will be a new directory called `/usr/local/bin/arduino-1.6.7`.  This is the Arduino install home directory.  It is within there that you will find the program called `arduino` which, if started, would launch the Arduino IDE.  However, we have more work to do yet.

####Configure the IDE to know about a new board type called "RaspberryPI"
Change to the Arduino IDE home directory (`/usr/local/bin/arduino-1.6.7`) and then into the `hardware` directory.  It is here that information about different platforms that the IDE can target is located.  From there, create a new folder called `RaspberryPi`.

```
$ sudo mkdir RaspberryPi
```

Change into that directory.

```
$ cd RaspberryPi
$ pwd
/usr/local/bin/arduino-1.6.7/hardware/RaspberryPi
$
```

Now we need to install the files necessary for building Pi applications.  We will use the `git` command to download the latest materials from the Internet.

```
$ sudo git clone https://github.com/me-no-dev/RasPiArduino piduino
```

The result will be a new directory called `piduino`.  We want to change into that directory.

```
$ cd piduino
$
```

We will find a number of files that start with `platform.txt`.

```
$ ls platform.txt*
platform.txt  platform.txt.arm-linux-gnueabihf  platform.txt.arm-none-linux-gnueabi
$
```

Care is needed here.  The `platform.txt` is the Arduino IDE configuration file used to define how the IDE will build the application.  Our eventual goal is to automate this step but for now, we need to choose **one** of these files and make it the one that will actually be used.  The one for our story is called `platform.txt.arm-linux-gnueabihf`.  We will rename this to be `platform.txt`.

```
$ sudo mv platform.txt.arm-linux-gnueabihf platform.txt
$
```

####Install the ARM compiler tool-chain
A standard C/C++ compiler on an Intel based Linux PC doesn't know how to compile to generate ARM executable code that will run on a Pi.  As such, we need to download the set of tools that run on an Intel Linux machine but generate ARM code.  Fortunately, the good folks over at Raspberry Pi have packaged these tools for us.  The repository for the tools can be found on [Github](https://github.com/raspberrypi/tools).  We recommend creating a directory at `/user/local/dev` and cloning the repository there.

```
$ sudo mkdir /usr/local/dev
$ cd /usr/local/dev
$ git clone https://github.com/raspberrypi/tools
...
$
```