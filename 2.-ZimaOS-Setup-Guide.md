_Taken from: https://www.zimaspace.com/docs/zimaos/how-to-install-zimaos_
# What you’ll need
* A generic x86-64 PC with at least 25GB of storage space.
* A USB flash drive (4GB minimum).
# Getting Started
To boot ZimaOS, the BIOS needs to have UEFI boot mode enabled and Secure Boot disabled.
## Step 1: Download the ZimaOS Installation Image
To get started, download the latest ZimaOS .img file from the official GitHub release page:

👉[ ZimaOS GitHub Releases](https://github.com/IceWhaleTech/ZimaOS/releases)
## Step 2: Create a Bootable USB Drive
You need to flash the ZimaOS image to a USB drive. The easiest tool for this is Balena Etcher.
1. Download and install[ Balena Etcher](https://etcher.balena.io/#download-etcher)
1. Open Etcher and select the ZimaOS .img file.
1. Insert your USB drive and select it as the target.
1. Click Flash to start writing the image.
![alt](https://manage.icewhale.io/api/static/docs/1758610770697_open-balenaetcher-and-mount-zimaos-installer-img.png)
![alt](https://manage.icewhale.io/api/static/docs/1758610775577_select-target-usb-device-for-zimaos-image.png)
![alt](https://manage.icewhale.io/api/static/docs/1758610785477_flash-zimaos-installer-img-completed.png)
## Step 3: Boot your device from USB
1. Insert the bootable USB drive into your device.
1. Power on your PC and enter the BIOS (by pressing the Delete key)
1. Enter the BIOS/boot menu and choose Boot from USB.
![alt](https://manage.icewhale.io/api/static/docs/1758611834229_select-boot-to-install-zimaos.png)
![alt](https://manage.icewhale.io/api/static/docs/1758611857595_select-space-to-install-zimaos.png)
![alt](https://manage.icewhale.io/api/static/docs/1758611899595_confirmaton-before-install.png)
![alt](https://manage.icewhale.io/api/static/docs/1758611906569_last-chance-to-abort-the-installation.png)
![alt](https://manage.icewhale.io/api/static/docs/1758611912717_installing.png)
## Step 4: Complete ZimaOS Installation
1. Follow the on-screen instructions to install ZimaOS.
1. When the system prompts, remove the USB drive and restart the device.
1. It will now automatically boot into ZimaOS.
![alt](https://manage.icewhale.io/api/static/docs/1758613053107_installation-zimaos-done.png)
## Step 5: Access ZimaOS
After reboot, the easiest way to log in is by using ZimaClient, which can automatically detect your device on the network and help you quickly access ZimaOS.
👉 Download ZimaClient and follow the guide here:[ ZimaOS Quick Start Guide](https://www.zimaspace.com/docs/zimaos/Get-Started)
![alt](https://manage.icewhale.io/api/static/docs/1758611011147_Zimaos-webUI.png)
Alternatively, you can also check the IP address on your network and enter it into a web browser to access the ZimaOS Web UI.
![alt](https://manage.icewhale.io/api/static/docs/1758611045998_zimaos-Information-Display-Interface.png)
🎉 Congratulations! You have successfully installed ZimaOS on your device and can now start exploring all its NAS features.