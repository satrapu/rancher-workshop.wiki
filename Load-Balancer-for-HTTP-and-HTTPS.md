This page details how to setup a load balancer to distribute HTTPS requests made against several instances of DokuWiki hosted on a running instance of Rancher server.  

*More information can be found [here](http://rancher.com/docs/rancher/v1.6/en/cattle/adding-load-balancers/) and [here](http://rancher.com/docs/rancher/v1.6/en/environments/certificates/).*  

1. In order for the load balancer previously added via Load Balancer for HTTP Only to server HTTPS requests, a certificate must be added to Rancher server
   1. Generate a certificate
   1. Follow the steps described here: https://www.akadia.com/services/ssh_test_certificate.html or
   1. Use the one provided by Docker Machine
      1. On Windows, this certificate is found here: %USER%\.docker\machine\certs\ca.pem, while its private key is found here: %USER%\.docker\machine\certs\ca-key.pem  

    *For production grade Rancher server, use VALID certificates!*  
    *For the purpose of this workshop, any certificate will do.*  
1. Go to Rancher UI
1. Go to menu → Infrastructure → Certificates
1. Click "Add Certificate" button
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/b/image2017-8-20_20-59-21.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/b/image2017-8-20_20-59-21.png" /></a>
1. Fill in the field appropriately
   1. Name: tgd
   1. Description: Certificate to be used by the tgd load balancer.
   1. Private Key: paste here the contents of the private key file
   1. Certificate: paste here the contents of the certificate file
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/b/image2017-8-20_21-47-21.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/b/image2017-8-20_21-47-21.png" /></a>
1. Click the "Save" button
1. Edit the [[Load Balancer for HTTP Only|Load Balancer for HTTP Only]] and add 2 new Service Rules, both using HTTPS protocol
   1. Service Rule 1
      1. Access: Public
      1. Protocol: HTTPS
      1. Request Host: leave empty
      1. Port: 443 (the default port used for serving content over HTTPS)
      1. Path: /
      1. Target: dokuwiki-server from stack dokuwiki1
      1. Port: 80
   1. Do the same for Service Rule 2, just change Target to dokuwiki-server from stack dokuwiki2
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/b/image2017-8-20_21-52-40.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/b/image2017-8-20_21-52-40.png" /></a>
1. Click the "Edit" button
1. Go to the load balancer service and click the new "443/tcp" link from Ports field
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/b/image2017-8-20_21-53-32.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/b/image2017-8-20_21-53-32.png" /></a>
1. In case the certificate leads to the browser displaying a warning, just ignore it (for production, the load balancer should be reachable via a domain name which must be included inside the certificate)
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/b/image2017-8-20_21-59-21.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/b/image2017-8-20_21-59-21.png" /></a>
1. You should now see both DokuWiki instances over HTTPS
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/b/image2017-8-20_22-0-22.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/b/image2017-8-20_22-0-22.png" /></a>
   <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/03/b/image2017-8-20_22-0-41.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/03/b/image2017-8-20_22-0-41.png" /></a>
