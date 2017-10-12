This page details how to ensure a container is run on a particular host by using labels.  

*More information can be found [here](http://rancher.com/docs/rancher/v1.6/en/cattle/scheduling/).*  

1. Go to Rancher UI
1. Go to menu → Infrastructure → Hosts
1. Edit host ra1 by adding a label: color=blue
1. Edit host ra2 by adding a label: color=red
1. You should see one label on each host
1. Go to menu → Infrastructure → Containers
1. Add container from Docker image alpine and inside Scheduling tab, fill in the fields of a Scheduling Rule
    1. Condition: must
    1. Field: host label
    1. Key: color
    1. Value: yellow
1. You should see an error
1. Delete the container and create a new one, but this time, set the color label to red
1. You should see that the container is running on host ra2, where color=red


