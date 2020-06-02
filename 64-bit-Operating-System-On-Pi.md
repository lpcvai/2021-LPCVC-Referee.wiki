# Utilizing the 64 bit CPU

The [CPU](https://www.raspberrypi.org/products/raspberry-pi-3-model-b-plus/) of Raspberry pi 3b+ is quad-core A53 (ARMv8) 64-bit @ 1.4GHz with **hardware Float point support**. By default, the Raspbian native OS only has 32-bit. Our sample testing results show that 64 bit OS will run almost **3** times faster than 32-bit OS. 


| Name        | mp4 (45s) @ 1920 X 1080 | mp4 (45s) @ 1920 X 1080 |
| ------------- |:-------------:| :-----:|
| FPS(frame/sec)      | 2 | 2 |
| Architecture      | aarch64   |  armv7l (32bit) |
| Total Running Time (seconds) |  **804.593**     |  2178.9579 |

Thus, we strongly recommend our participants to replace their OS on pi. **However, this is not necessary since your solution submission algorithm would not be affected by different OS.**

# Replacing the Operating Systems to Fedora (64-bit) 
### _(Note: You can download any other Linux distribution of your own preference, unless you want to do the optional cross-compiling for some packages that takes very long to compile on pi)_

1. Download the 64 bit Fedora minimal image from [official website](https://fedoraproject.org/wiki/Architectures/ARM/Raspberry_Pi#aarch64_supported_images_for_Raspberry_Pi_3) to a desktop/laptop. 


2. Replace the SD card or Discard

# (Optional) Cross-compiling use DISTCC 

Since some packages on Debian does not have native supports 


