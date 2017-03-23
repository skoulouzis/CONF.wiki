# Introduction 

The DRIP manager makes use of RabbitMQ to send and receive messages form other DRIP components. To familiarize your self with the consents of message brokers you can check this [tutorial](https://www.rabbitmq.com/getstarted.html). 

All DRIP components are developed using the RPC messaging pattern. This [tutorial](https://www.rabbitmq.com/tutorials/tutorial-six-python.html) shows how to develop message consumers based on the RPC messaging pattern. 

Bellow there is a tutorial describing how to implement a DRIP components and what are the conventions. The source for the JAVA example described bellow can be found [here](https://github.com/skoulouzis/DRIP/tree/master/drip-component_example). Before moving any further it is important to read the following section describing the message specification used by all components.

# Message 
All the components exchange messages using a `Message` specification. It is an open specification designed to curry invocation arguments and responses to and from the manager and components. It's implemented as a JSON document and contains the following fields: 

* **`creationDate`**: It is the creation date of the message in POSIX time (long)
* **`parameters`**: It's an array that contains a set of parameters which represent an invocation argument or a response 
* **`parameter`**: It has one mandatory field two mutually exclusive and two optional. The `name` field is mandatory and it represents the name of this parameter. The `url` and `value` are mutually exclusive and represent the contents or value of a parameter. If the actual value or content of the parameter is encapsulated in the message, then it should be represent in the `value` filed. If it is referenced on a third resource it should be represented on the `url` field. The `encoding` field is optional and is usually used to indicate  if the contents are in UTF-8 or Base64. We use Base64 to encapsulate binary files in a parameter while UTF-8 for text contents. Finally the attributes field is an optional key, value pair structure. It is used to add any kind of attributes which are relevant to the specific parameter

This specification assumes that the producer and consumer know how the type and format of the invocation and response parameter in each `Message` 

## Message Example 
```JSON
{
  "creationDate": 1487002029722,
  "parameters": [
    {
      "url": null,
      "encoding": null,
      "value": "33000",
      "name": "input",
      "attributes": null
    },
    {
      "url": null,
      "encoding": "UTF-8",
      "value": "0.84\n0.735\n0.44\n0.211\n0.669\n0.683\n0.011\n0.435\n0.246\n0.006\n0.046\n0.214\n0.872\n0.206\n0.643\n0.289\n0.381\n0.05\n0.831\n0.835\n0.953\n0.119\n0.214\n0.412\n0.643\n0.714\n0.672\n0.929\n0.562\n0.216\n0.386\n0.309\n0.977\n0.281\n0.522\n0.393\n0.217\n0.002\n0.147\n0.755\n",
      "name": "input-file",
      "attributes": null
    },
    {
      "url": null,
      "encoding": "Base64",
      "value": "iVBORw0KGgoAAAANSUhEUgAAAkcAAAHsCAYAAAGvdznRAAAACXBIWXMAAA7EAAAOxAGVKw4bAAEDAElEQVR42uxdBUCTzxt+RoO0AgYCio2Y2EiYYGAnit31s9u/3d2dYHdiAgYqYismgphggdK1/337NhiwwYANtnGPjq/u7rt7773n3rvvQo3L5UJaSEayyU/8HAg5QkmUXJbfMNSkFZnf+O0eghBPyBm+4MvSuqjLkQshFecU9wzkBubJbwOOHbSdhiLa9wGW/dqB5sbpz7ixn8DRKVuoglaTh9w+nRyIUqqAHedB2r0Y7/FIjo7FoG4PEUqu85oBSiMkjXunkdi4Y9q1HdEsv0tNoW5ihoMhy6FmaI4XP1NQvYRq0RVS8SasgAK5OBJRU5ErkJggg==",
      "name": "input_image",
      "attributes": {
        "filename": "arch.png"
      }
    },
    {
      "url": "http://www.gutenberg.org/cache/epub/3160/pg3160.txt",
      "encoding": null,
      "value": null,
      "name": "text",
      "attributes": {
        "Author": "Homer",
        "Translator": "Pope,Alexander",
        "Language": "English"
      }
    },
    {
      "url": null,
      "encoding": "UTF-8",
      "value": "{\"2d13d708e3a9441ab8336ce874e08dd1\":\"Small\",\"8fcc1788d9ee462c826572c79fdb2a6a\":\"Small\",\"5e0add703c8a43938a39301f572e46c0\":\"Small\"}",
      "attributes": null
    }
  ]
}
```
 Note that even when adding a JSON document in a `value` field, it has to be tread as a string. That is all double quotes must be escaped. So as shown above the following JSON document: 
```JSON
  {"2d13d708e3a9441ab8336ce874e08dd1":"Small","8fcc1788d9ee462c826572c79fdb2a6a":"Small","5e0add703c8a43938a39301f572e46c0":"Small"}
```
if added in a value field should look like this: 
```JSON
"value": "{\"2d13d708e3a9441ab8336ce874e08dd1\":\"Small\",\"8fcc1788d9ee462c826572c79fdb2a6a\":\"Small\",\"5e0add703c8a43938a39301f572e46c0\":\"Small\"}"
```

# Java Example
The main classes for a Java based DRIP component are: 
* `RPCServer`: This class is the component's entry point and is responsible for receiving and sending message to the DRIP manager via RabbitMQ 

* Consumer: This class handles the incoming messages and sends the response back to the manager. This class should **always** return a message to the message broker. If the message broker doesn't receive a response it will keep sending the manager's message believing that the message was never received by the consumer. Therefore, this class should implement exception handling which either resolves the exception or sends an error message back to the manager.

* Component: This is class implements the component's logic. It consumes the messages and generates a response. 

## RPCServer
This class contains the `main` method. In general there is no need to modify this class. It may be used as is to connect to the RabbitMQ server. However it can be started in three modes: 
1. **Default:** If the `RPCServer` is started without any arguments it will load a default properties file called `provisioner.properties` and is located in `src/main/resources`. 
2. **Custom:** If the `RPCServer` is started with a file path argument, it will load that file as its properties file and read the properties it needs from there. 
3. **Test:** If the `RPCServer` is started with `test` and a path as an argument it will **not** connect to the RabbitMQ server, instead it will consume the JSON file specified by the path. This is meant for testing the component in the absence of the RabbitMQ server and DRIP manager

The properties file must contain the following properties: 
* `rabbitmq.host=<IP>` : this property tells the `RPCServer` where is the RabbitMQ server 

### Default mode
In the Default mode the `RPCServer` will load the `provisioner.properties` located in the classpath. The code looks like this:
```JAVA 
String resourceName = "provisioner.properties";
ClassLoader loader = Thread.currentThread().getContextClassLoader();
try (InputStream resourceStream = loader.getResourceAsStream(resourceName)) {
    prop.load(resourceStream);
} catch (IOException ex) {
    Logger.getLogger(RPCServer.class.getName()).log(Level.SEVERE, null, ex);
}

```

### Custom mode
In Custom mode the `RPCServer` will load the properties file specified in the 1st argument: 
```JAVA 
try {
    prop.load(new FileInputStream(args[0]));
} catch (IOException ex) {
    Logger.getLogger(RPCServer.class.getName()).log(Level.SEVERE, null, ex);
}
```  

### Test mode
In the Test mode the `RPCServer` instantiates the consumer, reads the in JSON file and calls the `invokeComponent` method of the `Consumer`. The code looks like this:

```JAVA 
Consumer c = new Consumer();
byte[] encoded = Files.readAllBytes(Paths.get(args[1]));
String response = c.invokeComponent(new String(encoded, "UTF-8"));
```

In all modes except Test the `RPCServer` will attempt to attempt to connect with the RabbitMQ server with the following code: 
```JAVA 
ConnectionFactory factory = new ConnectionFactory();
factory.setHost(HOST);
factory.setPassword("guest");
factory.setUsername("guest");
factory.setPort(AMQP.PROTOCOL.PORT);
try (Connection connection = factory.newConnection()) {
    Channel channel = connection.createChannel();
    //We define the queue name 
    channel.queueDeclare(RPC_QUEUE_NAME, false, false, false, null);
    //Set our own customized consummer 
    Consumer c = new Consumer(channel);
    //Start listening for messages 
    channel.basicConsume(RPC_QUEUE_NAME, false, c);

    //Block so we don't close the channel
    while (true) {
        try {
            Thread.sleep(100);
        } catch (InterruptedException _ignore) {
        }
    }

} catch (IOException | TimeoutException ex) {
    Logger.getLogger(RPCServer.class.getName()).log(Level.SEVERE, null, ex);
}
```

## Consumer
This class extends the DefaultConsumer which is provided by the RabbitMQ java client. This class implements a  `handleDelivery` callback method which is where the message comes in from the manager and where the response goes out. This method is responsible for creating the reply properties which tells us where to reply and which id to use. The code looks like this: 
```JAVA 
@Override
public void handleDelivery(String consumerTag, Envelope envelope, AMQP.BasicProperties properties, byte[] body) throws IOException {
    //Create the reply properties which tells us where to reply, and which id to use.
    //No need to change anything here 
    AMQP.BasicProperties replyProps = new AMQP.BasicProperties.Builder()
            .correlationId(properties.getCorrelationId())
            .build();

    String response = "";
    try {
        //The queue only moves bytes so we need to convert them to stting 
        String message = new String(body, "UTF-8");
        response = invokeComponent(message);
    } catch (JSONException | IOException ex) {
        response = ex.getMessage();
        Logger.getLogger(Consumer.class.getName()).log(Level.SEVERE, null, ex);
    } finally {
        //We send the response back. No need to change anything here 
        channel.basicPublish("", properties.getReplyTo(), replyProps, response.getBytes("UTF-8"));
        channel.basicAck(envelope.getDeliveryTag(), false);
    }
}
```

There is no need to modify the `handleDelivery` method as long the invocation of the component is implemented in the `invokeComponent` method.

The `invokeComponent` should be modified to extract and modify the invocation parameters contained in the message. This method should also take the output of the component convert it to response parameters and create a response message. An example of a `invokeComponent` looks like this:

```JAVA 
public String invokeComponent(String message) throws JSONException, IOException {
    JSONObject messageJson = new JSONObject(message);
    Date creationDate = getMessageCreationDate(messageJson);
    Logger.getLogger(Consumer.class.getName()).log(Level.INFO, "Message was created at: {0}", creationDate);

    JSONArray parameters = messageJson.getJSONArray("parameters");
    int input = getInputInteger(parameters);
    ....
    Component component = new Component(input, inputTextFile, inputBinFile, book);
     String response;
    try {
        ExampleResult result = component.run();
        response = createMessage(result);
    } catch (Exception ex) {
        response = ex.getMessage();
        Logger.getLogger(Consumer.class.getName()).log(Level.SEVERE, null, ex);
    }
    return response;
}
```
## Component

This class should contain the application logic. It should not be concerned with send and receiving messages. This functionality should be implemented by the `RPCServer` and the consumer. 