This page details how to ensure a container is run on a particular host by using labels.  

*More information can be found [here](http://rancher.com/docs/rancher/v1.6/en/cattle/scheduling/).*  

1. Go to Rancher UI
1. Go to menu → Infrastructure → Hosts
1. Edit host ra1 by adding a label: color=blue
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/04/image2017-8-23_22-20-16.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/04/image2017-8-23_22-20-16.png" /></a>
1. Edit host ra2 by adding a label: color=red
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/04/image2017-8-23_22-20-38.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/04/image2017-8-23_22-20-38.png" /></a>
1. You should see one label on each host
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/04/image2017-8-23_22-21-16.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/04/image2017-8-23_22-21-16.png" /></a>
1. Go to menu → Infrastructure → Containers
1. Add container from Docker image alpine and inside Scheduling tab, fill in the fields of a Scheduling Rule
    1. Condition: must
    1. Field: host label
    1. Key: color
    1. Value: yellow  

    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/04/image2017-8-23_22-25-38.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/04/image2017-8-23_22-25-38.png" /></a>
1. You should see an error
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/04/image2017-8-23_22-28-27.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/04/image2017-8-23_22-28-27.png" /></a>
1. Delete the container and create a new one, but this time, set the color label to red
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/04/image2017-8-23_22-29-24.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/04/image2017-8-23_22-29-24.png" /></a>
1. You should see that the container is running on host ra2, where color=red
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/04/image2017-8-23_22-30-18.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/04/image2017-8-23_22-30-18.png" /></a>
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/04/image2017-8-23_22-30-4.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/04/image2017-8-23_22-30-4.png" /></a>

