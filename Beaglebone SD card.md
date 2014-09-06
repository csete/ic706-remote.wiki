This page describes how to prepare an SD card for the Beaglebone containing the IC-706 remote applications. We use an official Debian armhf distribution for Beaglebone as a starting point and add the necessary software and configuration.

## Tested board configurations

* [Beaglebone White](http://elinux.org/BeagleBone) with [Audio Cape rev. A](http://elinux.org/CircuitCo:Audio_Cape_RevA).

## Prepare SD card with the OS

1. Download an official Debian image and put it onto an micro SD card. I recommend going with a console image but the desktop image should work as well. I have tested the following releases:
    * [2014-09-03](http://elinux.org/Beagleboard:BeagleBoneBlack_Debian#2014-09-03)
2. Boot up the SD card and expand the file system if necessary using the `/opt/scripts/tools/grow_partition.sh` utility.

3. Enable UART1 by adding the following line to /boot/uEnv.txt:
    
    `cape_enable=capemgr.enable_partno=BB-UART1`

4. Check that there is now both a `/dev/ttyO0` and a `/dev/ttyO1`

5. Check that the audio cape has been loaded using:
    
    <pre><code>debian@beaglebone:~$ cat /proc/asound/cards
    0 [EVM            ]: DA830_EVM - DA830 EVM
                         DA830 EVM</code></pre>

    If the audio cape has not been loaded the device tree overlay may need to be enabled manually in `/boot/uEnv.txt`

6. Update the installed packages to their latest version using:
    
    <pre><code>$ sudo apt-get update  
    $ sudo apt-get upgrade</code></pre>

7. Install additional packages required during development:

    <pre><code>$ sudo apt-get install git gcc g++ vim alsa-utils</code></pre>


## Install ic706-remote software

_TBD_