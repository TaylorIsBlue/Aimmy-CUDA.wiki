Please understand that Aimmy __usually__ doesn't work  ***well*** on computers without the following specs:
CPU: minimum 4 cores (ex. i3 12100F)
RAM: 8 GB
GPU: NVIDIA Geforce GTX 970 or __equivalent __

Generally, if your GPU is considered **"VR-READY"** you **can** run aimmy. It'll barely work on the gtx 900s, but it worked for most i've seen. Anything below that isn't going to.

> [!CAUTION]
> **KEEP IN MIND, IF YOUR GPU HAS NO CUDA / TENSORRT CORES THEN IT WILL NOT WORK. USE [REGULAR AIMMY](https://github.com/Babyhamsta/Aimmy)**

Heres what the docs of ONNXRuntime says:
```Requirements:
The DirectML execution provider requires a DirectX 12 capable device. Almost all commercially-available graphics cards released in the last several years support DirectX 12. Here are some examples of compatible hardware:

NVIDIA Kepler (GTX 600 series) and above
AMD GCN 1st Gen (Radeon HD 7000 series) and above
Intel Haswell (4th-gen core) HD Integrated Graphics and above
Qualcomm Adreno 600 and above
```
## Method 0
## **ENSURE YOU HAVE ALL CORRECT DLLS/DEPENDENCIES**

IF YOUR ESP/AIMMY IS RUNNING AT 2FPS (basically) THEN IT IS MOST LIKELY USING THE CPU (Confirm by using [DEBUG MODE](https://github.com/TaylorIsBlue/Aimmy-CUDA?tab=readme-ov-file#how-do-i-check-my-benchmarks) and then loading a model)

IF it is using the CPU **YOU DO NOT HAVE THE DLL-INCLUDED!!**

**MAKE SURE YOU DOWNLOADED THE CORRECT VERSION.**

## Method 1
1. Open Task Manager
2. Go to Details
3. Find CouldBeAimmyV2.exe (or the scrambled version, which you can find the name of in your File Explorer; for example: whgPtxc.exe)
4. Right click
5. Set priority
6. Click anything higher than "normal" on the set priority list.

## Method 2
Run aimmy on high performance by doing the following:
1. Open Settings
2. Go to Game Mode 
3. Graphics 
4. Click Browse and find CouldBeAimmyV2.exe
5. Select CouldBeAimmyV2.exe and set it to run as high performance and to make sure nothing else happens run it as admin.



## Watch this troubleshooting video for Nvidia GPUs:
https://cdn.discordapp.com/attachments/1184276809517383740/1185173476303188028/Vid.mp4?ex=65aa5550&is=6597e050&hm=7ff5a02204e81326526912220921c6df0955aaa4282dd8c9479cd98a698d7168&

(Credits to Zugg, an old member)