This page show the different ways one can use for creating hosts used for running Rancher server and agents. 
 
*This workshop will make use of VMs created using Docker Machine.*  

* [[Docker Machine|Docker Machine]]
* [[VirtualBox|VirtualBox]]

Docker Engine supports [plenty of platforms](https://docs.docker.com/engine/installation/#supported-platforms), but there are some operating systems built having in mind the specific purpose of acting as Docker container hosts.
Here are some of them:
* [boot2docker](http://boot2docker.io/)
  * Currently, unable to use Rancher secrets, see more [here](https://github.com/rancher/rancher/issues/7707#issuecomment-277841482)
* [CoreOS](https://coreos.com/os/docs/latest)
* [RancherOS](http://rancher.com/rancher-os) **- to be used during this workshop!**
* Others

There are also other ways of creating Docker hosts to be used by Rancher server and its agents:
* Plain-old VMs + Docker classic installation (https://docs.docker.com/engine/installation/)
* 10 acre ranch for macOS (https://github.com/rancher/10acre-ranch#docker-machine-on-macos)
  * Based on Docker Machine for Mac
  * Supports xhyve (a macOS native hypervisor) only
  * Not very difficult to add support for other docker-machine drivers - just check https://github.com/rancher/10acre-ranch/blob/master/bin/mac-ranch
* Vagrant box with pre-installed Docker
   * https://github.com/phusion/open-vagrant-boxes  
   * Others
* Others