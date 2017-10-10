This page details how to setup a load balancer to distribute HTTPS requests made against several instances of DokuWiki hosted on a running instance of Rancher server.  

*More information can be found [here](http://rancher.com/docs/rancher/v1.6/en/cattle/adding-load-balancers/) and [here](http://rancher.com/docs/rancher/v1.6/en/environments/certificates/).*  

1. In order for the load balancer previously added via Load Balancer for HTTP Only to server HTTPS requests, a certificate must be added to Rancher server
   1. Generate a certificate
   1. Follow the steps described here: https://www.akadia.com/services/ssh_test_certificate.html or
   1. Use the one provided by Docker Machine
      1. On Windows, this certificate is found here: %USER%\.docker\machine\certs\ca.pem, while its private key is found here: %USER%\.docker\machine\certs\ca-key.pem  

*For production grade Rancher server, use VALID certificates!*  
*For the purpose of this workshop, any certificate will do.*  


