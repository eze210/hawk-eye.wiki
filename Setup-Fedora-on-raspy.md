Download Fedora minimal: https://fedoraproject.org/wiki/Architectures/ARM/Raspberry_Pi?rd=Raspberry_Pi#Downloading_the_Fedora_ARM_image

This was made by following this guide:
https://opensource.com/article/17/3/how-install-fedora-on-raspberry-pi

To install on SD card we use the following (from an ubuntu or similar distribution):

sudo xzcat Fedora-Workstation-armhfp-25-1.3-sda.raw.xz | sudo dd bs=4M status=progress of=/dev/sdb

sudo growpart /dev/sdb 4

sudo resize2fs /dev/sdb4

To solve a kown bug with vc4 (from https://bugzilla.redhat.com/show_bug.cgi?id=1387733#c10):
"In addition to that (which is to blacklist "vc4" in
/etc/modprobe.d/blacklist-vc4.conf), I also had to add this to the "append"
line in /boot/extlinux/extlinux.conf:
    rd.driver.blacklist=vc4
"  

Once it boots up (can take a little while on first time) we update the system:

sudo dnf -y update
  
Also we add the wifi support:  
sudo dnf install --nogpgcheck http://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm http://download1.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm
