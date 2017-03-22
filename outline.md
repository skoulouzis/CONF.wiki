# Introduction

The Dynamic Real-time infrastructure planner (DRIP) allows application developers to seamlessly plan a customized virtual infrastructure based on application level constraints on QoS and resource budgets, provisioning the virtual infrastructure using standardized interfaces (e.g., TOSCA and OCCI), deploy application components onto the virtual infrastructure, and start execution on demand.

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

# Technologies
**Message Broker**: Used for integrating applications and help build asynchronous, loosely coupled applications. We use RabbitMQ : 
* Implements the Adanced Message Queuing Protocol (AMQP)
* Good documentation
* Written in Erlang which is very good at  concurrency
* Can be clustered so queues and topics can be replicated to other servers
* Supports many languages 
* Very easy to use and deploy

**Manager**: Interfaces with data stores using Spring.