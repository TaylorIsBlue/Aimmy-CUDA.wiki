## ONLY FOR LAPTOPS OR DEDICATED HYBRID SYSTEMS
If you are having issues using DirectX and Aimmy 2.2.0+ is automatically switching to GDI, it might mean you have this issue.
```ApiCode: [DXGI_ERROR_UNSUPPORTED/Unsupported], Message: [The specified device interface or feature level is not supported on this system.]```
(Find this using [DEBUG MODE](https://github.com/TaylorIsBlue/Aimmy-CUDA?tab=readme-ov-file#how-do-i-check-my-benchmarks))

## **I HIGHLY RECOMMEND YOU FIX THIS ISSUE BY USING THE FIX BELOW INSTEAD OF USING GDI!!**
## **IT WILL NOT AFFECT PERFORMANCE.**

## The FIX
Go to windows settings, graphics settings
press browse, find aimmy (CouldBeAimmyV2) and change it to your **Integrated GPU (usually AMD Radeon Graphics or Intel HD Graphics)**, it **shouldn't** be your NVIDIA GPU. This is a hot fix for microsofts bug, this issue is not **fixable** by us (not that I know of).

On Windows 11 this is what it looks like for me:
<img width="1401" height="326" alt="image" src="https://github.com/user-attachments/assets/39ffbb73-bc44-4f30-9d6c-7b9affc40b76" />
<img width="1091" height="801" alt="image" src="https://github.com/user-attachments/assets/46726fd7-f4ae-437d-b72f-9abc56a54ecd" />
<img width="1057" height="580" alt="image" src="https://github.com/user-attachments/assets/0d986644-eb9e-4495-b1fd-b5a81d1714a8" />
