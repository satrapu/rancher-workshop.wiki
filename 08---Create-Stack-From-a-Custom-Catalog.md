This page details how to register a custom catalog into a running instance of Rancher server and how to create a stack based on this catalog.  
Catalogs allow packing complex Docker Compose setups which can easily be started even by non-technical persons using a wizard-like setup form.  

*More information can be found [here](http://rancher.com/docs/rancher/v1.6/en/catalog/private-catalog/) and [here](https://github.com/slashgear/generator-rancher-catalog).*  

1. Go to Rancher UI
1. Go to menu → Catalog → All
<a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/08/image2017-8-21_22-26-11.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/08/image2017-8-21_22-26-11.png" /></a>
1. Click the top right "Manage" button
<a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/08/image2017-8-21_22-26-47.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/08/image2017-8-21_22-26-47.png" /></a>
1. Click the "Add Catalog" link and fill in the fields accordingly
    1. Name: tgd
    1. URL: [https://github.com/satrapu/rancher-workshop.git](https://github.com/satrapu/rancher-workshop.git)
    1. Branch: master  

    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/08/image2017-8-21_22-28-11.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/08/image2017-8-21_22-28-11.png" /></a>
1. Click "Save" button and you should now see a new catalog, "tgd"
<a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/08/image2017-8-21_22-29-50.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/08/image2017-8-21_22-29-50.png" /></a>
1. Filter catalog items by text "Alpine"
<a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/08/image2017-8-21_22-30-23.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/08/image2017-8-21_22-30-23.png" /></a>
1. Click "View Details"
1. Fill in the mandatory and optional fields as you see fit; play around to see how this UI behaves
<a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/08/image2017-8-21_22-31-32.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/08/image2017-8-21_22-31-32.png" /></a>
1. Click the "Launch" button and see the new stack being created and started
<a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/basic/08/image2017-8-21_22-33-6.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/basic/08/image2017-8-21_22-33-6.png" /></a>
