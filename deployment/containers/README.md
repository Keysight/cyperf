# CyPerf Agents in Containers environments
## Introduction
This document describes how you can deploy the Keysight CyPerf agents inside Docker Container. The following sections contain information about the prerequisites, manual deployment steps and sample bash scripts for automated deployment.

## For running CyPerf agents using DPDK please refer to this [page](dpdk/README.md)

### [CyPerf Agents in Containers environments](#cyperf-agents-in-containers-environments)
  - [Introduction](#introduction)
  - [General Prerequisites](#general-prerequisites)
  - [ARM Architecture (aarch64) Support](#arm-architecture-aarch64-support)
  - [Workflow](#workflow)
    - [**Manual Deployment**](#manual-deployment)
    - [**Docker Compose**](#docker-compose)
  - [Managing Resources for the CyPerf Agents](#managing-resources-for-the-cyperf-agents)
  - [Test Configuration Checklist](#test-configuration-checklist)
  - [Troubleshooting](#troubleshooting)
  - [Known Limitations](#known-limitations)
  - [Releases](#releases)


## General Prerequisites
To deploy a Keysight CyPerf agent container at Docker, you need the following:
1. Install Docker Engine in your desired host platform if not already. Refer [Install Docker Engine Server](https://docs.docker.com/engine/install/#server) for more details.
2. Understand docker compose. Refer [Docker Compose](https://docs.docker.com/compose/gettingstarted/)
3. Pull CyPerf Agent Docker image `public.ecr.aws/keysight/cyperf-agent:latest` (Please note, this docker image should be used when you do not intend to use DPDK). Refer [Pull an image](https://docs.docker.com/engine/reference/commandline/pull/) for more details.

    ```
    sudo docker pull public.ecr.aws/keysight/cyperf-agent:latest
    ```
    - **_NOTE:_**
    In case this public repository cannot be used to pull the CyPerf Agent Docker image, download it (.tar) from [here](https://support.ixiacom.com/keysight-cyperf-2600) and load it using the following command
    
        ```
        sudo docker load -i <downloaded tar file>
        ```
        The loaded image needs to be tagged properly and samples need to be updated accordingly.

4.  A CyPerf Controller that is already deployed and accessible from the Agent docker containers.  
    - **_NOTE:_** For information on how to deploy CyPerf Controller, see _Chapter 2_ of the [Cyperf User Guide](http://downloads.ixiacom.com/library/user_guides/KeysightCyPerf/26.0.0/CyPerf_UserGuide.pdf).

5.  A CyPerf Controller Proxy is required in hybrid deployment scenarios, where each of the distributed Agents cannot directly access the CyPerf Controller. For example, if the CyPerf Controller is deployed on premise and some CyPerf Agents are in the cloud, they can still communicate through a CyPerf Controller Proxy. In this case, the public IP address of the Controller Proxy is configured in the CyPerf Controller and Agents become available to the Controller by registering to the Controller Proxy.

6.  Make sure that the ingress security rules for CyPerf Controller (or Contoller Proxy) allow port numbers **443** for the control subnet in which Agent and CyPerf Controller (or Controller Proxy) can communicate.

## ARM Architecture (aarch64) Support

CyPerf supports deployment on ARM architecture (aarch64) systems from 26.0.0 release onwards. This section describes how to deploy CyPerf Agents as Docker containers on ARM-based hosts.

### ARM Prerequisites

1. An ARM-based system running a supported Linux distribution (Debian 12/Ubuntu 22.04 or later recommended).
2. Docker Engine installed on the ARM host. Refer to [Install Docker Engine](https://docs.docker.com/engine/install/#server) for details.
3. A CyPerf Controller that is already deployed and accessible from the Agent.

### ARM Docker Image

CyPerf agent's ARM image can be pulled from `public.ecr.aws` using the following commad:

```shell
sudo docker pull public.ecr.aws/keysight/cyperf-agent-aarch64:latest
```

This image is also available as a `.tar` file which can be downloaded from [Keysight Software Download Portal](https://support.ixiacom.com/keysight-cyperf-2600).

Load the .tar file using the following command:
```shell
sudo docker load -i cyperf_agent_aarch64_ixstack-raw_release_<version>.tar
```

## Workflow
To test a device which is running inside a Docker, do the following:
- Select and start with a Docker setup that is already deployed. The containerized device under test (DUT) is also expected to be deployed in the same Docker host or, deployed outside the Docker host and accessible from Agent docker containers.
- There must be a CyPerf Controller already deployed as well. Once the CyPerf Agents are deployed in the Docker following the steps described below, they will automatically get registered to CyPerf Controller and become ready to use.
- A CyPerf Controller Proxy is required in hybrid deployment scenarios, where each of the distributed Agents cannot directly access the CyPerf Controller. For example, when the CyPerf Controller is deployed on-premise and some CyPerf agents are in the cloud, they can still communicate through a CyPerf Controller Proxy. In this case, Agents register to the Controller Proxy and the public IP address of the Controller Proxy that is configured in the CyPerf Controller.
- Introduce the CyPerf Agent as a client or a server or as both that are running inside the same Docker host or separate docker host. This can be achieved by applying the [manual deployment](#manual-deployment). 
    - **_NOTE:_** Agents will be visible (by their tags and IP addresses) in the _Agent Assignment_ dialog.
- Create a test using CyPerf Controller UI. Select Agents for respective _Network Segments_ and configure appropriate properties in the _DUT Network->Configure DUT_ page in the UI before running the test. 
  - **_NOTE:_** For more information, see _Chapter 3_ of the [Cyperf User Guide](http://downloads.ixiacom.com/library/user_guides/KeysightCyPerf/26.0.0/CyPerf_UserGuide.pdf).

###  **Manual Deployment**
By default, the agent will use the interface through which it can connect to the controller (or controller proxy) and select it as a management interface. The same interface will be used for test traffic also.

If you need to select a management or test interface explicitly, check [how to use separate management & test interface](#how-to-use-separate-management-and-test-interface).

- Deploy both server and client agent containers with single test and management interface on the same host
```shell
# Create a local network

sudo docker network create --subnet=192.168.0.0/24 mgmt-network

# Deploy Client agent

sudo docker run -td --cap-add=NET_ADMIN --cap-add=IPC_LOCK --cap-add=NET_RAW --cpuset-cpus="<dedicated cores>" -m <reserves memory> --name ClientAgent --network=mgmt-network -e AGENT_CONTROLLER=<REPLACE WITH CONTROLLER IP> -e AGENT_TAGS="AgentType=DockerClient" public.ecr.aws/keysight/cyperf-agent:latest

# Example:
## Single and same Management and Test interfaces
sudo docker run -td --cap-add=NET_ADMIN --cap-add=IPC_LOCK --cap-add=NET_RAW --cpuset-cpus="0,2,4,6,8,10" -m 4g --name ClientAgent1 --network=mgmt-network -e AGENT_CONTROLLER=X.X.X.X -e AGENT_TAGS="AgentType=DockerClient" public.ecr.aws/keysight/cyperf-agent:latest

## Different Management and Test interfaces
sudo docker run -td --cap-add=NET_ADMIN --cap-add=IPC_LOCK --cap-add=NET_RAW --cpuset-cpus="0,2,4,6,8,10" -m 4g --name ClientAgent1 --network=mgmt-network -e AGENT_CONTROLLER=X.X.X.X -e AGENT_TAGS="AgentType=DockerClient" -e AGENT_MANAGEMENT_INTERFACE="<REPLACE WITH MANAGEMENT INTERFACE" -e AGENT_TEST_INTERFACE="REPLACE WITH TEST INTERFACE" public.ecr.aws/keysight/cyperf-agent:latest
 

# Deploy Server agent

sudo docker run -td --cap-add=NET_ADMIN --cap-add=IPC_LOCK --cap-add=NET_RAW --cpuset-cpus="<dedicated cores>" -m <reserves memory> --name ServerAgent --network=mgmt-network -e AGENT_CONTROLLER=<REPLACE WITH CONTROLLER IP> -e AGENT_TAGS="AgentType=DockerServer"  public.ecr.aws/keysight/cyperf-agent:latest

# Example:
## Single and same Management and Test interfaces
sudo docker run -td --cap-add=NET_ADMIN --cap-add=IPC_LOCK --cap-add=NET_RAW --cpuset-cpus="1,3,5,7,9,11" -m 4g --name ServerAgent --network=mgmt-network -e AGENT_CONTROLLER=<REPLACE WITH CONTROLLER IP> -e AGENT_TAGS="AgentType=DockerServer"  public.ecr.aws/keysight/cyperf-agent:latest

## Different Management and Test interfaces
sudo docker run -td --cap-add=NET_ADMIN --cap-add=IPC_LOCK --cap-add=NET_RAW --cpuset-cpus="1,3,5,7,9,11" -m 4g --name ServerAgent --network=mgmt-network -e AGENT_CONTROLLER=<REPLACE WITH CONTROLLER IP> -e AGENT_TAGS="AgentType=DockerServer" -e AGENT_MANAGEMENT_INTERFACE="<REPLACE WITH MANAGEMENT INTERFACE" -e AGENT_TEST_INTERFACE="<REPLACE WITH TEST INTERFACE>" public.ecr.aws/keysight/cyperf-agent:latest
```

- If client is sending traffic outside the host to a DUT and traffic is coming back to server container from DUT via host then use port forwarding.

By default, when you create or run a container using docker create or docker run, the container doesn't expose any of its ports to the outside world. Use the --publish or -p flag to make a port available to services outside of Docker. This creates a firewall rule in the host, mapping a container port to a port on the Docker host to the outside world. In the example below:

-p 80:80 maps port 80 on the Docker host to TCP port 80 in the container for HTTP traffic.

-p 443:443 maps port 443 on the Docker host to TCP port 443 in the container for TLS traffic.
```shell
# deploy server where test traffic is recieved from a different host

sudo docker run -td --cap-add=NET_ADMIN --cap-add=IPC_LOCK --cap-add=NET_RAW --cpuset-cpus="<dedicated cores>" -m <reserves memory> --name ServerAgent --network=mgmt-network -e AGENT_CONTROLLER=<REPLACE WITH CONTROLLER IP> -e AGENT_TAGS="AgentType=DockerServer" -p 80:80 -p 443:443  public.ecr.aws/keysight/cyperf-agent:latest
```
> ### Please note that management network CIDR should be different on different hosts. This is required since CyPerf agents are identified by management IP addresses in CyPerf Controller UI.

```shell
# Create a local network on a different host using a different subnet

sudo docker network create --subnet=172.18.0.0/24 mgmt-server-network
```
### How to use separate management and test interface

Identify which network interfaces of host will be used for test traffic.

- Deploy both server and client agent containers with seperate test and management interface on the same host
```shell
# Create a local network

sudo docker network create --subnet=192.168.0.0/24 mgmt-network

# Deploy Client agent

sudo docker run -td --cap-add=NET_ADMIN --cap-add=IPC_LOCK --cap-add=NET_RAW --cpuset-cpus="<dedicated cores>" -m <reserves memory> --name ClientAgent --network=mgmt-network -e AGENT_CONTROLLER=<REPLACE WITH CONTROLLER IP> -e AGENT_TAGS="AgentType=DockerClient" -e AGENT_MANAGEMENT_INTERFACE="eth0" -e AGENT_TEST_INTERFACE="<host interface name>" public.ecr.aws/keysight/cyperf-agent:latest

# Deploy Server agent

sudo docker run -td --cap-add=NET_ADMIN --cap-add=IPC_LOCK --cap-add=NET_RAW --cpuset-cpus="<dedicated cores>" -m <reserves memory> --name ServerAgent --network=mgmt-network -e AGENT_CONTROLLER=<REPLACE WITH CONTROLLER IP> -e AGENT_TAGS="AgentType=DockerServer" -e AGENT_MANAGEMENT_INTERFACE="eth0" -e AGENT_TEST_INTERFACE="<host interface name>" public.ecr.aws/keysight/cyperf-agent:latest
```
- If client is sending traffic outside the host to a DUT and traffic is coming back to server container from DUT via host then use port forwarding.

By default, when you create or run a container using docker create or docker run, the container doesn't expose any of its ports to the outside world. Use the --publish or -p flag to make a port available to services outside of Docker. This creates a firewall rule in the host, mapping a container port to a port on the Docker host to the outside world. In the example below:

-p 80:80 maps port 80 on the Docker host to TCP port 80 in the container for HTTP traffic.

-p 443:443 maps port 443 on the Docker host to TCP port 443 in the container for TLS traffic.

```shell
# deploy server where test traffic is recieved from a different host

sudo docker run -td --cap-add=NET_ADMIN --cap-add=IPC_LOCK --cap-add=NET_RAW --cpuset-cpus="<dedicated cores>" -m <reserves memory> --name ServerAgent --network=mgmt-network -e AGENT_CONTROLLER=<REPLACE WITH CONTROLLER IP> -e AGENT_TAGS="AgentType=DockerServer" -e AGENT_MANAGEMENT_INTERFACE="eth0" -e AGENT_TEST_INTERFACE="<host interface name>" -p 80:80 -p 443:443  public.ecr.aws/keysight/cyperf-agent:latest
```

> ### Please note that management network CIDR should be different on different hosts. This is required since CyPerf agents are identified by management IP addresses in CyPerf Controller UI.

```shell
# Create a local network on a different host using a different subnet

sudo docker network create --subnet=172.18.0.0/24 mgmt-server-network
```
#### Attach Test Interface

```shell
# Use the following command to attach the interface to the container 

docker top <Container Name>| grep startup.sh | sed -n '1p' | awk '{ print $2 }' | xargs -I{} sudo ip link set <host interface name> netns {}  

#  check whether the interface was added to the container
docker exec -it <Container Name> ifconfig -a | grep <host interface name>
```  
#### Detach the interface
```shell
docker top <Container Name> | grep startup.sh | sed -n '1p' | awk '{ print $2 }' | xargs -I{} sudo nsenter --target {} --net ip link set <host interface name> netns 1 
```
### Removing Docker containers
```shell
docker container stop <container name>
docker container rm -v <container name>
```

### **Docker Compose**

- Compose manifest: [agent_examples/docker-compose.yml](agent_examples/docker-compose.yml) 

- Modifications that are required to delpoy a CyPerf Agents, are as follows:
    i. Replace the place holder container `image` URL with the specific version, that you want to use for the CyPerf Agent container. You can get this URL from [Keysight software download portal](https://support.ixiacom.com/keysight-cyperf-software-downloads-documentation).

    ii. Replace the place holder `AGENT_CONTROLLER` value with your CyPerf Controller IP address. If the controller IP address is not available, then this variable must be ommitted from the yaml. You can set this IP address after the controller deployment, by using the Cyperf Agent CLI.

    iii. By default, agents will use the interface through which it can connect to the controller (or controller proxy) and select it as a management interface. The same interface will be used for test traffic also. If you need to select a management or test interface explicitly, use the following env variables. You can find these variables in the example compose file as comments. Before applying this, identify which network interfaces of host sytem will be used as test traffic.
    ```js
    #   name: AGENT_MANAGEMENT_INTERFACE
    #   value: "eth0"
    #   name: AGENT_TEST_INTERFACE
    #   value: "<host interface name>"
    ```
    iv. Replace the place holder `AGENT_TAGS` with your preferred tags for identifying the agents as visible in the CyPerf Controller Agent Assignement dialog.
    
    v. When Client and Server containers are running in two different hosts, them Server container must do port mirroring with host for port 80 and 443.
    ```js
            #     ports:
            #       - "80:80"
            #       - "443:443"
    ```
    vi. Reserve and limit the memory and cpu resources for CyPerf Agent containers, depending on your requirement. 
        
    **_NOTE:_** For more information, see [Managing Resources for the CyPerf Agents](#managing-resources-for-the-cyperf-agents).

- Apply the conpose file. Download the docker compose file and place in the docker host. Change to the directory where docker compose file present.
    ```js
    # For creating containers
    sudo docker compose up -d
    ```
   vii. This step is required when Client and Server containers use two differnt test network which are uplink with two different network interfaces of the host system. 
    ```js
    # Attach host network interfaces to the containers

    docker top <container name> | grep startup.sh | sed -n '1p' | awk '{ print $2 }' | xargs -I{} sudo ip link set <host interface name> netns {}
    ```

- For removing containers
    ```js
    # Detach test interface if step vii performed

    docker top <container name> | grep startup.sh | sed -n '1p' | awk '{ print $2 }' | xargs -I{} sudo nsenter --target {} --net ip link set <host interface name> netns 1 

    # removing containers
    sudo docker compose down
    ```

### Managing Resources for the CyPerf Agents
- It is recommended to run the CyPerf Agent clients and servers in different docker host. The example manifests can achieve this by using the `client` section in one host and `server` section in other host.

- If you need to share the resources among multiple CyPerf Agents, (for example: when multiple Agent containers are runing in the same node) then use the following:

```js
#    client:
#        mem_limit: "4g"
#        mem_reservation: "2g"
#        cpus: "2"
#        cpuset: "0-1"

#     server:
#        mem_limit: "4g"
#        mem_reservation: "2g"
#        cpus: "2"
#        cpuset: "2-3"
```

## Test Configuration Checklist
Ensure that the following configurations are appropriate, when configuring the CyPerf Controller for a test where CyPerf Agents container are running in the docker host. 

1. _NetWork Segment_ that is using a Cyperf Agent(s) inside a docker, should use the  _Automatic IP_, _Automatic IP prefix length_, and _Automatic gateway_ for the _IP Range_ configuration.
2. _NetWork Segment_ that is using a Cyperf Agent(s) which is simulating clients inside a docker, should use the correct IP address for _Name server_ in _DNS Resolver_ configuration to resolve FQDN of the DUT. This is not applicable if the _DUT Network_ is configured for the _Host_ with an IP address of the DUT.
3. CyPerf Agents that are simulating clients will send traffic to _Destination port_ as configured in _Connection Properties_ for _Application->Connections_. By default (indicated as `0` in UI), HTTP port `80` and TLS port `443` are used. If the DUT uses any non-default destination port for the incoming connections, you need to set this configuration appropriately.
4. CyPerf Agents that are simulating servers will listen to the _Server port_ as configured in  _Connection Properties_ for _Application->Connections_. By default (indicated as `0` in UI), HTTP port `80` and TLS port `443` are used. If the DUT uses any non-default destination port for outgoing connections, you need to set this configuration appropriately.
5. Make sure that the DUT is forwarding the traffic to a port which is used in port mapping while deploying the server agent container. Refer to section "# Deploy server agent" [Manual Deployment](#manual-deployment). 
6. If the DUT is also configured for the HTTP health check, use the same configuration as described above. 
     

## Troubleshooting

1. Collecting CyPerf Agent Logs
- At present, CyPerf Agent that is running as a container does not publish logs when collecting diagnostics from CyPerf Controller UI. However, individual container logs can be collected manually. First identify the container and then use the ID for redirecting the logs to a file. You need to transfer them manually.        
    ```js
    sudo docker logs [cyperf-agent-container-id]

    sudo docker logs [cyperf-agent-container-id]  > [cyperf-agent-container-id].log 
    ```
2. Agents not visible in CyPerf Controller
- Make sure that the ingress security rules for CyPerf Controller [(or Contoller Proxy)](#general-prerequisites) allow port numbers 443 for the control subnet in which Agent and CyPerf Controller (or Controller Proxy) can communicate. 
- Also check that the Agent containers are in ready state after deployment.
    ```js
    sudo docker container ls
    ```  
     If containers are stuck in pending state, check the available resource in the docker host.
   
## Known Limitations
1. CyPerf does not support IPv6 address for management interface yet.
2. If host doesn’t have ip6tables module enabled container deployment might fail. Try following the steps in host machine to fix the problem.
```js
find /lib/modules/$(uname -r) -type f -name ip6*
sudo modprobe ip6_tables
sudo modprobe ip6table_filter
```
3. Controller time and docker hosts time might be out of sync. This may result in an empty stat view in UI. To resolve setup NTP in docker host. A Controller can also be used as an NTP server. Refer to the host OS specific configuration to setup NTP. Example: [Setting NTP in Ubunutu 22.04](https://linuxconfig.org/ubuntu-22-04-ntp-server)

4. CyPerf Container deployment workflow does not recommend using cyperagent CLI commands within the containers. container spawning command should supply all the environment variables for initializing the agent.

## Releases

- **CyPerf 27.0.0** - [December, 2026]
    - Image URI (x86_64): 
        - public.ecr.aws/keysight/cyperf-agent:release27.0.0
        - public.ecr.aws/keysight/cyperf-agent:27.0.3.908
    - Image URI (aarch64): 
        - public.ecr.aws/keysight/cyperf-agent-aarch64:release27.0.0
        - public.ecr.aws/keysight/cyperf-agent-aarch64:27.0.3.908

- **CyPerf 26.1.0** - [September, 2026]
    - Image URI (x86_64): 
        - public.ecr.aws/keysight/cyperf-agent:release26.1.0
        - public.ecr.aws/keysight/cyperf-agent:26.1.3.876
    - Image URI (aarch64): 
        - public.ecr.aws/keysight/cyperf-agent-aarch64:release26.1.0
        - public.ecr.aws/keysight/cyperf-agent-aarch64:26.1.3.876


- **CyPerf 26.0.0** - [March, 2026]
    - Image URI (x86_64): 
        - public.ecr.aws/keysight/cyperf-agent:release26.0.0
        - public.ecr.aws/keysight/cyperf-agent:26.0.3.834
    - Image URI (aarch64): 
        - public.ecr.aws/keysight/cyperf-agent-aarch64:release26.0.0
        - public.ecr.aws/keysight/cyperf-agent-aarch64:26.0.3.834

- **CyPerf 7.0** - [July, 2025]
    - Image URI: 
        - public.ecr.aws/keysight/cyperf-agent:release7.0
        - public.ecr.aws/keysight/cyperf-agent:7.0.3.807

- **CyPerf 6.0** - [December, 2024]
    - Image URI: 
        - public.ecr.aws/keysight/cyperf-agent:release6.0
        - public.ecr.aws/keysight/cyperf-agent:6.0.3.746

- **CyPerf 5.0** - [October, 2024]
    - Image URI: 
        - public.ecr.aws/keysight/cyperf-agent:release5.0
        - public.ecr.aws/keysight/cyperf-agent:5.0.3.723

- **CyPerf 4.0** - [July, 2024]
    - Image URI: 
        - public.ecr.aws/keysight/cyperf-agent:release4.0
        - public.ecr.aws/keysight/cyperf-agent:4.0.3.704

- **CyPerf 3.0** - [February, 2024]
    - Image URI: 
        - public.ecr.aws/keysight/cyperf-agent:release3.0
        - public.ecr.aws/keysight/cyperf-agent:1.0.3.656
    
- **CyPerf 2.6** - [Oct, 2023]
    - Image URI: 
        - public.ecr.aws/keysight/cyperf-agent:release2.6
        - public.ecr.aws/keysight/cyperf-agent:1.0.3.614

    - Change history:

- **CyPerf 2.5** - [July, 2023]
    - Image URI: 
        - public.ecr.aws/keysight/cyperf-agent:release2.5
        - public.ecr.aws/keysight/cyperf-agent:1.0.3.575

    - Change history:

- **CyPerf 2.1** - [March, 2023]
    - Image URI: 
        - public.ecr.aws/keysight/cyperf-agent:release2.1
        - public.ecr.aws/keysight/cyperf-agent:1.0.3.523

    - Change history:

- **CyPerf 2.0** - [September, 2022]
    - Image URI: 
        - public.ecr.aws/keysight/cyperf-agent:release2.0
        - public.ecr.aws/keysight/cyperf-agent:1.0.3.450

    - Change history:

- **CyPerf 1.7** - [August, 2022]
    - Image URI: 
        - public.ecr.aws/keysight/cyperf-agent:release1.7
        - public.ecr.aws/keysight/cyperf-agent:1.0.3.423

    - Change history:

- **CyPerf 1.6** - [June, 2022]
    - Image URI: 
        - public.ecr.aws/keysight/cyperf-agent:release1.6
        - public.ecr.aws/keysight/cyperf-agent:1.0.3.401  

    - Change history:

- **CyPerf 1.5** - [April, 2022]
    - Image URI: 
        - public.ecr.aws/keysight/cyperf-agent:release1.5
        - public.ecr.aws/keysight/cyperf-agent:1.0.3.378  

    - Change history:

- **CyPerf 1.1-Update1** - [December, 2021]
    - Image URI: 
        - public.ecr.aws/keysight/cyperf-agent:release1.1-update1
        - public.ecr.aws/keysight/cyperf-agent:1.0.3.249  

    - Change history:

- **CyPerf 1.1** - [October, 2021]
    - Image URI: 
        - public.ecr.aws/keysight/cyperf-agent:release1.1
        - public.ecr.aws/keysight/cyperf-agent:1.0.3.233  

    - Change history:
        

- **CyPerf 1.0-Update1** - [July, 2021]
    - Image URI: 
        - public.ecr.aws/keysight/cyperf-agent:release1.0-update1
        - public.ecr.aws/keysight/cyperf-agent:1.0.3.205  

    - Change history:
        
        - AWS VPC CNI is now supported.

    
- **CyPerf 1.0** - [May, 2021]
    - Image URI: 

        - public.ecr.aws/keysight/cyperf-agent:release1.0
        - public.ecr.aws/keysight/cyperf-agent:1.0.3.170
