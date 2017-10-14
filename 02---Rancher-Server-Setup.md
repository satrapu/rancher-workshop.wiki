This page details how to start an instance of a Rancher server.  

*More information can be found [here](http://rancher.com/docs/rancher/v1.6/en/installing-rancher/installing-server/#single-container).*  

1. Connect to the VM to host Rancher server using ssh
    ````bash
    docker-machine ssh rs
    ````
1. Start Rancher server Docker container
    ````bash
    sudo docker run -d --name rs -p 8080:8080 --restart=unless-stopped rancher/server:v1.6.7
    ````
1. Monitor Rancher server logs
    ````bash
    docker logs -f rs
    ````
1. Go to Rancher UI: http://<RANCHER_SERVER_HOST_IP_ADDRESS>:8080  
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/02/image2017-8-20_15-3-9.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/02/image2017-8-20_15-3-9.png" /></a>