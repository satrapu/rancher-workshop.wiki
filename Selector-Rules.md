This page details how to setup a load balancer to distribute requests made against several instances of DokuWiki hosted on a running instance of Rancher server using labels attached to these instances.  

*More information can be found [here](http://rancher.com/docs/rancher/v1.6/en/cattle/adding-load-balancers/#selector-rule).*  

1. Go to Rancher UI
1. Upgrade service dokuwiki1 by adding one label: dokuwiki=blue
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/c/image2017-8-23_22-17-37.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/c/image2017-8-23_22-17-37.png" /></a>
1. Upgrade service dokuwiki2 by adding one label: dokuwiki=red
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/c/image2017-8-23_22-17-50.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/c/image2017-8-23_22-17-50.png" /></a>
1. Edit the [[Load Balancer for HTTP and HTTPS|Load Balancer for HTTP and HTTPS]] and add 2 Selector Rules
   1. Selector Rule 1
      1. Access: Public
      1. Protocol: HTTPS
      1. Request Host: leave empty
      1. Port: 4443
      1. Path: /
      1. Target: dokuwiki=blue
      1. Port: 80
    1. Do the same for Selector Rule 2, just change Target to dokuwiki=red
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/c/image2017-8-23_22-10-5.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/c/image2017-8-23_22-10-5.png" /></a>
1. Click the "Edit" button
1. Go to the load balancer service and click the new "4443/tcp" link from Ports field
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/c/image2017-8-23_22-13-45.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/c/image2017-8-23_22-13-45.png" /></a>
1. You should now see both DokuWiki instances over HTTPS
1. Edit once again the load balancer and modify Selector Rule 1, by changing Target to dokuwiki=yellow
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/c/image2017-8-23_22-16-50.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/c/image2017-8-23_22-16-50.png" /></a>
1. Click the "Edit" button
1. Go to the load balancer service and click the new "4443/tcp" link from Ports field
1. Try refreshing the page several times and you will notice DokuWiki Instance #1 no longer appears