**NB!** This guide is **work in progress**, do not try to follow it unless you like broken setups.

***


The general architecture for developing Uyuni on macOS consists of an Uyuni server in a virtual machine that's controlled by Terraform on the native side. The rest of the tooling is set up natively.  

A fully native development environment on macOS is not possible as of this writing.  
Remaining known show stoppers are:  
 - [libvirt #75: no functional network driver on macOS](https://gitlab.com/libvirt/libvirt/-/issues/75)

The below setup has been tested on macOS Catalina (10.15).  

# Tooling & system configuration

- Install Xcode command line tools
    - Run `xcode-select --install` in the Terminal. If the service times out, you can also download the tools from [the Apple Developer portal](https://developer.apple.com/download/more/?name=for%20Xcode).
    - Once done, run `sudo xcodebuild -license` to accept the license agreement neither one of us read.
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
        - 100GB //TODO: What's a reasonable size here?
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
- For easier viewing, choose View → Scaled from the menubar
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








