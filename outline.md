# Introduction

The Dynamic Real-time infrastructure planner (DRIP) allows application developers to seamlessly plan a customized virtual infrastructure based on application level constraints on QoS and resource budgets, provisioning the virtual infrastructure using standardized interfaces (e.g., TOSCA and OCCI), deploy application components onto the virtual infrastructure, and start execution on demand.

# Architecture and key components

![DRIP Architecture](https://raw.githubusercontent.com/skoulouzis/DRIP/DRIP_0.1/doc/images/DRIP_arch.png?token=AJO24ev7ycukgaJOGvIr2mP99W9rhm-5ks5Y271lwA%3D%3D)

DRIP has a number of key components:

1. The infrastructure planner (planning agent) produces abstract infrastructure topologies based on application workflows specified in YAML in compliance with the TOSCA specification.
2. The infrastructure provisioner (provisioning agent) takes the infrastructure plans produced by the planner as input, and requests the necessary resources from the available infrastructure services. It currently supports ExoGENI and EC2. 
3. The deployment agent installs virtualzed clusters like swarm and kubernetes 


 