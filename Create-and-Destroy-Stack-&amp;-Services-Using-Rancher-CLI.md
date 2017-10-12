1. Clone [rancher-workshop](https://github.com/satrapu/rancher-workshop) git repository on your dev machine  
1. Open a terminal from where you can run Rancher CLI commands  
1. Create stack named "my-stack" in a given environment, and then start it (will use default values for catalog item)
    ````
    ./rancher --url http://192.168.99.100:8080 --access-key 9E27BDAEBC51FF4249D9 --secret-key QWpmxggKe8toiCA123g2xddtAhhYnBH93s1mupqC stacks create my-stack --docker-compose <RANCHER_WORKSHOP_HOME>/templates  /alpine/0/docker-compose.yml --rancher-compose <RANCHER_WORKSHOP_HOME>/templates/alpine/0/rancher-compose.yml --start
    # 1st15
    ````
1. Stop and then remove stack "my-stack" in a given environment (including its services, containers and volumes)
    ````
    ./rancher --url http://192.168.99.100:8080 --access-key 9E27BDAEBC51FF4249D9 --secret-key QWpmxggKe8toiCA123g2xddtAhhYnBH93s1mupqC rm --type stack --stop my-stack
    # 1st15
    ````