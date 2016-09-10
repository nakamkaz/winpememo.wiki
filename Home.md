
[https://technet.microsoft.com/ja-jp/library/hh824972.aspx](https://technet.microsoft.com/ja-jp/library/hh824972.aspx)

- Environments

> set PE_BASE=C:\temp\pework

> set PE_WIM=%PE_BASE%\media\sources\boot.wim

> set PE_MOUNT=%PE_BASE%\mount


- Create PE for AMD64

 > copype amd64 %PE_BASE%

- Create PE for x86

 > copype x86 %PE_BASE%

- Mount PE Boot Image

  > Dism /Mount-Image /ImageFile:"%PE_WIM%" /index:1 /MountDir:"%PE_MOUNT%"

- Customizing PE

 - Adding File in PE to create DIR and copying files.

  > md %PE_MOUNT%\windows\MYAPPS

  > copy ANYFILE %PE_MOUNT%\windows\MYAPPS

- Commit and Unmount

  > Dism /Unmount-Image /MountDir:"%PE_MOUNT%" /commit

- Create bootable UFD image to USB Flash drive('F:')

  > MakeWinPEMedia /UFD %PE_BASE% F:

- Create bootable ISO 
  >  MakeWinPEMedia /ISO "%PE_BASE%" %PE_BASE%\bootable_pe.iso


- Create a VHD volume as V: drive 
  > diskpart

  > diskpart> create vdisk file="C:\WinPE.vhdx" maximum=1000

  > diskpart> attach vdisk

  > diskpart> create partition primary

  > diskpart> assign letter=V

  > diskpart> format fs=ntfs quick

  > diskpart> exit

- Write PE to VHD as USB Bootable Image.

  > MakeWinPEMedia /UFD %PE_BASE% V:

- Detach VHD
  > diskpart

  > diskpart> select vdisk file="C:\WinPE.vhdx"

  > diskpart> detach vdisk

  > diskpart> exit
