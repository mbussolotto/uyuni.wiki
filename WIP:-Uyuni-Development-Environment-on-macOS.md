**NB!** This guide is **work in progress**, do not try to follow it unless you like broken setups.

***


The general architecture for developing Uyuni on macOS consists of an Uyuni server in a virtual machine that's controlled by Terraform on the host. The rest of the tooling is set up natively.  

A fully native development environment on macOS is not possible as of this writing.  
Remaining known showstoppers are:  
 - [libvirt #75: no functional network driver on macOS](https://gitlab.com/libvirt/libvirt/-/issues/75)

As a possible future alternative, nested virtualization is currently blocked by the following tickets:  
 - [VirtualBox #19245: nested virtualization greyed out](https://www.virtualbox.org/ticket/19245)

The below setup has been tested on macOS Catalina (10.15).  
 

# Hardware requirements

Hardware requirements largely depend on how many machines you want to use in your development setup. For a detailed overview, see [SUSE Manager Hardware Requirements](https://documentation.suse.com/external-tree/en-us/suma/4.1/suse-manager/installation/hardware-requirements.html).  
The recommended minimal values are:  
- for a server: at least 2 processor cores, 4GB memory
- for a client and a minion: at least 1 processor core, 1GB memory

The default configuration uses three machines: one server, one client and one minion.

# Tooling & system configuration

From the setup side, Xcode command line tools and [Homebrew](https://brew.sh/) are used for tooling dependencies, while [VirtualBox](https://www.virtualbox.org/) is used for virtualization. Alternative setups are also possible, but are not addressed in this guide.

- Install Xcode command line tools
    - Open Terminal and run `$ xcode-select --install`. If the service times out, you can also download the tools from [the Apple Developer portal](https://developer.apple.com/download/more/?name=for%20Xcode).
    - Once done, run `$ sudo xcodebuild -license` to accept the license agreement neither one of us read.
- Download and install [Homebrew](https://brew.sh/) and [Homebrew Cask](https://github.com/Homebrew/homebrew-cask)
- Install VirtualBox, either:
    - Manually: [Download VirtualBox](https://www.virtualbox.org/wiki/Downloads) and run the installer
        - Since Oracle hasn't signed the binaries with an Apple Developer account, you'll need to run the installer twice, first time to failure, then open System Preferences → Security & Privacy → General → Open Anyway, and then run the installer again
    - via Homebrew Cask: https://formulae.brew.sh/cask/virtualbox

After VirtualBox is installed:
- Give VirtualBox escalated security permissions
  - System Preferences → Security & Privacy → Accessibility → Add and enable VirtualBox
  - System Preferences → Security & Privacy → Input Monitoring → Add and enable VirtualBox
  - System Preferences → Security & Privacy → Full Disk Access → Add and enable VirtualBox
- Download and install [the VirtualBox Extension Pack](https://www.virtualbox.org/wiki/Downloads), either manually or via [the Homebrew Cask formula](https://formulae.brew.sh/cask/virtualbox-extension-pack)

## Java tooling

Download and install [JDK 11](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html).

Install Python, Ant, RPM and [`rpm2cpio`](https://formulae.brew.sh/formula/rpm2cpio):
```
$ brew install python ant rpm rpm2cpio
```

In your `.bashrc` or equivalent, add or combine:  
```
export PATH="/usr/local/bin:$PATH"
export LDFLAGS="-L/usr/local/opt/libarchive/lib"
export CPPFLAGS="-I/usr/local/opt/libarchive/include"
export PKG_CONFIG_PATH="/usr/local/opt/libarchive/lib/pkgconfig"
```

Source your rc or relaunch your terminal session to ensure the environment is correct.  
Confirm you're using the Brew version of pip3, the command should be found in `/usr/local/bin`, not `/usr/bin`. If the latter is found instead, `PATH` is incorrectly configured.

```
$ which pip3
/usr/local/bin/pip3
```

Install yaml for Python:

```
$ pip3 install PyYAML
```

In a location of your choice added to your $PATH (e.g. `~/bin`), clone [`obs-to-maven`](https://github.com/uyuni-project/obs-to-maven/):
```
$ git clone git@github.com:uyuni-project/obs-to-maven.git
$ sudo chmod a+x obs-to-maven/obs-to-maven
```

Alternatively, in your `.bashrc` or equivalent, add it to `PATH`:  
```
export PATH="<path to parent directory>/obs-to-maven:$PATH"
```

Edit `obs-to-maven/obs-to-maven` and update the shebang to use Homebrew's Python and the related packages, note the addition of `local`:
```
#!/usr/local/bin/python3
```

# Creating a virtual machine
- Download [the openSUSE Leap DVD image](https://software.opensuse.org/distributions/leap)
- Open VirtualBox and create a new VM via New → Expert mode
    - name: server
    - type: Linux
    - version: openSUSE 64-bit
    - memory: 4GB+
    - create a virtual hard disk now
        - VDI, dynamically allocated
        - 20GB+
- Don't start the VM yet, open VM Settings
    - Audio → Disable Audio. **NB!** Leaving audio enabled **crashes** VirtualBox on macOS Catalina (10.15.6) since the driver has changed and VirtualBox hasn't been updated to reflect it.
    - System → Motherboard → Enable EFI
    - System → Procesor → 2+ cores
    - System → Processor → Enable PAE/NX
    - Storage → Controller: IDE → Empty
        - Select Optical drive: IDE Secondary Master
        - Click the blue disk icon to choose a disk file, insert the openSUSE image
    - Network → Adapter 1 → Attached to: Bridged Adapter
- Start the VM

**Handy tips**
- For easier viewing, choose View → Scaled from the host menubar and resize the window as appropriate
- VirtualBox captures your mouse and keyboard by default, the key to break out is left <kbd>CMD</kbd>

If you have correctly inserted the disk image, you'll be greeted with the openSUSE boot menu.
- Choose Installation
- Follow the Green Next Button, most default settings suffice, but notably:  
    - For the system role, in the list of desktop environments, choose Server
    - Be sure you choose the correct keyboard layout depending on your keyboard
    - Be sure to note down and remember your user and password, you will need those later
- Once you've confirmed the installation, grab a snack because the installation may take a while
    - If you're having trouble connecting to repositories and are using a VPN, retry without the VPN  

If everything's correct, you'll now have a functional openSUSE virtual machine set up.  
As a final step, open the machine's settings in VirtualBox:  
- Storage → Controller: IDE → Remove the openSUSE image from the drive

## Take a snapshot of your virtual machine 
It is a good idea to take a snapshot of your VM before proceeding with further configuration, and in general, periodically when you're done with bigger changes.  
You can do this in the VirtualBox VM list via the three dash menu next to the VM name.  

# Configuring the virtual machine

Once your installation is successful, you'll be greeted by a login prompt, you can log in with the username and password you set during the installation.

**Optional:** if you want to use copy-paste between the host and the VM:  
- Choose Devices → Insert Guest Additions CD Image from the host menubar
- In your VM, run `sudo /run/media/<your username>/VBox_GAs_<version number>/VBoxLinuxAdditions.run`. The version number may have been updated since this writeup, so use tab completion.  
- Restart the VM
- Choose Devices → Shared Clipboard → Bidirectional from the host menubar

## Open ports in your firewall

Open YaST

```
$ sudo yast
```

To navigate in YaST, use arrow keys and enter to navigate within a section, tab to navigate between sections and menus, space to choose checklist items, and F-key shortcuts outlined at the bottom of the layout.  

Go to Security and Users → Firewall → Zones → Public (this is the default zone).  
From the list of services on the left, add to the allowed list on the right:

- SSH (TCP port 22)
- DNS (UDP port 53)
- mDNS (UDP port 5353)

Choose Accept to save your changes and quit YaST.

If you want to use different ports for services, you can switch to the Ports tab and manually open ports as needed.  

## Give the VM a fully qualified domain name (FQDN)

The server's FQDN is tied to the SSL certificate it uses to securely communicate with clients. Below we're going to configure the VM as `server.tf.local`, if you want to use a different setup, change the values accordingly.  

**In the VM**, set the system's hostname:
```sh
$ sudo sysctl kernel.hostname=server
$ echo "server" | sudo tee /etc/hostname
$ echo -e ".local\n.tf.local" | sudo tee -a /etc/mdns.allow
```

Install [Avahi](https://www.avahi.org/):
```
$ sudo zypper install avahi
```

Edit the Avahi configuration
```
$ sudo vim /etc/avahi/avahi-daemon.conf
```

Uncomment and set the following fields as below:
```sh
host-name=server
domain-name=tf.local 
browse-domains=local,tf.local

use-ipv4=yes
use-ipv6=no
allow-interfaces=eth0
deny-interfaces=

publish-hinfo=yes
publish-workstation=yes
publish-domain=yes
```

Edit the NSS configuration:
```
$ sudo vim /etc/nsswitch.conf
```

Uncomment and set the following fields as shown:
```
hosts: files mdns dns
networks: files mdns dns
```

Open YaST

```
$ sudo yast
```

Navigate to System → Network Settings. Under Global Options, disable IPv6. Save the settings and exit YaST.  
This change requires a system reboot:

```
$ sudo reboot
```

After the reboot, enable Avahi and start it up:
```
$ sudo systemctl enable avahi-daemon
$ sudo systemctl start avahi-daemon
```

Run a status check and confirm the host name is configured as expected (should be `server.tf.local`):
```
$ systemctl status avahi-daemon
● avahi-daemon.service - Avahi mDNS/DNS-SD Stack
   Loaded: loaded (/usr/lib/systemd/system/avahi-daemon.service; enabled; vendor preset: enabled)
   Active: active (running) since Wed 2020-10-07 14:43:03 CEST; 1 day 8h ago
 Main PID: 5143 (avahi-daemon)
   Status: "Server startup complete. Host name is server.tf.local. Local service cookie is 4268603158."
    Tasks: 1
   CGroup: /system.slice/avahi-daemon.service
           └─5143 avahi-daemon: running [server.tf.local]
```

Confirm that everything works as expected by pinging the VM by its name **from the host**:
```
$ ping server.tf.local
```

If the daemon status is correct as shown above but you cannot ping the machine, firstly check whether you can ping the machine by the IP. If that doesn't work, make sure the VM network is set to Bridged Adapter and the firewall isn't blocking you. If you can ping the VM by IP but not by the hostname, try [flushing the DNS](https://osxdaily.com/2020/08/27/how-flush-dns-cache-macos-catalina-macos-big-sur/) on the host. If you're having trouble connecting after waking the host from sleep, restarting the Avahi daemon may help.

If everything works as expected, take a snapshot of your VM.  

## Configure the SSH server

SSH will allow Terraform to control your virtual machine to reconfigure it as needed.  
Your installation should come with an SSH server already installed and running. To confirm this, run

```
$ systemctl status sshd
```

The status check should return that the SSH daemon is active. If it's inactive or no such daemon is found, see [this guide](https://en.opensuse.org/SDB:OpenSSH_basics).  

The default server setup should already have all the correct configuration values set. To confirm this, try SSHing into the machine as root **from the host**:

```
$ ssh root@server.tf.local
```

If everything works as expected, take a snapshot of your VM state, and move to the next section.  

If you can ping the machine but not SSH into it, edit the SSH daemon config **in the VM** with your editor of choice, for example

```
$ sudo vim /etc/ssh/sshd_config
```

Find, uncomment, and set the following configuration options as below:  

```
PermitRootLogin yes
PasswordAuthentication yes
```

After saving the file, restart the daemon.

```
$ sudo systemctl restart sshd
```

## Make the VM a salt minion  

[Salt](https://github.com/saltstack/salt) will allow the host machine to configure our virtual machine further over the SSH setup we've previously configured.  
In the VM:  
```
$ sudo zypper install salt-minion
```

# Multiple virtual machines

In case you want a setup with more than one machine, for example including a client and a minion, this is a good point to do so.  
Before proceeding, be sure to take a snapshot of your virtual machine.  

Shut down the virtual machine, then in VirtualBox, right click the virtual machine and choose Clone.  
In the corresponding modal, choose Expert Mode.  

- name: Choose a descriptive name for the machine, for example client for a client etc.  
- client type: Full Clone
- MAC address policy: Generate new MAC addresses
- keep disk names: No
- keep hardware UUIDs: No

Since this is a cloned machine, it's crucial that it has unique ids after the fact.  
Before starting the machine, update the machine hardware as needed. See [hardware requirements](#hardware-requirements).  

## Network configuration

Since the cloned machine has unique network interfaces, your network settings won't find the devices. This can be checked by running `ip link` and confirming the interface is marked as down.  

To fix the issue, open YaST

```
$ sudo yast
```

Navigate to System → Network Settings. Under Overview, the ethernet controller should have no IP address:

```
Name                                 │ IP Address     │ Device
82540EM Gigavbit Ethernet Controller │ Not configured │ eth1
eth0                                 │ DHCP           │ eth0
```

Highlight the `eth0` interface with no controller in the list and choose Delete.

Then highlight the ethernet controller in the list and choose Edit.  
Under Address, choose Dynamic Address.  
Under General → Device Name, set `eth0`.
Under General → Device Activation, choose At Boot Time.  
To save your changes, choose Next, which will return you to the overview view.  

In the overview view choose OK to save your changes and exit. Quit YaST, and confirm the network interfaces are now up:  

```
$ ip link
```

## Update FQDN

In order to distinguish the machine from the original source, it needs a new hostname. For clarity, it's recommended to use the same name as the machine name.  
For example, to rename the machine as a client:  

```
$ HOSTNAME=client
$ sudo sysctl kernel.hostname=$HOSTNAME
$ echo $HOSTNAME | sudo tee /etc/hostname
$ sudo sed -i -E "s/host-name=.*/host-name=$HOSTNAME/" /etc/avahi/avahi-daemon.conf
$ sudo systemctl restart avahi-daemon
```

Confirm the hostname has been updated accordingly:
```
$ systemctl status avahi-daemon
```

You should also be able to ping the new machine **from the host**:
```
$ ping client.tf.local
```

If everything works as expected, take a snapshot of the machine. If not, see debugging states from the detailed setup instructions above.

Repeat as necessary depending on how many virtual machines you need.  
The default Sumaform setup uses three: one server, one client, one minion.


# Managing virtual machines

If you've successfully trot through the previous steps, your virtual machines are ready for regular use and doesn't need to be run in windowed mode anymore.  

VirtualBox comes with [handy command line tools](https://www.virtualbox.org/manual/ch08.html), but the docs are a fairly long read. The following functions in your `.bashrc` or similar should cover most everyday needs.  

```sh
# List running VMs, will show VM name and GUID
vbox-running () {
  VBoxManage list runningvms
}

# Start a VM, takes a list of names or GUIDs, for example `$ vbox-start server`
vbox-start () {
  for item in "$@"
  do
    VBoxManage startvm $item --type headless
  done
}

# Save the current state of a VM and then stop it, takes a list of names or GUIDs, for example `$ vbox-save-stop server`
vbox-stop-save () {
  for item in "$@"
  do
    VBoxManage controlvm $item savestate
  done
}

# Send the ACPI power button signal to a VM, takes a list of names or GUIDs, for example `$ vbox-acpi-stop server`
vbox-stop-acpi () {
  for item in "$@"
  do
    VBoxManage controlvm $item acpipowerbutton
  done
}

# Power off a VM without saving and cleaning up, takes a list of names or GUIDs, for example `$ vbox-hard-stop server`
vbox-stop-hard () {
  for item in "$@"
  do
    VBoxManage controlvm $item poweroff
  done

}
```

Using the above, you can start three virtual machines in headless mode in one line:
```
$ vbox-start server client minion
```

Note that there will be a delay between the machine starting and the operating system booting to being fully functional to handle your requests.  

# Set up Sumaform on the host machine

[Sumaform](https://github.com/uyuni-project/sumaform) is a collection of [Terraform](https://www.terraform.io/) configurations and scripts tailored for Uyuni and SUSE Manager.  
On the host machine, download Terraform from Homebrew:
```
$ brew fetch terraform@0.12
```

Homebrew ships Terraform with extended functionality disabled, so we need to edit the formula definition before installing it.
```
$ brew edit terraform@0.12
```

Find the env definition for `CGO_ENABLED`, turn it on, and then save and close the file.
```
ENV["CGO_ENABLED"] = "1"
```

Add to your `.bashrc` or similar:
```
export GODEBUG=netdns=cgo
```

This turns on the [cgo resolver](https://golang.org/pkg/net/#hdr-Name_Resolution) which will allow Terraform to correctly resolve your VM's name.  

Source your rc or relaunch your terminal session to ensure the environment is correct.  

Build Terraform from source and link it to your path. Linking needs to be forced because it isn't the latest version of the package, but it's the one that's currently supported for our purposes.
```
$ brew install -s terraform@0.12
$ brew link terraform@0.12 --force
```

## Configuring Sumaform

In a location of your choice, clone Sumaform:
```
$ git clone git@github.com:uyuni-project/sumaform.git
```

Next, we're going to configure Sumaform to use the SSH connection we used earlier. For more examples and detailed explanations, see [the SSH backend guide](https://github.com/uyuni-project/sumaform/blob/master/backend_modules/ssh/README.md).
```
$ cd sumaform
$ cp main.tf.ssh.example main.tf
$ cd modules
$ ln -sfn ../backend_modules/ssh backend
```

Editing `main.tf` in an editor of your choice, fill in your SCC credentials in `cc_username` and `cc_password` in the base module.  
If you only plan to use a fixed set of machines, you can fill in `images` in the base module to save space as well, for example `images = ["opensuse152o"]`

Configure the `server` module as below:
```
module "server" {
  source = "./modules/server"
  base_configuration = module.base.configuration

  name = "server"
  image = "opensuse152o"
  product_version = "uyuni-master"

  provider_settings = {
    host = "server.tf.local"
    port = "22"
    user = "root"
    password = <YOUR_PASSWORD>
  }
}
```

Update, add and/or remove client and minion definitions as needed, depending on how many VMs you configured.  
Module definitions for clients and minions need to be updated with image configuration, provider settings etc in the same manner as shown above for the server.  

It is crucial that the source property is configured correspondingly to what you expect the machine to do:  
- for a server: `source = "./modules/server"`
- for a client: `source = "./modules/client"`
- for a minion: `source = "./modules/minion"`

Once the configuration is set up, run Terraform in the repository root:
```
$ terraform init
```

For any errors, the Sumaform repository has [a thorough troubleshooting guide](https://github.com/uyuni-project/sumaform/blob/master/TROUBLESHOOTING.md).  

If init was successful, ensure all the required virtual machines are running, then apply the changes. Before doing so, make sure you have made a recent snapshot of your VMs.  

For debugging purposes it may be handy to store the output [along with any errors](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Pipelines) in a file as well.  
```
$ terraform apply |& tee /tmp/terraform_apply.log
```

# Next steps

After successfully terraforming, your system should now be ready for development.  
Opening `server.tf.local` in your browser, you should see the product login page.  
You can see [the Java development guide](https://github.com/uyuni-project/uyuni/wiki/Java-Development-Environment) for instructions on how to test and deploy changes.