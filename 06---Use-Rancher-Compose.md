This page details how to use Rancher Compose against a running instance of Rancher server.  
Rancher Compose tool is a multi-host version of Docker Compose; it operates in the context of a stack.  

*More information can be found [here](http://rancher.com/docs/rancher/v1.6/en/cattle/rancher-compose/) and [here](http://rancher.com/docs/rancher/v1.6/en/cattle/rancher-compose/commands/).*  

1. Clone [rancher-workshop](https://github.com/satrapu/rancher-workshop) git repository on your dev machine, if you haven't done so already
1. Create a file, answers.txt, under <RANCHER_WORKSHOP_HOME>\templates\alpine\0\ folder
    ```properties
    options_enum=Group
    options_boolean=false
    options_string=Custom stack created using Rancher Compose tool
    ```
1. Go to Rancher UI
1. Go to the bottom right link "Download CLI" and click the appropriate Rancher Compose download link
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/06/image2017-8-27_22-1-59.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/06/image2017-8-27_22-1-59.png" /></a>
1. Unzip the downloaded file (rancher-compose-windows-386-v0.12.5.zip) somewhere on your machine
1. Open a terminal from where you can run Rancher Compose commands
1. Create stack named "my-stack" in a given environment, and then start it
    ```bash
    ./rancher-compose.exe --url http://192.168.99.103:8080 --access-key 74FF92AEC4691F7D8AF4 --secret-key Kyw1kfNSJZXrSk8nK1f93P8bhxNMaPDEGEpsRPcT --file <RANCHER_WORKSHOP_HOME>\templates\alpine\0\docker-compose.yml --rancher-file <RANCHER_WORKSHOP_HOME>\templates\alpine\0\rancher-compose.yml --env-file <RANCHER_WORKSHOP_HOME>\templates\alpine\0\answers.txt --project-name my-stack up -d
    # INFO[0000] Creating stack my-custom-stack
    # INFO[0000] [0/1] [alpine-3-5]: Creating
    # INFO[0000] Creating service alpine-3-5
    # INFO[0000] [0/1] [alpine-3-5]: Created
    # INFO[0000] [0/1] [alpine-3-5]: Starting
    # INFO[0004] [1/1] [alpine-3-5]: Started
    ```
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/06/image2017-8-27_22-28-54.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/06/image2017-8-27_22-28-54.png" /></a>
1. Stop stack "my-stack"
    ```bash
    .\rancher-compose.exe --url http://192.168.99.103:8080 --access-key 74FF92AEC4691F7D8AF4 --secret-key Kyw1kfNSJZXrSk8nK1f93P8bhxNMaPDEGEpsRPcT --file <RANCHER_WORKSHOP_HOME>\templates\alpine\0\docker-compose.yml rancher-file <RANCHER_WORKSHOP_HOME>\templates\alpine\0\rancher-compose.yml --env-file <RANCHER_WORKSHOP_HOME>\template\alpine\0\answers.txt --project-name my-custom-stack stop
    # INFO[0000] [0/1] [alpine-3-5]: Stopping
    # INFO[0000] [0/1] [alpine-3-5]: Stopped
    ```
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/06/image2017-8-27_22-27-2.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/06/image2017-8-27_22-27-2.png" /></a>
1. Remove all services from stack "my-stack'  
    *This command will not remove the stack, only its services!*  
    ```bash
    .\rancher-compose.exe --url http://192.168.99.103:8080 --access-key 74FF92AEC4691F7D8AF4 --secret-key Kyw1kfNSJZXrSk8nK1f93P8bhxNMaPDEGEpsRPcT --file <RANCHER_WORKSHOP_HOME>\templates\alpine\0\docker-compose.yml rancher-file <RANCHER_WORKSHOP_HOME>\templates\alpine\0\rancher-compose.yml --env-file <RANCHER_WORKSHOP_HOME>\template\alpine\0\answers.txt --project-name my-custom-stack rm
    # INFO[0000] [0/1] [alpine-3-5]: Deleting
    # INFO[0000] [0/1] [alpine-3-5]: Deleted
    ```
    <a href="https://raw.githubusercontent.com/satrapu/rancher-workshop/master/images/scenarios/advanced/06/image2017-8-27_22-28-16.png" target="_blank"><img src="https://github.com/satrapu/rancher-workshop/blob/master/images/scenarios/advanced/06/image2017-8-27_22-28-16.png" /></a>
