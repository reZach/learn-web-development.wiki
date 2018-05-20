In the context of the web, we have computers that are asking other computers for resources. In this exchange, we have two actors, a **client** and a **server**.

### The client
The client is the computer who is asking for data. The real-world example of this is when you go in your web browser and you search for "cheese curds." Your web browser asks the google server for search results for "cheese curds." 

*I was tempted to draw cheese curds, but I couldn't do the curds justice*.

### The server
When the server gets a request from the client, the server responds appropriately and returns what the client was asking for.

> This fundamental piece of information is a *huge* vulnerability when it comes to security on the web. We'll talk about this much later.

**But how do the client and server communicate this information?**

### TCP/IP
When a client requests information from a server over TCP/IP, a handshake is had between the client and server.
![tcp handshake](https://farm1.staticflickr.com/965/41501371594_16539d6ecf.jpg)

Like at the beginning of a good job interview, a *firm* handshake is necessary between the computers in order to establish confidence and trust.

Jokes aside, a handshake is performed between the server to establish reliable communication between the client and server. The reason why we establish reliable communication between the client and server has to do how **packets** are sent across the network and the behaviors of networks themselves. If we didn't establish reliable communication between the client and the server, some of the information we requested from a server, or sent from the client, might not get to the actor waiting for the data. Imagine searching on google for "cheese curds" and only getting parts of your google search. TCP is what ensures we get all the data we request.

![missing search](https://farm1.staticflickr.com/951/28350160858_cbb867724c.jpg)

*How would I know what a cheese curd looks like now??!*

> The details of the TCP handshake are more applicable to learn in a computer networking course. For a beginning web developer, it is important to understand that there is this "handshake" between a client and server rather than knowing the internals of how it works.

### What about the IP?
If TCP is a protocol, you guessed it - IP is a protocol too. IP stands for **internet protocol** and to spare details more suited for a networking course, contains information about the IP (networking address). The IP is a public address of a computer on a network. 

> We will discuss more about IP addresses when we talk about DNS later on.

Using TCP/IP allows you to send requests for data, or data back to a client, that is reliable.