# Introduction 

The DRIP manager makes use of RabbitMQ to send and receive messages form other DRIP component. To familiarize your self with the consents of message brokers you can check this [tutorial](https://www.rabbitmq.com/getstarted.html). 

All DRIP components are developed using the RPC messaging pattern. This [tutorial](https://www.rabbitmq.com/tutorials/tutorial-six-python.html) shows how to develop message consumers for the DRIP suite. 

# Java Example
The main classes for a Java based DRIP component are: 
* RPCServer: This class is responsible for receiving and sending message to the DRIP manager via RabbitMQ 
* Consumer: This class handles the incoming messages and sends the response back to the manager. This class should **always** return a message to the message broker. If the message broker doesn't receive a response it will keep sending the manager's message believing that the message was never received by the consumer. Therefore, this class should implement exception handling which either resolves the exception, or sends an error message back to the manager.
* Component: This is class implements the component's logic. It consumes the messages and generates a response. 
