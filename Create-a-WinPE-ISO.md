# Create a WinPE ISO

[watch video Create_WinPE.mp4](https://github.com/beta-tester/test/blob/master/Create_WinPE.mp4?raw=true)

## on a Windows 10 computer:
1. download "Windows ADK" and "Windows PE add-on" from Microsoft ["Download and install the Windows ADK"](https://docs.microsoft.com/en-us/windows-hardware/get-started/adk-install) page<br>![](https://github.com/beta-tester/test/blob/master/01%20-%20download%20ADK%20and%20WinPE%20add-on.png)
2. run `adksetup.exe`, the only feature you need is the **"[x] Deployment Tools"**, it needs about 100MByte.<br>![](https://github.com/beta-tester/test/blob/master/02%20-%20run%20adksetup.png)
3. run `adkwinpesetup.exe`, it needs about 6GByte.<br>![](https://github.com/beta-tester/test/blob/master/03%20-%20run%20adkwinpesetup.png)
4. run **"Deployment and Imaging Tools Environment"** as administrator.<br>![](https://github.com/beta-tester/test/blob/master/04%20-%20run%20adk%20console.png)
5. run `copype amd64 C:\WinPE_amd64`, to copy WinPE for 64bit architecture.<br>![](https://github.com/beta-tester/test/blob/master/05%20-%20copype%20amd64.png)
6. run `copype x86 C:\WinPE_x86`, to copy WinPE for 32bit architecture.<br>![](https://github.com/beta-tester/test/blob/master/06%20-%20copype%20x86.png)
7. (optional) customize your WinPE. see [WinPE Optional Components (OC) Reference](https://docs.microsoft.com/en-us/windows-hardware/manufacture/desktop/winpe-add-packages--optional-components-reference).
8. run `MakeWinPEMedia /ISO C:\WinPE_amd64 C:\WinPE_amd64\win-pe-x64.iso`, to create `win-pe-x64.iso` file.<br>![](https://github.com/beta-tester/test/blob/master/08%20-%20makewinpemedia%20amd64.png)
9. run `MakeWinPEMedia /ISO C:\WinPE_x86 C:\WinPE_x86\win-pe-x86.iso`, to create `win-pe-x86.iso` file.<br>![](https://github.com/beta-tester/test/blob/master/07%20-%20makewinpemedia%20x86.png)
10. open `\\pxe-server\srv\iso` network share
11. copy `win-pe-x64.iso` file to `\\pxe-server\srv\iso`.<br>![](https://github.com/beta-tester/test/blob/master/12%20-%20copy%20win-pe-x64.png)
12. copy `win-pe-x86.iso` file to `\\pxe-server\srv\iso`.<br>![](https://github.com/beta-tester/test/blob/master/10%20-%20copy%20win-pe-x86.png)

## on the pxe-server:
re-run `bash ~/RPi-PXE-Server/install-pxe-server_pass2.sh`, to generate pxe-menu entries for `win-pe-x86` and `win-pe-x64`.