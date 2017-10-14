This page details how to monitor a Rancher environment using Weavescope.  
Monitoring is essential for keeping your environment and its hosts in good shape.  

*More information can be found [here](https://www.weave.works/docs/scope/latest/introducing/)*.   

1. Go to Rancher UI
1. Click "Add from Catalog" button
  <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/01/image2017-8-20_18-49-34.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/01/image2017-8-20_18-49-34.png" /></a>
1. Filter catalog items by "weavescope"
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/01/image2017-8-20_18-55-46.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/01/image2017-8-20_18-55-46.png" /></a>
1. Click the "View Details" button
1. Leave fields with default values and click "Launch" button
  <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/01/image2017-8-20_18-56-41.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/01/image2017-8-20_18-56-41.png" /></a>
1. Wait for all WeaveScope services to start, then click the "4040" link from Ports field
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/01/image2017-8-20_18-58-49.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/01/image2017-8-20_18-58-49.png" /></a>
1. See WeaveScope in action
  <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/01/image2017-8-20_18-59-13.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/01/image2017-8-20_18-59-13.png" /></a>
1. Organize WeaveScope data by Containers displayed as table
  <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/01/image2017-8-20_19-1-44.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/01/image2017-8-20_19-1-44.png" /></a>
1. Click the containers running DokuWiki
1. Click the "Exec shell" link
  <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/01/image2017-8-20_19-2-16.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/01/image2017-8-20_19-2-16.png" /></a>
1. Inside the console, type "top" command and take a peek inside this container processes
  <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/01/image2017-8-20_19-3-42.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/01/image2017-8-20_19-3-42.png" /></a>
1. Close the console when you're done
1. Organize WeaveScope data by Hosts displayed as table
  <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/01/image2017-8-20_19-8-38.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/01/image2017-8-20_19-8-38.png" /></a>
1. Click the row displaying ra2 host to open an overview of this host
  <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/01/image2017-8-20_19-9-36.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/01/image2017-8-20_19-9-36.png" /></a>