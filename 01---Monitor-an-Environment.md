This page details how to monitor a Rancher environment using Weavescope.  
Monitoring is essential for keeping your environment and its hosts in good shape.  

*More information can be found [here](https://www.weave.works/docs/scope/latest/introducing/)*   

1. Go to Rancher UI
1. Click "Add from Catalog" button
1. Filter catalog items by "weavescope"
1. Click the "View Details" button
1. Leave fields with default values and click "Launch" button
1. Wait for all WeaveScope services to start, then click the "4040" link from Ports field
1. See WeaveScope in action
1. Organize WeaveScope data by Containers displayed as table
1. Click the containers running DokuWiki
1. Click the "Exec shell" link
1. Inside the console, type "top" command and take a peek inside this container processes
1. Close the console when you're done
1. Organize WeaveScope data by Hosts displayed as table
1. Click the row displaying ra2 host to open an overview of this host