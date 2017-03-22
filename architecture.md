# Architecture and key components

![DRIP Architecture](https://raw.githubusercontent.com/skoulouzis/DRIP/DRIP_0.1/doc/images/DRIP_arch.png?token=AJO24ev7ycukgaJOGvIr2mP99W9rhm-5ks5Y271lwA%3D%3D)


DRIP is a modular design made by the following components: 

* **DRIP Manager**: offers a REST API and generates messages to the appropriate components
* **Message Broker**:  Mediates communication amongst components, minimizing the mutual awareness implementing decoupling
* **Planner**: generates plans based on QoS available in TOSCA descriptions
* **Provision agent**: provisions resources described by planner 
* **Deployment agent**: deploys overlay docker clusters, and components on provisioned resources;
* **Control agent**: control interface for virtual infrastructure

Each of the components can be replicated on several nodes to perform load balancing and cope with increased requests.