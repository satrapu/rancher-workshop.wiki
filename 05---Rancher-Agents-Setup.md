This page details how to register several hosts (aka Rancher agents) to a running instance of Rancher server.  
A Rancher agent is a Docker host which runs one or more containers.  

*More information can be found [here](http://rancher.com/docs/rancher/v1.6/en/hosts/).*  

1. Go to Rancher UI
1. Select "tgd" environment, if it's not already the selected one
1. Go to menu → Infrastructure → Hosts → click "Add Host" button
<a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/05/image2017-8-20_16-9-50.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/05/image2017-8-20_16-9-50.png" /></a>
1. Copy the above selected text
1. Connect to the VM to host Rancher agent #1 using ssh   
    ````bash
    docker-machine ssh ra1
    ````
1. Paste and run the previously copied command
    ````bash
    ## The command looks something like this:
    # sudo docker run --rm --privileged -v /var/run/docker.sock:/var/run/docker.sock -v /var/lib/rancher:/var/lib    /rancher rancher/agent:v1.2.5 http://192.168.99.100:8080/v1/scripts/E16CD86C33A1E2399AA1:1483142400000:uMn9PmfeLyOZLJQckI3uLnQ0s
   ````
    *The above command will create a Docker container named __rancher-agent__.*
1. Connect to the VM to host Rancher agent #2 using ssh
    ````bash
    docker-machine ssh ra2
    ````
1. Paste and run the previously copied command
    ````bash
    ## The command looks something like this:
    # sudo docker run --rm --privileged -v /var/run/docker.sock:/var/run/docker.sock -v /var/lib/rancher:/var/lib/rancher rancher/agent:v1.2.5 http://192.168.99.100:8080/v1/scripts/E16CD86C33A1E2399AA1:1483142400000:uMn9PmfeLyOZLJQckI3uLnQ0s
    ````
1. Go to Rancher UI
1. Go to menu → Infrastructure → Hosts and you should see 2 hosts: ra1 and ra2, registered to "tgd" environment
<a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/05/image2017-8-20_16-13-47.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/05/image2017-8-20_16-13-47.png" /></a>