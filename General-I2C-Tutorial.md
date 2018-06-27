### Introduction

This tutorial will walk you through the basics of setting up and talking to a device with I2C. The goal is to help unfamiliar users get up to speed with how to use some of the cool features in Scarlet. As such, this tutorial is focused on beginners; if you are familiar with I2C this section probably won't help you much, and we recommend just using the general documentation linked below in bold.

**For the I2C general overview/basic information, consult [this documentation page](https://github.com/huskyroboticsteam/Scarlet/wiki/Using-I2C).**

So you have a device that uses I2C and you want to talk to it using Scarlet. First of all, it's good to know how I2C works. If you are unfamiliar with the platform this could get pretty confusing. Sparkfun has a good [written tutorial](https://learn.sparkfun.com/tutorials/i2c) as well as [a video](https://www.youtube.com/watch?v=UTF99NNtQ7g&t=239s) that includes SPI. Please take the time to understand the protocol if you are trying to use it. This [Texas Instruments I2C Overview](http://www.ti.com/lit/an/slva704/slva704.pdf) can also be very helpful!

I2C is generally an easy protocol to deal with; this tutorial should do a decent job explaining this to all levels. It goes into a lot to try and help you understand exactly what is happening, but this much information could be overwhelming, so just remember that if you follow the code in this example it will get you started. The more you use I2C, the more familiar you will become with it.



***

### Talking to the device

To be clear, this is not the way you should talk to a device with Scarlet. To make a new device, please refer to the documentation here. (TODO: Link this documentation)

n this tutorial, we will be demoing the MPU 6050 device from InvenSense. If you haven't already, please review the MPU 6050 Notes below [(here)](#mpu-6050-notes). We go over some critical details including determining the device address and documentation details.

So now that we know the address (0x68), let's talk to it. 

We can write and read from any registers we want. Let's read the X coordinate acceleration from this MPU
On page 7 of the register document of the MPU, we see that ACCEL_XOUT_H and ACCEL_XOUT_L are registers 59 and 60 respectively (or 0x3B and 0x3C). The "_H" register stores the "HIGH" bits and the "_L" register defines the least significant bits (because the device gives us a 16bit number and the registers are only 8bits wide, they needed two of them to store this data). Now there are two ways to approach this, we will go through both.


***

### My device has no registers!

A device without registers is relatively uncommon, so be sure that there aren't any. If you are sure, then devices without registers have their own way of communicating data and you must get familiar with it. Our VEML6070 UV sensor does not use registers, it merely lets you write data (and when you do it's automatically setup to an internal register) and read data (the raw sensor data). Essentially you select which register to are accessing by whether or not you are reading or writing to the device, so take a look at the device you are using. To write to the device and not to a register, please refer to the II2CBus methods: Write() and Read()

***

### MPU 6050 Notes

If you have taken the time to understand I2C, you know that to use it we need to know the device address in order to communicate. Sometimes that information is hard or tricky to find on a device sometimes it's easier. The MPU-6050 is an I2C or SPI sensor where that information is relatively easy to find. Best way to find it is to look at the [documentation](https://store.invensense.com/datasheets/invensense/MPU-6050_DataSheet_V3%204.pdf), CTRL/CMD+F "address" and click through until you find detailed information on the I2C address because sometimes there is a nuance. In this example, the I2C address information is detailed on page 33. The address is typically b1101000 which is 0x68 in hex (104 decimal) but can be 0x69 (105) depending on if one of the pins on the chip (A0 in this case) is pulled high. This is to allow for two of the same devices on the same I2C bus. If one's A0 pin is pulled high and the other is pulled low, there will be no device collision on the bus and everyone is happy! (Notice that A0 means address bit 0) We will assume for this example that A0 is low and the address is 0x68.

In some devices, you can only talk to the device itself (i.e. you can just write or read to the device address), but on most you can choose from multiple onboard devices with their own address to talk to, these are called registers and we need to know a lot about the registers specific to the device if we plan to use it. What's nice about the MPU 6050 is that it has a [whole document](https://www.invensense.com/wp-content/uploads/2015/02/MPU-6000-Register-Map1.pdf) dedicated to its registers (this is atypical, but they do it because this device has a LOT of registers, usually devices will have their registers detailed in their main documentation).

How is it possible that a device has a bunch of onboard devices on the same I2C bus? How does that work?

Good question. It is all handled in the backend of Scarlet and by most I2C libraries, so if you are not worried about understanding this throuroughly you can skip through the rest.

Those "onboard devices" are not visible to the main I2C bus they are only onboard, so when we talk to the device we need to tell it what register we are trying to deal with. To handle this, the standard is to begin an I2C communication with a register. We must write, to the device, one byte that tells the system which register to access. Then either write the data right after that transmission, or start a read command with the device. Below is a link, I recommend taking a look at page 7 if you are still confused (as you likely are if this is your first experience with I2C).

