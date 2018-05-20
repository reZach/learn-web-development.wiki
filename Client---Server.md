In the context of the web, we have computers that are asking other computers for resources. In this exchange, we have two actors, a **client** and a **server**.

### The client
The client is the computer who is asking for data. The real-world example of this is when you go in your web browser and you search for "cheese curds." Your web browser asks the google server for search results for "cheese curds." 

*I was tempted to draw cheese curds, but I couldn't do the curds justice*.

### The server
When the server gets a request from the client, the server responds appropriately and returns what the client was asking for.

> This fundamental piece of information is a *huge* vulnerability when it comes to security on the web. We'll talk about this much later.

**But how do the client and server communicate this information?**

### TCP/IP
When a client requests information from a server over TCP/IP, a handshake is had.
![tcp handshake](https://farm1.staticflickr.com/965/41501371594_16539d6ecf.jpg)

Like at the beginning of a good job interview, a *firm* handshake is necessary between the computers. 

Jokes aside, a handshake is performed between the server to establish reliable communication between the client and server. The reason why we establish reliable communication between the client and server has to do how **packets** across the network are sent. Without diving too deep into this, 