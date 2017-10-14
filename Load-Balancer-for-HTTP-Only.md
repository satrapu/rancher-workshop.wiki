This page details how to setup a load balancer to distribute HTTP requests made against several instances of DokuWiki hosted on a running instance of Rancher server.  

*More information can be found [here](http://rancher.com/docs/rancher/v1.6/en/cattle/adding-load-balancers/).*  

1. Go to Rancher UI
1. Create 2 stacks based on DokuWiki catalog item
    1. The first one was created while performing [[07 - Create a Stack|07 - Create a Stack]]
    1. The second one should only contain minor differences
       <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/a/image2017-8-20_20-11-42.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/a/image2017-8-20_20-11-42.png" /></a>
1. Wait for the second stack to be created and started, then you should see they are running on different hosts
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/a/image2017-8-20_20-13-8.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/a/image2017-8-20_20-13-8.png" /></a>
1. Go to menu → Stacks → User
1. Click "Add Stack" button
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/a/image2017-8-20_20-14-4.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/a/image2017-8-20_20-14-4.png" /></a>
1. Fill in the fields accordingly
    1. Name: load-balancer
    1. Description: Load balancer to be used by all tgd environment services.  
  <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/a/image2017-8-20_20-15-3.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/a/image2017-8-20_20-15-3.png" /></a>
1. Click "Create" button
1. From the stack top right menu, select "Add Load Balancer Service"
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/a/image2017-8-20_20-16-59.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/a/image2017-8-20_20-16-59.png" /></a>
1. Fill in the fields accordingly
   1. Add a Service Rule
       1. Access: Public
       1. Protocol: HTTP
       1. Request Host: leave empty
       1. Port: 80
       1. Path: /
       1. Target: dokuwiki-server from stack dokuwiki1
       1. Port: 80 (this is the container internal port, where its Apache process will listen for any incoming requests)
    1. Add another Service Rule with the same fields, just change Target to dokuwiki-server from stack dokuwiki2
<a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/a/image2017-8-20_20-19-30.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/a/image2017-8-20_20-19-30.png" /></a>
1. Click the "Create" button
1. This will fail, since we have 2 services on a host, trying to use the same port 80
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/a/image2017-8-20_20-24-54.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/a/image2017-8-20_20-24-54.png" /></a>
1. Update both DokuWiki services to use a different HTTP port: 8081, respectively 8082
1. Go to menu → Stacks → User
1. Click the dokuwiki-server link from dokuwiki1 stack
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/a/image2017-8-20_20-26-20.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/a/image2017-8-20_20-26-20.png" /></a>
1. From the service top right menu, click "Upgrade"
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/a/image2017-8-20_20-27-19.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/a/image2017-8-20_20-27-19.png" /></a>
1. Change only one field: Public Host Port to 8081, then click "Upgrade" button
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/a/image2017-8-20_20-28-53.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/a/image2017-8-20_20-28-53.png" /></a>
1. Rancher will stop the container of the existing service and will create another one with the new settings
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/a/image2017-8-20_20-31-49.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/a/image2017-8-20_20-31-49.png" /></a>
1. Click the service top right menu → Finish Upgrade; this will remove the old container
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/a/image2017-8-20_20-32-23.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/a/image2017-8-20_20-32-23.png" /></a>
1. Do the same for dokuwiki-server link from dokuwiki2 stack; set Public Host Port field to 8082
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/a/image2017-8-20_20-33-29.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/a/image2017-8-20_20-33-29.png" /></a>
1. The load balancer service should be running OK by now
1. Click the "80/tcp" link from its Port field to navigate to one DokuWiki instance
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/a/image2017-8-20_20-41-5.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/a/image2017-8-20_20-41-5.png" /></a>
1. Refresh page several times and you'll see you cannot tell which DokuWiki instance is in fact serving the request, so we need to visit each DokuWiki instance and create a page with a specific title to be used as a discriminator
1. Go to dokuwiki-server service from dokuwiki1 stack and click the Host IP link associated with Port 8081
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/a/image2017-8-20_20-43-24.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/a/image2017-8-20_20-43-24.png" /></a>
1. Create a page inside the DokuWiki instance
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/a/image2017-8-20_20-44-23.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/a/image2017-8-20_20-44-23.png" /></a>
1. Add one phrase using Heading 1: DokuWiki Instance #1
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/a/image2017-8-20_20-46-44.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/a/image2017-8-20_20-46-44.png" /></a>
1. Do the same for dokuwiki-server service from dokuwiki2 stack, just change the phrase to "DokuWiki Instance #2"
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/a/image2017-8-20_20-46-26.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/a/image2017-8-20_20-46-26.png" /></a>
1. Go back to the load balancer URL and refresh the page several times; you should notice that each request is processed by a different DokuWiki instance, thus the load balancer is working and it's using the round-robin algorithm
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/a/image2017-8-20_20-48-57.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/a/image2017-8-20_20-48-57.png" /></a>
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/a/image2017-8-20_20-49-11.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/a/image2017-8-20_20-49-11.png" /></a>



