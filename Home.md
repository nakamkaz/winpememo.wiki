
[https://technet.microsoft.com/ja-jp/library/hh824972.aspx](https://technet.microsoft.com/ja-jp/library/hh824972.aspx)

- Environments

> set PE_ARCH=amd64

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

 - Adding Language pack and configuring a Locale 

   [https://technet.microsoft.com/ja-jp/library/hh824926.aspx](https://technet.microsoft.com/ja-jp/library/hh824926.aspx)

   - Font Support for ja-jp 
   > Dism /Add-Package /Image:"%PE_MOUNT%" /PackagePath:"%WinPERoot%\%PE_ARCH%\WinPE_OCs\WinPE-FontSupport-JA-JP.cab"

   - base Language Pack for ja-jp
   > Dism /Add-Package /Image:"%PE_MOUNT%" /PackagePath:"%WinPERoot%\%PE_ARCH%\WinPE_OCs\ja-jp\lp.cab"

   - One Feature's Language Pack for ja-jp
   > Dism /Add-Package /Image:"%PE_MOUNT%" /PackagePath:"%WinPERoot%\%PE_ARCH%\WinPE_OCs\ja-jp\WinPE-HTA_ja-jp.cab"

   - Set default language to ja-jp
   > Dism /Set-AllIntl:ja-JP /Image:"%PE_MOUNT%"

- Check Installed Packages

  > Dism /Get-Packages /Image:"%PE_MOUNT%"

- Commit and Unmount

  > Dism /Unmount-Image /MountDir:"%PE_MOUNT%" /commit

- Create bootable UFD image to USB Flash drive('F:')

  > MakeWinPEMedia /UFD %PE_BASE% F:

- Create bootable ISO 
  >  MakeWinPEMedia /ISO "%PE_BASE%" %PE_BASE%\bootpe_%PE_ARCH%.iso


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
