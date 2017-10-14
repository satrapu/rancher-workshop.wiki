This page details how to use Rancher CLI against a running instance of Rancher server to perform CRUD tasks against its resources (e.g. environments, stacks,etc.).  
This tool can be used to automate things, so that they may be invoked by a CI server like Jenkins.  

*More information can be found [here](http://rancher.com/docs/rancher/v1.6/en/cli/) and [here](http://rancher.com/docs/rancher/v1.6/en/cli/commands/).*
  
Make sure you visit the examples too:
* [[Create and Destroy Stack and Services Using Rancher CLI|Create and Destroy Stack and Services Using Rancher CLI]]
* [[Rancher CLI - Examples|Rancher CLI - Examples]]

1. Go to Rancher UI  
1. Go to menu → API → Keys  
1. Click the Add Environment button and give the API key a meaningful name  
     <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/05/image2017-8-23_22-46-6.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/05/image2017-8-23_22-46-6.png" /></a>
1. Click the Create button and save the Access Key and Secret Key in a safe place for future references
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/05/image2017-8-23_22-46-52.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/05/image2017-8-23_22-46-52.png" /></a>  
1. Go to the bottom right link "Download CLI" and click the appropriate Rancher CLI download link
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/05/image2017-8-23_22-39-56.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/05/image2017-8-23_22-39-56.png" /></a>
1. Unzip the downloaded file (rancher-windows-386-v0.6.3.zip) somewhere on your machine
1. Create a new Rancher environment
    ````bash
    # Rancher environment is passed via --env <ENVIRONMENT_ID>
    .\rancher.exe --url http://192.168.99.101:8080 --access-key F830A6D384AF8C497D19 --secret-key NERNbgVkmVhpHEfNyMRtDd9avbQzJePkJx1dLxg7 env create newEnvironment

    # This command will fail with the following error message:  
    # FATA[0000] Resource type [project] is not creatable  
    # This happens since we're using an environment API key which grants access only to the resources of a specific environment.  
    # In order to create a new environment, we need to use an Account API Key!
    ````
1. Go to menu, API → Keys and click the Add Account API Key
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/05/image2017-8-23_22-59-33.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/05/image2017-8-23_22-59-33.png" /></a>
1. Give the key a meaningful name and description and click the Create button
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/05/image2017-8-23_23-0-34.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/05/image2017-8-23_23-0-34.png" /></a>
1. Click the Create button and save the Access Key and Secret Key in a safe place for future references
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/05/image2017-8-23_23-1-31.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/05/image2017-8-23_23-1-31.png" /></a>
1. Re-run the command used for creating an environment and the result (the id of the newly created Rancher environment) should be printed inside the current terminal
    ````bash
    .\rancher.exe --url http://192.168.99.101:8080 --access-key 80805BE0AC79342F72C6 --secret-key PJygtZyy6RGcaBhKAF3cMmcU6dKMLFYfmYzvKq2S env create newEnvironment
    # 1a28
    ````
1. As an exercise, use Rancher CLI commands for creating some of the Rancher objects you have previously created via Rancher UI