### Introduction

This tutorial will walk you through the basics of setting up and talking to a device with I2C. The goal is to help unfamiliar users get up to speed with how to use some of the cool features in Scarlet. As such, this tutorial is focused on beginners; if you are familiar with I2C this section probably won't help you much, and we recommend just using the general documentation linked below in bold.

**For the I2C general overview/basic information, consult [this documentation page](https://github.com/huskyroboticsteam/Scarlet/wiki/Using-I2C).**

So you have a device that uses I2C and you want to talk to it using Scarlet. First of all, it's good to know how I2C works. If you are unfamiliar with the platform this could get pretty confusing. Sparkfun has a good [written tutorial](https://learn.sparkfun.com/tutorials/i2c) as well as [a video](https://www.youtube.com/watch?v=UTF99NNtQ7g&t=239s) that includes SPI. Please take the time to understand the protocol if you are trying to use it.

I2C is generally an easy protocol to deal with; this tutorial should do a decent job explaining this to all levels. It goes into a lot to try and help you understand exactly what is happening, but this much information could be overwhelming, so just remember that if you follow the code in this example it will get you started. The more you use I2C, the more familiar you will become with it.

To be clear, this is not the way you should talk to a device with Scarlet. To make a new device, please refer to the documentation here (TODO: Link this documentation)
