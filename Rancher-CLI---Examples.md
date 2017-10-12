## List All Available Commands
    .\rancher.exe
    Rancher CLI, managing containers one UTF-8 character at a time
 
    Usage: rancher [OPTIONS] COMMAND [arg...]
 
    Version: v0.6.3
 
    Options:
      --debug                           Debug logging
      --config value, -c value          Client configuration file (default ${HOME}/.rancher/cli.json)     [%RANCHER_CLIENT_CONFIG%]
     --environment value, --env value  Environment name or ID [%RANCHER_ENVIRONMENT%]
     --url value                       Specify the Rancher API endpoint URL [%RANCHER_URL%]
     --access-key value                Specify Rancher API access key [%RANCHER_ACCESS_KEY%]
     --secret-key value                Specify Rancher API secret key [%RANCHER_SECRET_KEY%]
     --host value                      Host used for docker command [%RANCHER_DOCKER_HOST%]
     --wait, -w                        Wait for resource to reach resting state
     --wait-timeout value              Timeout in seconds to wait (default: 600)
     --wait-state value                State to wait for (active, healthy, etc)
     --help, -h                        show help
     --version, -v                     print the version
 
    Commands:
     catalog           Operations with catalogs
     config            Setup client configuration
     docker            Run docker CLI on a host
     environment, env  Interact with environments
     events, event     Displays resource change events
     exec              Run a command on a container
     export            Export configuration yml for a stack as a tar archive or to local files
     hosts, host       Operations on hosts
     logs              Fetch the logs of a container
     ps                Show services/containers
     restart           Restart service, container
     rm                Delete service, container, stack, host, volume, secret
     run               Run services
     scale             Set number of containers to run for a service
     secrets, secret   Operations on secrets
     ssh               SSH into host
     stacks, stack     Operations on stacks
     start, activate   Start or activate service, container, host, stack
     stop, deactivate  Stop or deactivate service, container, host, stack
     up                Bring all services up
     volumes, volume   Operations on volumes
     inspect           View details for service, container, host, environment, stack, volume, secret
     wait              Wait for resources service, container, host, stack, machine, projectTemplate
     help              Shows a list of commands or help for one command
    
     Run 'rancher COMMAND --help' for more information on a command.

## Fetch All Hosts By Environment
## Fetch All Stacks By Environment
## Fetch Stack Details By Name
## Fetch Services By Environment
## Fetch Service Details By Name
## Fetch Service ID By Name
## Fetch Service Name By ID