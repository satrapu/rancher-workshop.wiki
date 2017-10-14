This page details how to create an environment inside a running instance of Rancher server.  
An environment uses one or more registered hosts (Docker hosts, aka Rancher agents) to run Docker containers. 
An environment groups stacks, which are composed of services, which are made out of one or more containers.  

*More information can be found [here](http://rancher.com/docs/rancher/v1.6/en/environments/).* 

1. Go to Rancher UI
1. Go to top left menu entry → Manage Environments
1. Click the "Add Environment" button  
<a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/04/image2017-8-20_15-56-20.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/04/image2017-8-20_15-56-20.png" /></a>  
1. Fill in the fields
    1. Name: tgd
    1. Description: Used by Java Tech Group Day #5 Rancher workshop
    1. Environment Template: Cattle
    1. Access Control: use your user account as owner for this new environment

    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/04/image2017-8-20_15-57-17.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/04/image2017-8-20_15-57-17.png" /></a>
1. Click "Create" button to have Rancher create this environment
1. Make the newly created environment the default one by going to environment menu → Set as Default  
<a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/04/image2017-8-20_16-0-40.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/04/image2017-8-20_16-0-40.png" /></a>
1. Switch to the newly created environment by going to environment menu → Switch to this Environment  
<a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/04/image2017-8-20_16-1-33.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/04/image2017-8-20_16-1-33.png" /></a>
1. The newly environment is empty: it hosts no stacks, it has no registered hosts  
<a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/04/image2017-8-20_16-2-19.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/04/image2017-8-20_16-2-19.png" /></a>
1. Optionally, you can delete "Default" Rancher environment, if you no longer use it

