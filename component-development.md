# Introduction 

The DRIP manager makes use of RabbitMQ to send and receive messages form other DRIP components. To familiarize your self with the consents of message brokers you can check this [tutorial](https://www.rabbitmq.com/getstarted.html). 

All DRIP components are developed using the RPC messaging pattern. This [tutorial](https://www.rabbitmq.com/tutorials/tutorial-six-python.html) shows how to develop message consumers based on the RPC messaging pattern. 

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
      "value": "0.84\n 0.735\n 0.44\n 0.211\n 0.669\n 0.683\n 0.011\n 0.435\n 0.246\n 0.006\n 0.046\n 0.214\n 0.872\n 0.206\n 0.643\n 0.289\n 0.381\n 0.05\n 0.831\n 0.835\n 0.953\n 0.119\n 0.214\n 0.412\n 0.643\n 0.714\n 0.672\n 0.929\n 0.562\n 0.216\n 0.386\n 0.309\n 0.977\n 0.281\n 0.522\n 0.393\n 0.217\n 0.002\n 0.147\n 0.755\n 0.745\n 0.074\n 0.032\n 0.844\n 0.636\n 0.74\n 0.473\n 0.539\n 0.032\n 0.268\n 0.736\n 0.232\n 0.278\n 0.309\n 0.143\n 0.171\n 0.491\n 0.55\n 0.087\n 0.723\n 0.274\n 0.757\n 0.263\n 0.09\n 0.563\n 0.747\n 0.935\n 0.493\n 0.108\n 0.448\n 0.128\n 0.498\n 0.691\n 0.791\n 0.499\n 0.474\n 0.045\n 0.338\n 0.754\n 0.838\n 0.758\n 0.8\n 0.055\n 0.798\n 0.517\n 0.619\n 0.055\n 0.803\n 0.467\n 0.47\n 0.842\n 0.294\n 0.977\n 0.211\n 0.513\n 0.282\n 0.147\n 0.219\n 0.445\n 0.157\n\n",
      "name": "input-file",
      "attributes": null
    },
    {
      "url": null,
      "encoding": "Base64",
      "value": "iVBORw0KGgoAAAANSUhEUgAAAkcAAAHsCAYAAAGvdznRAAAACXBIWXMAAA7EAAAOxAGVKw4bAAEDAElEQVR42uxdBUCTzxt+RoO0AgYCio2Y2EiYYGAnit31s9u/3d2dYHdiAgYqYismgphggdK1/337NhiwwYANtnGPjq/u7rt7773n3rvvQo3L5UJaSEayyU/8HAg5QkmUXJbfMNSkFZnf+O0eghBPyBm+4MvSuqjLkQshFecU9wzkBubJbwOOHbSdhiLa9wGW/dqB5sbpz7ixn8DRKVuoglaTh9w+nRyIUqqAHedB2r0Y7/FIjo7FoG4PEUqu85oBSiMkjXunkdi4Y9q1HdEsv0tNoW5ihoMhy6FmaI4XP1NQvYRq0RVS8SasgAK5O/U9bL28e850j9Yz83BahSkhUcfB4SJ4f5rNll03voziNHhpmamvqQVQiCIIjSRJ06dZ4mra328uXLmpIcUXMzU6/QVwFqfn5+LUeMGr39W2ScVuyUbTIxdU1ptfg8UkEWn7sEXzvtO290KzUVldCVN25MW9kneBpZhiAIgiiNPHv2TLdYfa3WsmVLv5fPnqYRcmZmZt4+Pj70zi0XGBsb37xx40YzoAXQhwa+EwRBEAQ31ChJHHFdSA8ePDBkPChuN+Ht7W1GSUkQBEEQRH6RJI4CAwP1yBQEQRAEQZRWuB4jPp+f+P+eI4IgCIIgiNLKkydP6rVv3/7C48ePDbjjP8QR92l/YmIin/tL5iIIgiAIoiTD9RQZGBg8Tj2t0R/i6MOHD5WrVq367uDBg/2aN29+ncxGEARBEERJhBu3PHTo0F1fv34tl/r8H+KoUqVKH9+/f19l6tSpq5ycnGadOHGiu5SUVAKZkCAIgiCIksLy5ctn1KxZ8+W7d++qpv8t0zFHq1atmhoeHq7ctGnTW9x7uKVLl84mUxIEQRAEURKYMWPG8sx+y3JAtrKycjg3g3ZsbKwMmZEgCIIgiOJIcHCwZo8ePY736dPn8KRJk9b+zX22vlaTkZGJTX28bNmymUpKSr/Gjh3rRgO3CYIgCIKQNLgB1gsWLJi3ffv2EVu3bh159epVk+xem6tP+WfOnLkseX/btm1Wc+fOXezs7GzPDWqi5CAIgiAIoijYsmXLKAcHh0VcJ86QIUN2zxeTU3/yPM+RlZXVNm5LPj537pzF9OnTVwQEBOin/iwuLCxMxcjIyH/evHkLBg8evIeSkCAI7uvYvXv3DuL2IyIiymT1Cr9///4HUs/iP2jQoL379u0b+LcwVFRUwn7+/KmafMwNvqxWrVpQduLHfZRib2/vnHxsY2OzydXVdVx2W62pj7Pbyz5u3DjXTZs22SQfcw3PWbNmOWXn2qCgoGrc18bJx6qqqj+5svdv1w0cOHBfcjpwcHbl7JudMLk1L01MTK4mH9evX/9R8lwxWcFdw12bfHzmzJnOXbp0OZ2dME+fPt2lc+fOZ5KPueu46/92HWcbzkbJx1w8ufhmJ0wuTbi0yWv+49KDS5fc5D8uH3D5ITvXcmFyYec1/3H5ncv3ucl/3HOW0WDn9HBpyaVpbvLfo0eP6nOf4Scfjxo1agu35bVs+h8uPl1dfhHA1QAAAABJRU5ErkJggg==",
      "name": "input_image",
      "attributes": {
        "filename":"arch.png"
      }
    },
    
    {
      "url": "http://www.gutenberg.org/cache/epub/3160/pg3160.txt",
      "encoding": null,
      "value": null,
      "name": "text",
      "attributes": {
        "Author":"Homer",
        "Translator":"Pope, Alexander",
        "Language":"English"
      }
    }
  ]
}

```
 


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

