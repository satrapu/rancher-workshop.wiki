This page details how to use webhooks in order to have a running instance of Rancher server respond to outside world events.  
A webhook is an endpoint publicly available, so whenever Rancher should take a specific action, notify it by posting a request with no body to a specific endpoint.  

*More information can be found [here](http://rancher.com/docs/rancher/v1.6/en/cattle/webhook-service/).* 

1. Create stack my-stack, as documented here: [[Create and Destroy Stack & Services Using Rancher CLI|Create and Destroy Stack & Services Using Rancher CLI]]
1. Go to Rancher UI
1. Go to menu → API → Webhooks 

