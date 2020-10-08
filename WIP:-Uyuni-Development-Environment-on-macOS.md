**NB!** This guide is **work in progress**, do not try to follow it unless you like broken setups.

***


The general architecture for developing Uyuni on macOS consists of an Uyuni server in a virtual machine that's controlled by Terraform on the host. The rest of the tooling is set up natively.  

A fully native development environment on macOS is not possible as of this writing.  
Remaining known showstoppers are:  
 - [libvirt #75: no functional network driver on macOS](https://gitlab.com/libvirt/libvirt/-/issues/75)

The target audience is technical users who are broadly familiar with virtual machines, and are reasonably comfortable with a command line.  
The below setup has been tested on macOS Catalina (10.15).  

# Tooling & system configuration

- Install Xcode command line tools
    - Open a terminal and run `$ xcode-select --install`. If the service times out, you can also download the tools from [the Apple Developer portal](https://developer.apple.com/download/more/?name=for%20Xcode).
    - Once done, run `$ sudo xcodebuild -license` to accept the license agreement neither one of us read.
- Install VirtualBox
    - [Download VirtualBox](https://www.virtualbox.org/wiki/Downloads) and run the installer
        - Since Oracle hasn't signed the binaries with an Apple Developer account, you'll need to run the installer twice, first time to failure, then System Preferences → Security & Privacy → General → Open Anyway, and then run the installer again
    - Give VirtualBox security permissions
        - System Preferences → Security & Privacy → Accessibility → Add and enable VirtualBox
        - System Preferences → Security & Privacy → Input Monitoring → Add and enable VirtualBox
        - System Preferences → Security & Privacy → Full Disk Access → Add and enable VirtualBox
- Download and install [the VirtualBox Extension Pack](https://www.virtualbox.org/wiki/Downloads)
- Download and install [Homebrew](https://brew.sh/)

# Creating a virtual machine
- Download [the openSUSE Leap DVD image](https://software.opensuse.org/distributions/leap)
- Open VirtualBox and create a new VM via New → Expert mode
    - name: SUSE
    - type: Linux
    - version: openSUSE 64-bit
    - memory: 8GB should cover most test cases, at minimum 4GB, 1-2GB per extra client
    - create a virtual hard disk now
        - VDI, dynamically allocated
        - 100GB **//TODO:** What's a reasonable size here?
- Don't start the VM yet, open VM Settings
    - Audio → Disable Audio. **NB!** Leaving audio enabled **crashes** VirtualBox on macOS Catalina (10.15.6) since the driver has changed and VirtualBox hasn't been updated to reflect it.
    - System → Motherboard → Enable EFI
    - System → Procesor → 2 or more cores if you have the system resources
    - System → Processor → Enable PAE/NX
    - Storage → Controller: IDE → Empty
        - Select Optical drive: IDE Secondary Master
        - Click the blue disk icon to choose a disk file, insert the openSUSE image
    - Network → Adapter 1 → Attached to: Bridged Adapter
- Enable nested virtualization
    - Open a Terminal and run `VBoxManage modifyvm SUSE --nested-hw-virt on`
- Start the VM

**Handy tips**
- For easier viewing, choose View → Scaled from the host menubar
- VirtualBox captures your mouse and keyboard by default, the key to break out is left <kbd>CMD</kbd>

If you have correctly inserted the iso, you'll be greeted with the openSUSE boot menu.
- Choose Installation
- Follow the Green Next Button, most default settings suffice, but notably:  
    - Be sure you choose the correct keyboard layout depending on your keyboard
    - Be sure to note down and remember your user and password, you will need those later
    - Any desktop environment is fine, you will not need it after the initial setup
- Once you've confirmed the installation, grab a snack because the installation may take a while
- Once the installation finishes and the system reboots, choose Boot from Hard Disk

If everything's correct, you'll now have a functional openSUSE virtual machine set up.  

## Take a snapshot of your virtual machine 
It is a good idea to take a snapshot of your VM before proceeding with further configuration, and in general periodically when you're done with bigger changes.  
You can do this in the VirtualBox VM list via the three dash menu next to the VM name.  

# Configuring the virtual machine

**Optional:** if you want to use copy-paste between the host and the VM:  
- Choose Devices → Insert Guest Additions CD Image from the host menubar
- In your VM, open a terminal and run `sudo /run/media/<your username>/VBox_GAs_<version number>/VBoxLinuxAdditions.run`. The version number may have been updated since this writeup, so use tab completion.  
- Restart the VM
- Choose Devices → Shared Clipboard → Bidirectional from the host menubar

## Set up an SSH server

SSH will allow Terraform to control your virtual machine to automatically configure virtual infrastructure.  

Before proceeding further, check whether you can ping your VM from your host system:
- **in the VM**, note down its IP address by opening a terminal and running `$ ip address`
- **on the host**, open a terminal, and run `$ ping <VM's IP address>`

If you can not ping the VM, check that networking is configured as shown above, especially that the network is attached to the Bridge Adapter.  
Once you can ping the VM:

- Allow SSH through the firewall
    - Open YaST → Security and Users → Firewall → Zones → Public (this is the default zone)
    - In the list of services on the left, find SSH and add it to the allowed services list on the right
    - Alternatively, you can switch to the Ports tab and manually open a TCP port if you want to use a different port than 22 for SSH
    - Press Accept to save your changes and close the settings
- Enable the SSH daemon and start it up
    - `$ sudo systemctl enable sshd`
    - `$ sudo systemctl start sshd`

### Limit SSH access with a key

This will allow us to turn off other auth modes and only enable access based on this key.

- **On the host**, confirm that you can SSH into the VM with the root user (not your regular user): `$ ssh root@<VM IP address>`  
    - If the above doesn't work, make sure networking is set up correctly and port 22 is open, for example via [nmap](https://superuser.com/q/863954/162197):
        - `$ brew install nmap`
        - `$ nmap -p 22 <VM's IP address>`
- If successful, be sure to exit the SSH session: `$ exit`
- If you don't have a personal SSH key, follow [this guide](https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) to create one **on the host**.  
- **On the host**, copy your SSH key to the root user of the VM: `$ ssh-copy-id root@<VM's IP address>`
- To confirm everything works as expected, SSH into the machine again **from the host**, this time you shouldn't be prompted for a password: `$ ssh root@<VM IP address>`
- If successful, exit the SSH session: `$ exit`

**In the VM**, edit the SSH daemon config with your editor of choice, for example

```sh
$ sudo vim /etc/ssh/sshd_config
```

Find, uncomment, and set the following fields as below:
```
PermitRootLogin yes
ChallengeResponseAuthentication no
PasswordAuthentication no
UsePAM no
```

This will allow us to log in as root with our key while disallowing logging in with a password.

Save the file and restart the daemon:
```sh
$ sudo systemctl restart sshd
```

For sanity, this is a good moment to check you can still SSH into your VM from the host machine as before.  
Also, a friendly reminder to take snapshots of your VM state.

