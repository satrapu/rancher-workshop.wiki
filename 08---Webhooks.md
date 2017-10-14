This page details how to use webhooks in order to have a running instance of Rancher server respond to outside world events.  
A webhook is an endpoint publicly available, so whenever Rancher should take a specific action, notify it by posting a request with no body to a specific endpoint.  

*More information can be found [here](http://rancher.com/docs/rancher/v1.6/en/cattle/webhook-service/).* 

1. Create stack my-stack, as documented here: [[Create and Destroy Stack and Services Using Rancher CLI|Create and Destroy Stack and Services Using Rancher CLI]]
1. Go to Rancher UI
1. Go to menu → API → Webhooks 
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/08/image2017-8-27_23-7-57.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/08/image2017-8-27_23-7-57.png" /></a>
1. Click the "Add Receiver" button
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/08/image2017-8-27_23-5-27.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/08/image2017-8-27_23-5-27.png" /></a>
1. Fill in the fields appropriately, then click the "Create" button
    1. Name: scale-my-stack
    1. Kind: Scale a service
    1. Action: Scale Up
    1. Target Service: alpine-3-5 from stack my-stack
    1. By: 1
    1. Minimum Scale: 1
    1. Maximum Scale: 100  

    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/08/image2017-8-27_23-8-34.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/08/image2017-8-27_23-8-34.png" /></a>
1. See the newly added webhook
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/08/image2017-8-27_23-11-20.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/08/image2017-8-27_23-11-20.png" /></a>
1. Copy the trigger URL
1. Open a terminal and run the following command 3 times
   ```bash
   curl -X POST "http://192.168.99.103:8080/v1-webhooks/endpoint?key=qIgRKbKri2MEUMoKU3hUC5uieK9DWYqbApw9VgGT&projectId=1a7"
   ```
   *Please make sure the URL above is put inside double quotes!*  
1. Go to Rancher UI and you should see that my-stack contains 4 containers (the default one + 3 added by calling the webhook)
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/08/image2017-8-27_23-24-44.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/08/image2017-8-27_23-24-44.png" /></a>