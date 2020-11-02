**NB!** This guide is **work in progress**, do not try to follow it unless you like broken setups.

***


The general architecture for developing Uyuni on macOS consists of an Uyuni server in a virtual machine that's controlled by Terraform on the host. The rest of the tooling is set up natively.  

A fully native development environment on macOS is not possible as of this writing.  
Remaining known showstoppers are:  
 - [libvirt #75: no functional network driver on macOS](https://gitlab.com/libvirt/libvirt/-/issues/75)

As a possible future alternative, nested virtualization is currently blocked by the following tickets:  
 - [VirtualBox #19245: nested virtualization greyed out](https://www.virtualbox.org/ticket/19245)

The below setup has been tested on macOS Catalina (10.15).  
The target audience is technical users who are broadly familiar with virtual machines, and are comfortable with editing files on a command line.  

# Hardware requirements

Hardware requirements largely depend on how many machines you want to use in your development setup. For a detailed overview, see [SUSE Manager Hardware Requirements](https://documentation.suse.com/external-tree/en-us/suma/4.1/suse-manager/installation/hardware-requirements.html).  
The recommended minimal values are:  
- for a server: at least 2 processor cores, 4GB memory
- for a client and a minion: at least 1 processor core, 1GB memory

The default configuration uses three machines: one server, one client and one minion.

# Tooling & system configuration

From the setup side, Xcode command line tools and [Homebrew](https://brew.sh/) are used for tooling dependencies, while [VirtualBox](https://www.virtualbox.org/) is used for virtualization. Alternative setups are also possible, but are not addressed in this guide.

- Install Xcode command line tools
    - Open a terminal and run `$ xcode-select --install`. If the service times out, you can also download the tools from [the Apple Developer portal](https://developer.apple.com/download/more/?name=for%20Xcode).
    - Once done, run `$ sudo xcodebuild -license` to accept the license agreement neither one of us read.
- Install VirtualBox
    - [Download VirtualBox](https://www.virtualbox.org/wiki/Downloads) and run the installer
        - Since Oracle hasn't signed the binaries with an Apple Developer account, you'll need to run the installer twice, first time to failure, then open System Preferences → Security & Privacy → General → Open Anyway, and then run the installer again
    - Give VirtualBox escalated security permissions
        - System Preferences → Security & Privacy → Accessibility → Add and enable VirtualBox
        - System Preferences → Security & Privacy → Input Monitoring → Add and enable VirtualBox
        - System Preferences → Security & Privacy → Full Disk Access → Add and enable VirtualBox
- Download and install [the VirtualBox Extension Pack](https://www.virtualbox.org/wiki/Downloads)
- Download and install [Homebrew](https://brew.sh/)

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
    - Network → Adapter 1 → Attached to: NAT
    - Network → Adapter 2 → Attached to: Bridged Adapter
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
- Once the installation finishes and the system reboots, choose Boot from Hard Disk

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

Go to Security and Users → Firewall → Zones → Public (this is the default zone). You can use arrow keys, enter and tab to navigate between sections and menus in addition to F-key shortcuts outlined at the bottom of the layout.  
From the list of services on the left, add to the allowed list on the right:

- SSH (port 22)
- DNS (port 53)
- mDNS (port 5353)

Choose Accept to save your changes and quit YaST.  
If you want to use different ports for services, you can switch to the Ports tab and manually open ports as needed.  

## Give the VM a fully qualified domain name (FQDN)

> **//TODO:** Add a description of why this is necessary  

**In the VM**, set the system's hostname:
```sh
$ sudo sysctl kernel.hostname=server
$ echo "server" | sudo tee /etc/hostname
$ echo  ".tf.local" | sudo tee -a /etc/mdns.allow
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
```
host-name=server
domain-name=tf.local 
browse-domains=local, tf.local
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

Enable Avahi and start it up:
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

Before proceeding further, check whether you can ping your VM from your host system:
- **in the VM**, note down its IP address: `$ ip address`
  - The VM will have a number of adapters, note down the IP that's in your local network, usually starting with 192.168.x.x.
- **on the host**, open a terminal, and run `$ ping <VM's IP address>`

If you can not ping the VM, check that networking is configured as shown above, especially that the network is attached to the Bridged Adapter.  

### Limit SSH access with a key

This will allow us to turn off other auth modes and only enable access based on this key.

- **On the host**, confirm that you can SSH into the VM with the root user (not your regular user): `$ ssh root@<VM IP address>`  
    - If the above doesn't work, make sure networking is set up correctly and port 22 is open, for example via [nmap](https://superuser.com/q/863954/162197):
        ```
        $ brew install nmap
        $ nmap -p 22 <VM's IP address>
        ```
- If successful, be sure to exit the SSH session: `$ exit`
- If you don't have a personal SSH key, follow [this guide](https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) to create one **on the host**.  
- **From the host**, copy your SSH key to the root user of the VM: `$ ssh-copy-id root@<VM's IP address>`
- To confirm everything works as expected, SSH into the machine again **from the host**, this time you shouldn't be prompted for a password: `$ ssh root@<VM IP address>`

**In the VM**, edit the SSH daemon config with your editor of choice, for example
```
$ sudo vim /etc/ssh/sshd_config
```

Find, uncomment, and set the following configuration options as below:
```
PermitRootLogin yes
ChallengeResponseAuthentication no
PasswordAuthentication no
UsePAM yes
```

This will allow us to log in as root with our key while disallowing logging in with a password.  

To use key based auth without manually entering the password, we can [use PAM](https://en.opensuse.org/SDB:OpenSSH_agent). **In the VM**, edit

```
$ sudo vim /etc/pam.d/sshd
```

Find and configure as below:
```
 auth     sufficient     pam_ssh.so
 session  sufficient     pam_ssh.so
```

Additionally, **in the VM**, confirm you're logged in as root, then generate an SSH key for the machine. Default location and any password of your choice suffice.

```
$ whoami
root
$ ssh-keygen
```

Once done, append the public key to the authorized keys list. This will come handy later when you have a number of cloned machines and they need to connect to one another.  

```
$ cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
```

Also add the key to the ssh-agent:
```
$ whoami
root
$ eval `ssh-agent -s`
$ ssh-add ~/.ssh/id_rsa
```

Once done, restart the daemon:
```
$ sudo systemctl restart sshd
```

For sanity, this is a good moment to check you can still SSH into your VM from the host machine as before.  
Also, a friendly reminder to take snapshots of your VM state.

## Make the VM a salt minion  

[Salt](https://github.com/saltstack/salt) will allow the host machine to configure our virtual machine further over the SSH setup we've previously configured.  
In the VM:  
```
$ sudo zypper install salt-minion
```

# Multiple virtual machines

In case you want a setup with more than one machine on it, for example including a client and a minion, this is a good point to do so.  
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

Since the cloned machine has unique network interfaces, your network settings won't find the devices. This can be checked by running `ip link` and confirming the interfaces are marked as down.  

To fix the issue, open YaST

```
$ sudo yast
```

Navigate to System → Network Settings. Under Overview, both ethernet controllers should have no IP address:

```
Name                                 │ IP Address     │ Device
82540EM Gigavbit Ethernet Controller │ Not configured │ eth3
82540EM Gigavbit Ethernet Controller │ Not configured │ eth2
```

For both controllers, highlight them in the list, then choose Edit.  
Under General → Device Activation, choose At Boot Time.  
Under Address, choose Dynamic Address.  
To save your changes, choose Next, which will return you to the overview view.  

After configuring both controllers, choose OK in the overview view to save your changes and exit. Quit YaST, and confirm the network interfaces are now up:  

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

VirtualBox comes with [handy command line tools](https://www.virtualbox.org/manual/ch08.html), but the docs are a fairly long read.  
The following functions in your `.bashrc` or similar should cover most everyday needs. Note that the command to stop virtual machines relies on energy settings being correctly configured in previous steps.  

```sh
# List running VMs, will show VM name and GUID
vbox-running () {
  VBoxManage list runningvms
}

# Start VMs by name or GUID, for example `$ vm-start server`
vbox-start () {
  for item in "$@"
  do
    VBoxManage startvm $item --type headless
  done
}

# Save the current state of VMs and then stop by name or GUID, for example `$ vm-stop server`
vbox-stop () {
  for item in "$@"
  do
    VBoxManage controlvm $item acpipowerbutton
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

Configure the `server` module as below:
```
module "server" {
  source = "./modules/server"
  base_configuration = module.base.configuration

  name = "server"
  image = "opensuse152o"
  product_version = "uyuni-master"
  // see modules/suse_manager/variables.tf for possible values

  // connect_to_additional_network = true
  // if you want to use two networks

  provider_settings = {
    host = "server.tf.local"
    port = "22"
    user = "root"
    password = ""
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
