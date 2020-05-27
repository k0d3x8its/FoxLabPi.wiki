# Installation of GitLab CE on a Raspberry Pi 4 (4GB)
Below is how to manually install GitLab CE to a Raspberry Pi 4 with 4GB of memory. The Instructions are provided by [MikrocontrollerProjekte](https://github.com/MikrocontollerProjekte/) where the automated installer is provided by [k0d3x8its](https://github.com/k0d3x8its/FoxLabPi/). MikrocontrollerProjekte has created a video for you to follow when manually installing GitLab CE on the Pi - find it below. Both the installer and the manual instructions will install and configure GitLab CE on your Pi.
<br>
<br>
## Sections
- [Requirements](https://github.com/k0d3x8its/FoxLabPi/wiki/How-To-Manually-Install-GitLab-CE/_edit#requirements)
- [Text Instructions](https://github.com/k0d3x8its/FoxLabPi/wiki/How-To-Manually-Install-GitLab-CE/_edit#text-instructions)
- [Video Instructions](https://github.com/k0d3x8its/FoxLabPi/wiki/How-To-Manually-Install-GitLab-CE/_edit#video-instructions)
---
## Requirements
- Raspberry Pi 4 (4GB)
- SD Card 16GB or larger
- Raspbian OS Lite
- USB Storage (*preferably USB 3.0* )
- Internet Access (*for updating system before install* )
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

### Change Password
- <u>**Step 3**</u>: Display the current password
  - `passwd`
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
    - (*Optional* ) - Before inserting the SD card into the Raspberry Pi, but after flashing Raspbian, you can go to the Boot drive and add a file named *ssh*. make sure to type it exactly as it is here
<br>

### Mount USB Storage
- <u>**Step 7**</u>: Create a directory for the USB storage. Replace foxlab with desired name
  - `sudo mkdir /media/foxlab`

- <u>**Step 8**</u>:
- <u>**Step 9**</u>:
- <u>**Step 10**</u>:
- <u>**Step 11**</u>:
<br>

---
## Video Instructions
[![YouTube Video](http://img.youtube.com/vi/VVp0buV-wVM/0.jpg)](http://www.youtube.com/watch?v=VVp0buV-wVM "Installation of GitLab CE on a Raspberry Pi 4 (4GB)")