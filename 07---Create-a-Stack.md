This page details how to create a stack on a running instance of Rancher server.  
A stack groups one or more service, which are composed of one or more containers.  
Usually, one would associate a stack with an application and the stack services with application subsystem (database, back-end, cache, etc.).  

*More information can be found [here](http://rancher.com/docs/rancher/v1.6/en/cattle/stacks/).*  

1. Go to Rancher UI
1. Go to menu → Stacks
  <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/07/image2017-8-20_16-29-58.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/07/image2017-8-20_16-29-58.png" /></a>
1. Click "Browse Catalog" button
1. Take a look all those catalog items ...
1. Search catalog by "DokuWiki"
1. Click the "View Details" button
<a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/07/image2017-8-20_18-42-2.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/07/image2017-8-20_18-42-2.png" /></a>
1. Fill in the fields
   1. Template Version: 2016-06-26a
   1. Name: dokuwiki1
   1. Description: DokuWiki instance #1
   1. Hostname: dw1.example.com
   1. HTTP port: 80  

    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/07/image2017-8-20_18-42-48.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/07/image2017-8-20_18-42-48.png" /></a>
1. Click the "Launch" button
1. See the stack being created and its services being started
<a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/07/image2017-8-20_18-45-25.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/07/image2017-8-20_18-45-25.png" /></a>
1. After all services has been successfully started, click the link "80" from the Ports field
<a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/07/image2017-8-20_18-47-24.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/07/image2017-8-20_18-47-24.png" /></a>
1. Take a look at the running DokuWiki instance
<a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/07/image2017-8-20_18-47-49.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/07/image2017-8-20_18-47-49.png" /></a>