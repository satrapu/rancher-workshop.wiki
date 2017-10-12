The purpose of this workshop is to provide a __basic__ understanding of [Rancher](http://rancher.com/rancher/) v1.x as a container management platform.

* Rancher is a container management platform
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