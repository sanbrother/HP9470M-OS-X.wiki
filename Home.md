Welcome to the HP9470M-OS-X wiki!

[AirPortBrcm4360更改Country Code的方法](https://www.tonymacx86.com/threads/changing-wifi-country-code-in-clover-patch.186957/)

[Clover配置文件说明](http://bbs.pcbeta.com/viewthread-1485696-1-1.html)  

[Resolve boot screen garble](https://www.tonymacx86.com/threads/fix-resolve-boot-screen-garble.175799/)  

[READ FIRST! Laptop Frequent Questions](https://www.tonymacx86.com/threads/faq-read-first-laptop-frequent-questions.164990/)  

[HP ProBook/EliteBook/Zbook using Clover UEFI hotpatch (10.11)](https://www.tonymacx86.com/threads/guide-hp-probook-elitebook-zbook-using-clover-uefi-hotpatch-10-11.189416/)

U盘启动盘的制作参考了以下的文章：  
[Booting the OS X installer on LAPTOPS with Clover](https://www.tonymacx86.com/threads/guide-booting-the-os-x-installer-on-laptops-with-clover.148093/)

**将U盘格式化成GPT或MBR都可以，MBR比较方便，可以直接访问EFI分区**

输入以下命令将U盘格式化成MBR：  

    # repartition /dev/disk1 MBR, two partitions
    # first partition, "CLOVER EFI" FAT32, 200MiB
    # second partition, "install_osx", HFS+J, remainder
    diskutil partitionDisk /dev/diskN 2 MBR FAT32 "CLOVER EFI" 200Mi HFS+J "install_osx" R

制作安装盘：

    # copy installer image
    sudo "/Applications/Install macOS Sierra.app/Contents/Resources/createinstallmedia" --volume  /Volumes/install_osx --applicationpath "/Applications/Install macOS Sierra.app" --nointeraction
    
    # rename
    sudo diskutil rename "Install macOS Sierra" install_osx

[Fix macOS Sierra DP1 BCM94532Z WiFi](http://www.insanelymac.com/forum/topic/312759-fix-macos-sierra-dp1-bcm94532z-wifi/)  

**清除缓存的命令：**  

    sudo touch /System/Library/Extensions && sudo kextcache -u /