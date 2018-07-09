# Introduction 
This repository aims to maintain backport Conexant I2S audio device drivers to older kernel versions. We created new branches based on old kernel version branches for storing backport I2S audio driver and also other components that are required.

Furthermore, the code driver is cross-version/platform. Not all kernel versions are tested. But if you can't find the your kernel version in backport branches, you still can use codec code from ANY backport branch. The oldest supported kernel version is (currently) 3.10

This tree contains many more SoC CPU and CODEC drivers than the mainline Linux kernel and is used for the development of new ASoC features and drivers.
