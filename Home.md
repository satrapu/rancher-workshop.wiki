The purpose of this workshop is to provide a __basic__ understanding of [Rancher](http://rancher.com/rancher/) v1.x.  

*All commands found inside this workshop were executed inside a Git Bash terminal, running on a Windows 10 Pro machine with Docker for Windows and VirtualBox.*

## Table of Contents
- [What Is Rancher?](#what-is)  
- [Feature List](#feature-list) 
  - [Common](#common)
  - [Enterprise](#enterprise)
- [Why Should I Use Rancher?](#why-rancher)
- [Alternatives](#alternatives)
- [Resources](#resources)

## <a name="what-is">What Is Rancher?</a>
* [Rancher](http://rancher.com/rancher/) is a container management platform
* Supports different orchestration engines
  * Cattle
    * Delegates the actual work to Rancher Compose (= multi-host aware Docker Compose)
  * Docker Swarm
  * Kubernetes 
  * Mesos
  * Windows (experimental support)
* Able to schedule workload on a series of heterogeneous hosts grouped into environments
  * On-premises machines: physical & virtual (OOTB support for vSphere)
  * Cloud provided virtual machines (Amazon, Azure, Google Cloud, etc.)
  * Can use custom Docker Machine driver
* Groups containers into hierarchies
  * Rancher Server
    * Environment [1, N] 
      * Stack [0, N]
        * Service [0, N]
          * Container [1, N]
        * Stand-alone container [0, N]

## <a name="feature-list">Feature List</a>
### <a name="common">Common</a>
* Scalable, with almost no limits, but the cloud’s (and your wallet)
* Offers better hardware utilization
    * Dedicated VM vs Docker host
* Schedule workload via labels
  * Fat to skinny hosts, they are all welcomed!
* Container colocation via sidekick services
* OOTB support for load balancing
* Catalogs (= parameterized Docker Compose)
  * OOTB catalogs
  * Custom catalogs
* Rancher CLI
* Web API
* Webhooks
  * Respond to outside world events

### <a name="enterprise">Enterprise</a>
* Security
  * Audit
  * Access control
    * LDAP, GitHub, etc.
  * Secrets (experimental) 
* High Availability
* Supports different operating systems (with different level of feature coverage)
  * General purpose modern Linux distributions
    * [RHEL](https://www.redhat.com/en/technologies/linux-platforms/enterprise-linux)/[CentOS](https://www.centos.org/)
    * [Ubuntu](https://www.ubuntu.com/)
    * etc.
  * Container hosting specialized OS
    * [Boot2docker](http://boot2docker.io/)
      * Secrets not supported – see more [here](https://github.com/rancher/rancher/issues/7707#issuecomment-277841482)
    * [CoreOS](https://coreos.com/)
    * [RancherOS](http://rancher.com/rancher-os/)
* UI
  * Intuitive & easy to use
  * Homogeneous
  * Eye candy

And many other features!

## <a name="why-rancher">Why Should I Use Rancher?</a>
* Impressive feature list
* Built having in mind the enterprise
  * Documentation, HA, scalability, security, support, etc.
* Allows better & easier project resource management 
  * Do you know EXACTLY what VMs are you still using on your project?
* Flexible container orchestration via its multiple supported engines
  * One server, multiple environments: Cattle, k8s, etc.
* Perfectly complements Jenkins or any other CI server
  * Jenkins is an automation platform, not built for running complex container setup
* Paradigm switch: request service instead of hardware 
  * Run my app vs. gimme some VMs so I may run my app
* Catalogs
  * Opens the door for non-technical persons
* Plenty of things to quickly make you productive
  * Blog, documentation, videos, etc.

## <a name="alternatives">Alternatives</a>
* [Panamax](http://panamax.io/)
* [Portworx](https://portworx.com/)
* [Portainer](https://portainer.io/)
* [Shipyard](https://shipyard-project.com/)
* Others

## <a name="resources">Resources</a>
* [Source Code](https://github.com/rancher/rancher/)
* [Releases](https://github.com/rancher/rancher/releases/)
* [Documentation](http://rancher.com/docs/rancher/v1.6/en/)
* [Learning Bundle](http://rancher.com/learn/)
* [Support](http://rancher.com/support/)
* [Blog](http://rancher.com/blog/)
* [Forum](https://forums.rancher.com/)
* [YouTube channel](https://www.youtube.com/channel/UCh5Xtp82q8wjijP8npkVTBA)
* [Playground](https://try.rancher.com/)


