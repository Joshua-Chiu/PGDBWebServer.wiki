# Setting up Debian Linux

## Create the installation media

### 1. Download Debian 10 ISO file

Download the Debian 10 ISO file from its official portal,

[https://www.debian.org/releases/buster/debian-installer/](https://www.debian.org/releases/buster/debian-installer/)

### 2. Burn to media

Once the ISO file is downloaded, burn it onto a USB and make it bootable.

Use ```dd``` or [rufus](https://rufus.ie/) to clone the iso.

## Boot into the USB

Plug the USB into the machine acting as the server and boot. Repeatedly press F5 or F12 to enter the BIOS setting and boot from the USB Media.

## Setting up the OS

### Select Install
<img width="1202" alt="1" src="https://user-images.githubusercontent.com/32609753/78104126-6f285880-73a3-11ea-9edd-8df7eac747ea.png">

### Select Language
<img width="1202" alt="2" src="https://user-images.githubusercontent.com/32609753/78104129-70598580-73a3-11ea-8d71-281a2f7047b9.png">

### Select Country
<img width="1202" alt="3" src="https://user-images.githubusercontent.com/32609753/78104130-70f21c00-73a3-11ea-9efb-6e64e8ae4b48.png">

### Select Keyboard Keymap
<img width="1202" alt="4" src="https://user-images.githubusercontent.com/32609753/78104132-72234900-73a3-11ea-8bcb-f7c711aa2a02.png">

Use American English unless you have a different keyboard.

### Enter a hostname

<img width="1202" alt="5" src="https://user-images.githubusercontent.com/32609753/78104134-72bbdf80-73a3-11ea-8726-6469af77f98c.png">

### Enter a domain name

<img width="1202" alt="6" src="https://user-images.githubusercontent.com/32609753/78104135-73547600-73a3-11ea-9ab4-12230401239f.png">

### Setup a password for the root user

<img width="1202" alt="7" src="https://user-images.githubusercontent.com/32609753/78104136-73547600-73a3-11ea-982d-b474b299399f.png">

### Verify the password

<img width="1202" alt="8" src="https://user-images.githubusercontent.com/32609753/78104137-73ed0c80-73a3-11ea-8afe-de202992f2e6.png">

### Enter a name for the user

<img width="1202" alt="9" src="https://user-images.githubusercontent.com/32609753/78104139-73ed0c80-73a3-11ea-916a-cab576fac97f.png">

### Enter a username for the user

<img width="1202" alt="10" src="https://user-images.githubusercontent.com/32609753/78104140-7485a300-73a3-11ea-90df-2f5e78217233.png">

### Setup a password for the user

<img width="1202" alt="11" src="https://user-images.githubusercontent.com/32609753/78104143-7485a300-73a3-11ea-8637-fb8c15615463.png">

### Verify the password

<img width="1202" alt="12" src="https://user-images.githubusercontent.com/32609753/78104144-751e3980-73a3-11ea-956a-b133e25a5faf.png">

### Select the timezone

<img width="1202" alt="13" src="https://user-images.githubusercontent.com/32609753/78104146-751e3980-73a3-11ea-881a-834514e3682d.png">

### Select the partitioning method

<img width="1202" alt="14" src="https://user-images.githubusercontent.com/32609753/78104147-751e3980-73a3-11ea-85cc-cdb2d66ae1bc.png">

### Select the disk to partition

<img width="1202" alt="15" src="https://user-images.githubusercontent.com/32609753/78104149-75b6d000-73a3-11ea-869b-89efb7ff92c3.png">

There should be only one disk listed
### Select the partitioning scheme

<img width="1202" alt="16" src="https://user-images.githubusercontent.com/32609753/78104150-75b6d000-73a3-11ea-97ba-bab044487eac.png">

### Write changes to disk

<img width="1202" alt="17" src="https://user-images.githubusercontent.com/32609753/78104151-764f6680-73a3-11ea-934f-2dbed9d41f98.png">

### Confirm if necessary

<img width="1202" alt="18" src="https://user-images.githubusercontent.com/32609753/78104153-764f6680-73a3-11ea-952c-75fecf8f9a43.png">

### Scan for a package manager

<img width="1202" alt="19" src="https://user-images.githubusercontent.com/32609753/78104154-76e7fd00-73a3-11ea-8bbf-c349e0a0c6b3.png">

### Select the closest package mirror

<img width="1202" alt="20" src="https://user-images.githubusercontent.com/32609753/78104155-76e7fd00-73a3-11ea-9898-5b4411962108.png">

### Choose a mirror

<img width="1202" alt="21" src="https://user-images.githubusercontent.com/32609753/78104157-77809380-73a3-11ea-9aab-f4a8a846f1b7.png">

### Setup HTTP proxy

<img width="1202" alt="22" src="https://user-images.githubusercontent.com/32609753/78104158-77809380-73a3-11ea-89ef-628e1c3f4b8a.png">

### Usage Analytics Data 

<img width="1202" alt="23" src="https://user-images.githubusercontent.com/32609753/78104159-78192a00-73a3-11ea-8653-c5cdf18a6165.png">

### Select Software

<img width="1202" alt="24" src="https://user-images.githubusercontent.com/32609753/78104160-78192a00-73a3-11ea-80da-c4bbc35f059b.png">

### Installing a Bootloader

<img width="1202" alt="25" src="https://user-images.githubusercontent.com/32609753/78104161-78b1c080-73a3-11ea-883e-d86faad4acfe.png">

### Select the disk

<img width="1202" alt="26" src="https://user-images.githubusercontent.com/32609753/78104162-78b1c080-73a3-11ea-927d-e22249f3be53.png">

### Complete the installation

<img width="1202" alt="27" src="https://user-images.githubusercontent.com/32609753/78104164-794a5700-73a3-11ea-8a12-94b7966893b0.png">

Remove the USB and select continue.

## Boot into Debian

### Login
```
Debian GNU/Linux 10 pgdbwebserver tty1
pgdbwebserver login: pgdb
Password:
```
### You're done!
```
Linux pgdbwebserver 4.19.0-8-amd64 #1 SMP Debian 4.19.98-1 (2020-01-26) x86_64

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Tue Mar 31 00:00:00 2020
pgdb@pgdbwebserver:~$ 
```
