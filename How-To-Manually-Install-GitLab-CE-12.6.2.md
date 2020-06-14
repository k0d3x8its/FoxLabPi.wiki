# Installation of GitLab CE on a Raspberry Pi 4 (4GB)
Below is how to manually install GitLab CE to a Raspberry Pi 4 with 4GB of memory. The Instructions are provided by [MikrocontrollerProjekte](https://github.com/MikrocontollerProjekte/) with smalls changes I made and, the automated installer is provided by [k0d3x8its](https://github.com/k0d3x8its/FoxLabPi/). MikrocontrollerProjekte has created a video for you to follow when manually installing GitLab CE on the Pi - find it below. Both the installer and the manual instructions will install and configure GitLab CE on your Pi.
<br>
<br>
## Content
- [Requirements](https://github.com/k0d3x8its/FoxLabPi/wiki/How-To-Manually-Install-GitLab-CE#requirements)
- [Text Instructions](https://github.com/k0d3x8its/FoxLabPi/wiki/How-To-Manually-Install-GitLab-CE#text-instructions)
  - [Update System](https://github.com/k0d3x8its/FoxLabPi/wiki/How-To-Manually-Install-GitLab-CE#update-system)
  - [Change Password](https://github.com/k0d3x8its/FoxLabPi/wiki/How-To-Manually-Install-GitLab-CE#change-password)
  - [Change Hostname](https://github.com/k0d3x8its/FoxLabPi/wiki/How-To-Manually-Install-GitLab-CE#change-hostname)
  - [Enable SSH](https://github.com/k0d3x8its/FoxLabPi/wiki/How-To-Manually-Install-GitLab-CE#enable-ssh)
  - [Mount USB Storage](https://github.com/k0d3x8its/FoxLabPi/wiki/How-To-Manually-Install-GitLab-CE#mount-usb-storage)
  - [Increase Swapsize](https://github.com/k0d3x8its/FoxLabPi/wiki/How-To-Manually-Install-GitLab-CE#increase-swapsize)
  - [Install GitLab](https://github.com/k0d3x8its/FoxLabPi/wiki/How-To-Manually-Install-GitLab-CE#install-gitlab)
  - [Check GitLab Is Running After Reboot](https://github.com/k0d3x8its/FoxLabPi/wiki/How-To-Manually-Install-GitLab-CE#check-gitlab-is-running-after-reboot)
- [Video Instructions](https://github.com/k0d3x8its/FoxLabPi/wiki/How-To-Manually-Install-GitLab-CE#video-instructions)
---
## Requirements
- Raspberry Pi 4 (4GB)
- SD Card 16GB or larger
- Raspbian OS Lite
- USB Storage *(preferably USB 3.0)*
- Internet Access *(for updating system before install and downloading GitLab)*
- Text editor such as Nano, Vi, Vim, etc.
<br>

---
## Text Instructions
Below you will type the code that is indented on each step

### Update System
- <u>**Step 1**</u>: Update system package list
  - `sudo apt update`
<br>

- <u>**Step 2**</u>: Upgrade all installed packages to their latest versions
  - `sudo apt upgrade`
<br>
<br>

### Change Password
- <u>**Step 3**</u>: Change the current password
  - `passwd`
<br>
<br>

### Change Hostname
- <u>**Step 4**</u>: Change the hostname to FoxLab. Replace FoxLab with desired hostname
  - `sudo hostnamectl set-hostname FoxLab`
<br>

- <u>**Step 5**</u>: Change the host name at /etc/hosts. Replace FoxLab with desired hostname and original hostname with *Your-Hostname*
  - `sudo sed -i "s/Your-Hostname/FoxLab/g" /etc/hosts`
<br>

### Enable SSH
- <u>**Step 6**</u>: Enable SSH
  - You can type the command `raspi-config` and enable SSH by going to *Interface Options > SSH > Enable*
    - *(Optional)* - Before inserting the SD card into the Raspberry Pi, but after flashing Raspbian, you can go to the Boot drive and add a file named *ssh*. make sure to type it exactly as it is here
<br>
<br>

### Mount USB Storage
- <u>**Step 7**</u>: Create a directory for the USB storage. Replace foxlab with desired name
  - `sudo mkdir /media/foxlab`
<br>

- <u>**Step 8**</u>: Change the owner of the directory you just created in step 7
  - `sudo chown pi /media/foxlab`
<br>

- <u>**Step 9**</u>: This command will show all devices connected to the Pi. Find the USB storage and remember which partition it is
  - `sudo fdisk -l`
    - *(Optional)* - Make sure that **ONLY** the USB storage is connected to the Pi. If so then the USB storage will always be */dev/sda1*. Going forward we will be referring to the USB storage as */dev/sda1*.
<br>

- <u>**Step 10**</u>: Format the USB storage to ext4
  - `sudo mkfs.ext4 /dev/sda1`
<br>

- <u>**Step 11**</u>: Mount the USB storage to the directory created in step 7
  - `sudo mount /dev/sda1 /media/foxlab`
<br>

- <u>**Step 12**</u>: Copy the USB storage UUID (Universally Unique Identifier) and save it to your clipboard or a document. It will be used in the next step
  - `blkid /dev/sda1`
<br>

- <u>**Step 13**</u>: Edit the fstab document
  - `sudo nano /etc/fstab`
<br>

- <u>**Step 14**</u>: Insert the UUID you copied earlier into the text below and copy the entire text and paste into the document you opened in the previous step
  - `UUID=a322538a-2390-4d4f-b13a-7f057b4f2117  /media/foxlab  ext4  defaults  0  0`
<br>

- <u>**Step 15**</u>: Now press [CTRL+X] to exit the program then press the 'Y' key to save the modification followed by pressing [ENTER] to write the changes to the file
<br>
<br>

### Increase Swapsize
- <u>**Step 16**</u>: Show RAM and swapsize
  - `free --mega | awk '{print (NR==1?"Type":""), $1, $2, $3, (NR==1?"":$4)}' | column -t`
<br>

- <u>**Step 17**</u>: Edit the swapfile document
  - `sudo nano /etc/dphys-swapfile`
<br>

- <u>**Step 18**</u>: once the file is open in nano scroll down till you see `#CONF_SWAPSIZE=2048` and remove the `#` symbol
<br>

- <u>**Step 19**</u>: Check RAM and swapsize. It should now display 2048
  - `free --mega | awk '{print (NR==1?"Type":""), $1, $2, $3, (NR==1?"":$4)}' | column -t`
<br>
<br>

### Install Gitlab
- <u>**Step 20**</u>: Download GitLab CE 12.6.2
  - `curl -Lo gitlab-ce_12.6.2-ce.0_armhf.deb https://packages.gitlab.com/gitlab/raspberry-pi2/packages/raspbian/stretch/gitlab-ce_12.6.2-ce.0_armhf.deb/download.deb`
<br>

- <u>**Step 21**</u>: Install GitLab CE 12.6.2
  - `sudo dpkg -i gitlab-ce_12.6.2-ce.0_armhf.deb`
<br>

- <u>**Step 22**</u>: Edit the GitLab configuration file
  - `sudo nano /etc/gitlab/gitlab.rb`
<br>

  - <u>**Step 22a**</u>: Once the file is open in nano scroll down till you see `external_url` and insert your IP as it is typed below (with http:// before the IP)
    - `http://19.168.78.35`
<br>

- <u>**Step 22b**</u>: Scroll down to line 440 and replace the existing path with the directory path that you created in step 7. Make sure to add `git-data` to the end of the path
  - `/media/foxlab/git-data`
<br>

  - <u>**Step 22c**</u>: Scroll down to line 750 and replace it with the text below
    - `unicorn['worker_processes'] = 2`
<br>

- <u>**Step 22d**</u>: Scroll down to line 814 and change the sidekiq concurrency to 9
  - `sidekiq['concurrency'] = 9`
<br>

- <u>**Step 26**</u>: Once all the above is conducted properly, then you can reconfigure GitLab
  - `sudo gitlab-ctl reconfigure`
<br>

- <u>**Step 27**</u>: Visit the IP address with http:// in front of it and, then you should be prompted to type in a new password. This will be the password for the admin account
  - `http://192.168.178.35`
<br>
<br>

### Check GitLab is Running After Reboot
- <u>**Step 28**</u>: Check the GitLab status and see if everything is running as it should
  - `sudo gitlab-ctl status`
<br>

- <u>**Step 29**</u>: Stop all GitLab processes
  - `sudo gitlab-ctl stop`
<br>

- <u>**Step 30**</u>: Then reboot
  - `reboot`
<br>
<br>

---
## Video Instructions
[![YouTube Video](http://img.youtube.com/vi/VVp0buV-wVM/0.jpg)](http://www.youtube.com/watch?v=VVp0buV-wVM "Installation of GitLab CE on a Raspberry Pi 4 (4GB)")