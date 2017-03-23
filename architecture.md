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
* parameter: It has one mandatory field two mutually exclusive and two optional. The `name` field is mandatory and it represents the name of this parameter. The `url` and `value` are mutually exclusive and represent the contents or value of a parameter. If the actual value or content of the parameter is encapsulated in the message, then it should be represent in the `value` filed. If it is referenced on a third resource it should be represented on the `url` field. The `encoding` field is optional and is usually used to indicate  if the contents are in UTF-8 or Base64. We use Base64 to encapsulate binary files in a parameter while UTF-8 for text contents. Finally the attributes field is an optional key, value pair structure. It is used to add any kind of attributes which are relevant to the specific parameter.
