# Introduction 

The DRIP manager makes use of RabbitMQ to send and receive messages form other DRIP components. To familiarize your self with the consents of message brokers you can check this [tutorial](https://www.rabbitmq.com/getstarted.html). 

All DRIP components are developed using the RPC messaging pattern. This [tutorial](https://www.rabbitmq.com/tutorials/tutorial-six-python.html) shows how to develop message consumers based on the RPC messaging pattern. 

# Message 
All the components exchange messages using a `Message` specification. It is an open specification designed to curry invocation arguments and responses to and from the manager and components. It's implemented as a JSON document and contains the following fields: 

* **`creationDate`**: It is the creation date of the message in POSIX time (long)
* **parameters**: It's an array that contains a set of parameters which represent an invocation argument or a response 
* **parameter**: It has one mandatory field two mutually exclusive and two optional. The `name` field is mandatory and it represents the name of this parameter. The `url` and `value` are mutually exclusive and represent the contents or value of a parameter. If the actual value or content of the parameter is encapsulated in the message, then it should be represent in the `value` filed. If it is referenced on a third resource it should be represented on the `url` field. The `encoding` field is optional and is usually used to indicate  if the contents are in UTF-8 or Base64. We use Base64 to encapsulate binary files in a parameter while UTF-8 for text contents. Finally the attributes field is an optional key, value pair structure. It is used to add any kind of attributes which are relevant to the specific parameter.

## Example 
 


# Java Example
The main classes for a Java based DRIP component are: 
* `RPCServer`: This class is the component's entry point and is responsible for receiving and sending message to the DRIP manager via RabbitMQ 

* Consumer: This class handles the incoming messages and sends the response back to the manager. This class should **always** return a message to the message broker. If the message broker doesn't receive a response it will keep sending the manager's message believing that the message was never received by the consumer. Therefore, this class should implement exception handling which either resolves the exception or sends an error message back to the manager.

* Component: This is class implements the component's logic. It consumes the messages and generates a response. 

## RPCServer

This class contains the `main` method. It can be started in three modes: 
1. **Default:** If the `RPCServer` is started without any arguments it will load a default properties file called `provisioner.properties` and is located in `src/main/resources`. 
2. **Custom:** If the `RPCServer` is started with a file path argument, it will load that file as its properties file and read the properties it needs from there. 
3. **Test:** If the `RPCServer` is started with `test` and a path as an argument it will **not** connect to the RabbitMQ server, instead it will consume the JSON file specified by the path. This is meant for testing the component in the absence of the RabbitMQ server and DRIP manager

The properties file must contain the following properties: 
* `rabbitmq.host=<IP>` : this property tells the `RPCServer` where is the RabbitMQ server 

### Default mode
In the Default mode the `RPCServer`will load the `provisioner.properties` 

### Test mode
In the Test mode the `RPCServer` instantiates the consumer, reads the in JSON file and calls the `invokeComponent` method of the `Consumer`. The code looks like this:

```JAVA 
Consumer c = new Consumer();
byte[] encoded = Files.readAllBytes(Paths.get(args[1]));
String response = c.invokeComponent(new String(encoded, "UTF-8"));
```

