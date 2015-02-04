** NEEDS TO BE UPDATED **

This page describes how to prepare an SD card for the Beaglebone containing the IC-706 remote applications. We use an official Debian armhf distribution for Beaglebone as a starting point and add the necessary software and configuration.

## Tested board configurations

* [Beaglebone White](http://elinux.org/BeagleBone) with [Audio Cape rev. A](http://elinux.org/CircuitCo:Audio_Cape_RevA).

## Prepare SD card with the OS

1. Download an official Debian image and put it onto an micro SD card. I recommend going with a console image but the desktop image should work as well. I have tested the following releases:
    * [2014-09-03](http://elinux.org/Beagleboard:BeagleBoneBlack_Debian#2014-09-03)
    * [2014-10-08](http://elinux.org/Beagleboard:BeagleBoneBlack_Debian#2014-10-08)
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

7. [Upgrade the Debian system](http://www.oz9aec.net/index.php/beaglebone/505-gstreamer-14-on-the-beaglebone) to Debian Jessie (tenting)

8. Install Gstreamer 1.4 (note the extra space needed on the SD card):

    <pre><code>$ sudo apt-get install \
          libgstreamer1.0-0 \
          gstreamer1.0-alsa \
          gstreamer1.0-tools \
          gstreamer1.0-plugins-base \
          gstreamer1.0-plugins-good \
          gstreamer1.0-plugins-bad
    
    8 upgraded, 265 newly installed, 0 to remove and 119 not upgraded.
    8 not fully installed or removed.
    Need to get 111 MB/121 MB of archives.
    After this operation, 312 MB of additional disk space will be used.
    </code></pre>

9. Optionally, run <code>gst-inspect-1.0</code> to check that the gstreamer installation is ok. The command will list all available elements and features. You should see no errors.

10. Optionally, install additional packages used during development:

    <pre><code>$ sudo apt-get install git gcc g++ vim alsa-utils libasound2-dev sox</code></pre>


## Install ic706-remote software

_TBD_