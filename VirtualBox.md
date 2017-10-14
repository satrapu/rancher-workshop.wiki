This page details how to run Rancher server and 2 agents on VMs created via Oracle VirtualBox.  

## Prerequisites
* Install VirtualBox, if you haven't done so already.  
    *In case your host is running Windows 10 Pro + Hyper-V, please remove this hypervisor before running any VirtualBox VMs!* 
* Have the ability of accessing a machine using SSH
  * On Windows, you can use Git Bash, which is included in [Git for Windows](https://git-scm.com/download/win)
## VirtualBox Virtual Machines
<table>
   <thead>
    <tr>
     <th>#</th>
     <th>VM Name</th>
     <th>Role</th>
     <th>OS</th>
     <th>CPU Cores</th>
     <th>RAM (MB)</th>
     <th>Disk (GB)</th>
     <th>Comments</th>
    </tr>
   </thead>
   <tbody>
      <tr>
       <td>1</td>
       <td>rs</td>
       <td>Rancher server</td>
       <td rowspan="3">CoreOS</td>
       <td rowspan="3">2</td>
       <td>1024</td>
       <td>10</td>
       <td rowspan="3">
         <ul>
           <li>VirtualBox → VM Settings → Network → Adapter 1: NAT</li>
           <li>VirtualBox → VM Settings → Network → Adapter 2: Bridged Adapter</li>
          </ul>
        </td>
      </tr>
      <tr>
       <td>2</td>
       <td>ra1</td>
       <td>Rancher agent</td>
       <td>2048</td>
       <td>20</td>
      </tr>
      <tr>
       <td>3</td>
       <td>ra2</td>
       <td>Rancher agent</td>
       <td>2048</td>
       <td>20</td>
      </tr>
   </tbody>
</table

Hard disk file type: VDI (VirtualBox Disk Image)  
Storage on physical hard disk: Dynamically allocated  

## VirtualBox VM Installation Steps
*In case your host is running Windows 10 Pro + Hyper-V, please remove this hypervisor before running any VirtualBox VMs!*  
1. Specify name and operating system
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/01/image2017-8-19_22-23-22.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/01/image2017-8-19_22-23-22.png" /></a>
1. Specify file location
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/01/image2017-8-19_22-24-55.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/01/image2017-8-19_22-24-55.png" /></a>
1. Specify amount of RAM
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/01/image2017-8-19_22-27-36.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/01/image2017-8-19_22-27-36.png" /></a>
1. Specify number of CPU cores
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/01/image2017-8-19_22-29-20.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/01/image2017-8-19_22-29-20.png" /></a>
1. Enable network adapter: NAT
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/01/image2017-8-19_22-26-18.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/01/image2017-8-19_22-26-18.png" /></a>
1. Enable network adapter: Bridged Adapter
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/01/image2017-8-19_22-25-37.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/01/image2017-8-19_22-25-37.png" /></a>
1. Mount CoreOS ISO
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/01/image2017-8-19_22-30-6.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/01/image2017-8-19_22-30-6.png" /></a>
1. Start VM
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/01/image2017-8-19_22-30-38.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/01/image2017-8-19_22-30-38.png" /></a>

## CoreOS Installation Steps
CoreOS is a OS which was built specifically for hosting Docker containers; it not officially supported by Rancher server.

* CoreOS Home: https://coreos.com/
* CoreOS Official Documentation: https://coreos.com/os/docs/latest
* CoreOS Quick Guide (Unoffical): www.liberidu.com/blog/2015/04/11/basic-newbie-install-coreos-on-virtualbox-getting-started-with-docker/

*Follow the steps below when creating one VM for hosting Rancher server and another one for hosting one Rancher agent, then, for each additional agent, just clone the VM hosting the first agent!*  

1. Start VM from VirtualBox GUI
1. Generate password inside cloud-config.yml file
    ````bash
    sudo openssl passwd -1 > cloud-config-file
    ````
1. Edit cloud-config.yml file
   ```bash
   vi cloud-config.yml
   ````
1. Cloud-config.yml contents
    ````javascript
    #cloud-config
      
    users:
    - name: rancher
      passwd: <PASSWORD_HASH>
      groups:
      - sudo
      - docker
   ````
1. Install CoreOS
   ````bash
   sudo coreos-install -d /dev/sda -C stable -c cloud-config.yml
   ````
1. Shutdown machine
   ````bash
   sudo shutdown -h now
   ````
1. Unmount CoreOS ISO from VirtualBox GUI
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/01/image2017-8-19_22-52-25.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/01/image2017-8-19_22-52-25.png" /></a>
1. Start VM from VirtualBox GUI
1. Login using rancher/rancher (or the credentials you have previously set)
1. Display VM IP v4 Address (something like 192.168....)
   ````bash
   ip addr | less
   ````
1. Optionally, change the hostname accordingly
   ````bash
   sudo vi /etc/hostname
     
   # add the new hostname, e.g. rs for Rancher server host or ra1 for Rancher agent #1 host
     
   sudo reboot
   ````