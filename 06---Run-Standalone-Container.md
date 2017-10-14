This page details how to run a container on a running instance of Rancher server, without creating a stack or service.  
Running a standalone container may prove useful for maintenance tasks, where you are running specialized containers.  

*More information can be found [here](http://rancher.com/docs/rancher/v1.6/en/native-docker/).*  

1. Go to Rancher UI
1. Go to menu → Infrastructure → Containers
<a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/06/image2017-8-20_16-14-48.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/06/image2017-8-20_16-14-48.png" /></a>
1. Click the top left "Add Container" button
1. Fill in the fields in order to start a container based on the alpine Docker image
    1. Name: alpine
    1. Description: My first adhoc container running on Rancher!
    1. Image: alpine
    1. Command tab → Command: tail -f /dev/null
        1. This will force the container to remain in running state after start-up so that one may execute shell commands, view container logs or interact with it in any other way  

    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/06/image2017-8-20_16-15-47.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/06/image2017-8-20_16-15-47.png" /></a>
1. Click the bottom button "Create" to have Rancher starting the container
1. Go to container top right menu → Execute Shell
<a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/06/image2017-8-20_16-16-16.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/06/image2017-8-20_16-16-16.png" /></a>
1. Execute "cat /etc/*-release" command in the opened terminal to display the current OS name and version
<a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/06/image2017-8-20_16-16-43.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/06/image2017-8-20_16-16-43.png" /></a>
1. Close the shell by clicking the "Close" button
1. Go to the container top right menu → View Logs
<a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/06/image2017-8-20_16-16-58.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/06/image2017-8-20_16-16-58.png" /></a>
1. This container does not show very interesting log entries
<a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/06/image2017-8-20_16-17-13.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/06/image2017-8-20_16-17-13.png" /></a>
1. Close the log view by clicking the "Close" button
1. Go to container top right menu → View in API
<a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/06/image2017-8-20_16-17-27.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/06/image2017-8-20_16-17-27.png" /></a>
1. API container view
<a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/06/image2017-8-20_16-17-38.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/06/image2017-8-20_16-17-38.png" /></a>
1. Optionally, you can remove this container, if you do not use it anymore; go to container top right menu → Delete
<a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/06/image2017-8-20_16-25-41.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/06/image2017-8-20_16-25-41.png" /></a>

