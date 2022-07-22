To test Saltboot (aka Retail) end-to-end workflow, following these steps and/or checks:

1. [Set up private network](#1) 
2. [Preparing image building host](#2)
3. [Preparing for image building](#3)
4. [Transferring image to the Branch server](#4)
5. [Preparing branch server for deployment](#5)
6. [Preparing Uyuni for deployment - System groups](#6)
7. [Configuring System group with Saltboot formula](#7)
8. [Individual Terminal installation (no pre-populated details)](#8)
9. [Troubleshooting](#9)

----------------------------------

### 1. Set up private network <a name="1"></a>
The actual steps how to create private network are not subject of this document, but for the purpose of describing the retail process please make sure you have the private network that will be used by the Branch Server and all the terminals.

**Important:**
Please use similar convention when creating private network as when creating automated test environment, by adding your initials as prefix for the network name. 

### 2. Preparing image building host <a name="2"></a>
* to prepare for bootstrapping, create an **activation key** for which you select "**OS Image Build Host**" as Add-On System Types
* bootstrap a minion, which will be used as image building host 
* When building SLE12 based images, install package <code>kiwi-desc-saltboot</code>, SLE15 based images do not require any extra steps
* **Important**: make sure you **apply highstate** to complete the configuration of the image build host.

### 3. Preparing for image building <a name="3"></a>
_(Make sure you have **applied highstate** to complete the configuration of the image build host.)_

Image building is done from to SUMA > Images
* Step 0: Create an activation key for the images with **Development tools** child channel included
* Step 1: Images > Profile. When creating new profile, point it to one of the images from: <code>https://github.com/SUSE/manager-build-profiles/tree/master/OSImage</code>
  * SLE12 based images
    * POS_Image-JeOS6 -> https://github.com/SUSE/manager-build-profiles#master:OSImage/POS_Image-JeOS6
    * POS_Image-Graphical6 -> https://github.com/SUSE/manager-build-profiles#master:OSImage/POS_Image-Graphical6
  * SLE15 based images
    * POS_Image-JeOS7 -> https://github.com/SUSE/manager-build-profiles#master:OSImage/POS_Image-JeOS7
    * POS_Image-Graphical7 -> https://github.com/SUSE/manager-build-profiles#master:OSImage/POS_Image-Graphical7
* Step 2: Images > Build: select profile and your minion (build host), then click Build
* Step 3: You'll be automatically moved to Images > Images, where image building can be monitored (progress). ** Note:** it will take time, 10 minutes on average.

There are two workarounds in case of problems with suma server machine host resolution during the build of the image:
* Include package <code>nss-mdns</code> to the kiwi image
* Adding server FQDN to <code>/etc/hosts</code> on image build machine

Image build host automatically stores the image on the SUMA serevr in this location:
<code><suma-server>/srv/www/os-images/<organization_id></code>

### 4. Transferring image to the Branch server <a name="4"></a>
_(**Important**: Do this after the branch server has been configured, as described in [Chapter 5](#5))_

Transfer the image from SUMA server to the branch server using the command: 

  <code>salt _branch-server_ state.apply image-sync</code>

On the branch server the image details will be stored in <code> /srv/saltboot</code>.

### 5. Preparing branch server for deployment <a name="5"></a>
1. Bootstrap the minion, then install Salt proxy on it.
2. **Configure** Salt proxy on the minion. - run <code>configure-proxy.sh</code>
3. **Connect the branch server / proxy to the private network.**
4. Configure the proxy with the following formulas: **Dhcpd, Tftpd** and **Bind.** (At this stage the image can be transferred from the SUMA server to the branch server, as described in [Chapter 4.](#4))
5. Add **PXE** and **Branch network** formulas too.
  * <code> zypper in bind-formula </code>
  * <code> zypper in dhcpd-formula </code>
  * <code> zypper in tftpd-formula </code>
  * <code> zypper in pxe-formula </code>
  * <code> zypper in branch-network-formula </code>

(_Instead of installing all formulas individually, you can also run_ <code>zypper in -t pattern suma_retail</code> or <code>zypper in -t pattern uyuni_retail</code>)

**IMPORTANT**:
Some values to pay attemtion to:
* dhcpd -- boot/pxelinux.0
* bind -- check Forwarders box (this is needed for resolving outside of branch network)
* bind -- add a global option to set `empty-zones-enable` to `no` (this is needed for reverse resolution on the terminals)
* bind -- use a different domain for branch network as for real network
* pxe -- /srv/saltboot
* tftpd -- /srv/saltboot (TFTP base directory) and saltboot (run TFTP under user)
* saltboot (see Chapter 7 for installation) -- e.g. POS_Image_JeOS7 (NOT the name of the image you created)


### 6. Preparing system groups<a name="6"></a>
There are 2 mandatory system groups:
* one system group for terminal type. In case of VMs on x86_64 test server, this group is called: **HWTYPE:Intel-Genuine**
* one system group for the branch (use the same name as defined in formula Pxe > Branch Id) and move branch server to this group

### 7. Configuring System group with Saltboot formula <a name="7"></a>
* System group corresponding to terminal type must have Saltboot formula configured. 
  * <code> zypper in saltboot-formula </code>

### 8. Individual Terminal installation (no pre-populated details) <a name="8"></a>

Create the new VM which uses PXE booting and runs on the private network. _**For the purpose of testing**_ this VM's XML file will be manually manipulated to ensure that libvirt picks up the right information regarding the system group of this terminal. 

(**IMPORTANT**: The final solution must allow this assigning to happen automatically and therefore part of these instructions will be removed once they become irrelevant.)

Before making any changes to the VM's (future terminal's) XML, make sure to destroy and undefine it.

##### 8.1 Terminal XML modification

The following snippets must be present in the dumped XML file:

```
<sysinfo type='smbios'>
  <system>
    <entry name='manufacturer'>Intel</entry>
    <entry name='product'>Genuine</entry>
  </system>
</sysinfo>
<os>
  (...)
  <bootmenu enable='yes'/>
  <smbios mode='sysinfo'/>
</os>
<disk type='file' device='disk'>
  (...)
  <boot order='2'/>
</disk>
<interface type='network'>
  (...)
  <boot order='1'/>
</interface>
```

Explanations:
- _&lt;sysinfo type='smbios'&gt;_ section refers to the system group created before, _HWTYPE:Intel-Genuine_ 
- _&lt;smbios mode='sysinfo'&gt;_ refers to the _&lt;sysinfo&gt;_ section above
- _&lt;boot order='...'&gt;_ statements ensure that PXE has priority over hard disk

##### 8.2 PXE boot

Restart terminal bootstrapping with this amended XML. Some distinctive stages that can be monitored are:
- the terminal receives a fingerprint
- the Salt key appears on SUMA server
- **make sure you accept the key for this terminal in the SUMA, so the image downloading can start**
- SUMA will show this terminal in the list of systems (the name of the terminal will start with the branch name)
- the terminal is assigned to the relevant system groups
- the image downloads
- the terminal is installed from the downloaded image
- the new system is booted

Once the terminal is installed and booted, it will prompt for username and password.

### 9. Troubleshooting<a name="9"></a>
Here is a list of known issues when deploying images and bootstrapping terminals:
1. DHCP can be dangerous! Before you configure the `dhcpd` formula, make sure that the network card for private (branch) network is configured, and that you use that card in the formula.

2. By default, the JeOS6 image has no virtio disk driver.
   * If you use the Kiwi profile provided by the test suite (*), this driver is added.
   * If you use the standard profiles, declare a SATA disk and access it via `/dev/sda`

3. By default, no images have `root` user.
   * If you use the Kiwi profile provided by the test suite (*), the root user is created for you.
   * If you use the standard profiles, use Salt to create the users:<br/>
   <code>$ salt $terminal_name user.add $username</code><br/>
   <code>$ salt $terminal_name shadow.gen_password $password</code><br />
   <code>$ salt $terminal_name shadow.set_password $username $encrypted_password</code>

(*) at https://github.com/uyuni-project/uyuni/tree/master/testsuite/features/profiles/Kiwi/POS_Image-JeOS6.

4. For issues with fstab, check that there is no Saltboot formula configured for both TERMINALS and HWType Group (this happened when I used yaml file to set up the branch server).

5. Have you made **any** changes on the branch server? If yes, then **Apply Highstate**.