# Getting Started 

# Building from source 

```
$ git clone https://github.com/MozOpenHard/B2G.git
$ cd B2G
$ BRANCH=mozopenhard-v2.5-no_seccomp ./config.sh chirimen
$ ./build.sh
```

# Make image file

to run flash.sh to make image file.
```
$ ./flash.sh
```

You will get the files on rockdev/Image/

* boot.img
* kernel.img
* recovery.img
* system.img

Although, you have to get the burning tool.

# Get Tool

You have to get the tool to burn image for CHIRIMEN.

```
$ git clone git://github.com/MozOpenHard/chirimen-tools.git
$ cd B2G/rockdev/Image
$ cp boot.img kernel.img recovery.img system.img CHIRIMEN/rockdev-rk3066/Image/
```

make update image

```
$ cd CHIRIMEN/rockdev-rk3066/
$ ./mkupdate.sh
```

# Flashing the device 

run the recovery mode 

1. connect PC and CHIRIMEN with USB
2. push the recovery mode key and supply the power to CHIRIMEN
3. you can see the green LED

```
$ upgrade_tool uf update.img
```

# Testing and Reporting Bugs