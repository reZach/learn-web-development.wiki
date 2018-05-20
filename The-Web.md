### The internet

To first understand the web, we need to first understand the what the internet is. I want to first clear out the common misconception I feel many people have, the internet is *not* the websites you visit. 

**What do you mean?**

The internet is *not* google, nor is it contained in your web browser. Here's a nice definition of what the internet *actually* is:

> The Internet is the global system of interconnected computer networks (Wikipedia)

If you imagine in the image below, each black box is a computer and each red line is a connection between computers. This connection might be a physical link, or it might be wirelessly connected to each other. In any case, the computers that have a link can communicate to each other.

![the internet](https://farm1.staticflickr.com/965/27350530847_81a542da16_b.jpg)

The image is overly simplified, but this is a computer network.

Now, the internet is a connection of these computer networks. The internet are all of these connected computers that are able to talk to each other. 

### How do these computers talk to each other?
Computers can talk to each other many different ways, just like people can talk to each other in many different languages. When we are talking about the ways a computer can talk to other computers over a network, we are distinctly referring to which protocol a computer is using.

A **protocol** is a concrete set of rules of interaction. One of the protocols that computers have to talk to each other is called TCP/IP. There are many other protocols computers have, but we will be focusing on TCP/IP first. TCP/IP is a protocol that computers can use to talk to each other over the internet.

> I am purposely glossing over the internals of TCP/IP. It isn't as important right now to understand how this works right now - we'll get to that later.

### The www (world wide web)
The world wide web, or web for short, is a subset of the internet where computers communicate with one another over TCP/IP.

> It is common "network speak" to use the phrase "over" when discussing a protocol. ie. this information was passed **over** TCP/IP.

The communication that computers have over TCP/IP is an exchange of data. One computer will ask for data, and the other computer will give it to them. Generally, the information shared between computers on the web are webpages. To better understand this relationship and transfer of information, you'll need to head over to the next module.

[[Client - Server]]