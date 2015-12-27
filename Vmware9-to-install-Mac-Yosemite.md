#Problems Concured

### Problem1: After installation, the default power on is by using EFI, we should change it.

###### 1.There are some settings on hardware, before power on. See below. 
Don't forget to click OK after the change.
> http://unmi.cc/vmware9-install-mac-os-x-mountain-lion/
> http://www.cnblogs.com/cndavidwang/p/3307837.html

After we choose SCSI 1:0 or 0:10, there will be 'EFI SCSI CDROM drive' option in BIOS
> http://zhidao.baidu.com/question/547047156.html

###### 2.We can choose power on to BIOS 

###### 3.[WORKED!] Delete the firmware="efi" line in the .vmx file   
EFI VMware Virtual SCSI Hard Drive 8.0 unsuccessful
解决方法：
去掉VMX文件里面的
firmware="efi"
保存重启虚拟机
* 注意，要在vmware关闭的时候change vmx file otherwise that't won't work. 

####_Finally, this is succefully. But another problem comes out: 安裝虛擬系統像真實安裝一樣，也要先進行BIOS設置：啓動虛擬機時，在VMware窗口內快速用鼠標點擊一下，並快速按一下F2鍵可進行虛擬機的Phoenix BIOS設置，用光標鍵依次選擇到Boot— CD-ROM Drive，按Shift+"+"鍵2次，使其變爲首行，再按F10保存退出，就設置好CD-ROM首啓動了（另外了解一下：按F12鍵是選擇網絡啓動；按ESC鍵是選擇啓動菜單、且僅此次使用此設置）。_

### Problem 2 : 引导成功后出现system config file '/com.apple.boot.plist' not found 这个问题

PS：InstallESD.dmg已经转换为InstallESD.ios

######1. Install another software
> http://bbs.feng.com/read-htm-tid-334563.html

but I don't want install any more softwares.

### Problem 3: Other Problems
出现提示框“Your Mac OS guest is using this CD-ROM device. The safest way to disconnet this virtual CD-ROM is by clicking Cancel, then ejecting the media from inside the guest. To continue anyway, click OK.” 选择OK。出现下面的错误：

EBIOS read error: Error 0x31。

查询度娘，应该是VMware对dmg格式文件支持不好，要用UltraISO转换为iso格式。

Mac OS X 10.8正式版的下载文件是“InstallESD.dmg”，UltraISO无法直接打开，对着“InstallESD.dmg”---右键---7-zip---打开压缩包，找到"InstallMacOSX.pkg\InstallESD.dmg”这个文件（和你下载的文件同名），点击7zip上方的“提取”，然后选择保存到一个目录下，点击“确定”即可。

提取“InstallESD.dmg”后，使用UltraISO打开“InstallESD.dmg”成功，UltraISO---工具---格式转换---标准ISO---转换为ISO格式---InstallESD.iso。

在虚拟机的设置界面把CD设置为刚才转换出来的InstallESD.iso。