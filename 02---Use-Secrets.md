This page details how to provide secrets to a container.  
Passing sensitive data (e.g. credentials, certificates, etc.) to containers should be done in a secured manner and Rancher offers support for this kind of activity.  

*More information can be found [here](http://rancher.com/docs/rancher/v1.6/en/cattle/secrets/).*  

1. Go to Rancher UI
1. Go to menu → Stacks → User
1. Click "Add from catalog"
   ![](https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/02/image2017-8-20_19-50-23.png)
1. Filter catalog items by "rancher secrets"
   ![](https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/02/image2017-8-20_19-51-0.png)
1. Click the "View Details" button
1. Leave all fields set to default values and click "Launch" button
    ![](https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/02/image2017-8-20_19-57-0.png)
1. Go to menu → Infrastructure → Secrets
   ![](https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/02/image2017-8-20_19-57-52.png)
1. Click "Add Secret" button
1. Fill in the fields accordingly
   1. Name: tgd5
   1. Description: Java Tech Group #5 Secret
   1. Secret Value: rancher-workshop
       ![](https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/02/image2017-8-20_19-58-50.png)
1. Click "Save" button and you should see the newly added secret
   ![](https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/02/image2017-8-20_20-0-31.png)
1. Go to menu → Infrastructure → Containers
   ![](https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/02/image2017-8-20_19-27-49.png)
1. Click the top left "Add Container" button
1. Fill in the fields in order to start a container based on the alpine Docker image
   1. Name: alpine
   1. Description: My first adhoc container running on Rancher!
   1. Image: alpine
   1. Command tab → Command: tail -f /dev/null
      1. This will force the container to remain in running state after start-up so that one may execute shell commands,   view container logs or interact with it in other any way
   1. Secrets tab → Add Secret: choose tgd5 and optionally can set an alias, via As Name field  
    *If the "As Name" field was not set, the secret will be available at path: /run/secrets/tgd5.*  
    *If the "As Name" field was set to "my_secret", the secret value will be available at path: /run/secrets/my_secret.*  
       ![](https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/02/image2017-8-20_20-3-15.png)
1. Click the "Create" button
1. Once the container is running, go to container top right menu and select "Execute Shell"
   ![](https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/02/image2017-8-20_20-4-58.png)
1. Inside the console, type "cat /run/secrets/my_secret" to print the secret value
   ![](https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/02/image2017-8-20_20-5-54.png)