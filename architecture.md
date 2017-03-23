# Architecture and key components

![DRIP Architecture](https://github.com/skoulouzis/DRIP/blob/master/docs/images/DRIP_arch.png)


DRIP is a modular design made by the following components: 

* **DRIP Manager**: offers a REST API and generates messages to the appropriate components
* **Message Broker**:  Mediates communication amongst components, minimizing the mutual awareness implementing decoupling
* **Planner**: generates plans based on QoS available in TOSCA descriptions
* **Provision agent**: provisions resources described by planner 
* **Deployment agent**: deploys overlay docker clusters, and components on provisioned resources;
* **Control agent**: control interface for virtual infrastructure

Each of the components can be replicated on several nodes to perform load balancing and cope with increased requests.

All the components exchange messages using a `Message` specification. It is an open specification designed to curry invocation arguments and responses to and from the manager and components. It's implemented as a JSON document and contains the following fields: 

* creationDate: It is the creation date of the message in POSIX time (long)
* parameters: It's an array that contains a set of parameters which represent an invocation argument or a response 
* parameter: It has one mandatory field two mutually exclusive and two optional

