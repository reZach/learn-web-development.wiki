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

### What do computers say to each other over TCP/IP?
On the web, computers ask for resources through a URL over TCP/IP. This is the *true* definition of the web. URL stands for **uniform resource locator**, and it serves as a unique address by which a resource lives. No two resources can live on the same URL. 

The web is where you ask for resources on a URL (ie. www.facebook.com), and these resources (the webpage) are delivered over TCP/IP over the internet. The applications that make this all happen are web browsers, of which there are a few dominant players; Chrome, Safari, Firefox and Edge. 

**I hope you now know the difference between the internet and the web.**

*But wait, we still are not done, we have only begun!*

Let's better understand what happens when your web browser requests resources through a URL.

[[Client - Server]]