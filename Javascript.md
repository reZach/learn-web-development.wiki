### The down and dirty
- Javascript is *not* Java. 
- Javascript is an interpreted language.
- Javascript is *the* language of the web.

And let's not forget the famous:
> "Any application that can be written in Javascript, will eventually be written in Javascript" - Atwood's Law

### Where do we begin?
Frankly, it's a little challenging picking a starting point when the scope of Javascript is so pervasive right now, and still growing. Let's start with a simple example of executing Javascript on our webpage. To include Javascript on a webpage, stick it within `<script>` tags.

*We are going to use two of the easiest ways to interact with Javascript on a webpage. However, these are almost never seen in a production environment.*

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>My webpage</title>
  </head>
  <body>
    <script>
      var value = prompt("What is your name?");
      alert("You entered: " + value);
    </script>
  </body>
</html>
```

The following are examples of what this code looks like when you view the webpage.

![javascript prompt](https://farm1.staticflickr.com/946/42199510752_5a879cd60f_b.jpg)

![javascript alert](https://farm1.staticflickr.com/977/28373098908_b93c5fa29b_b.jpg)

As you can see in the above example, we are able to interact with the user with Javascript we executed on the page.

### Basic Javsacript rules apply
You can create variables. You can write functions. You can create objects. You can do all of these things in the Javascript you write on a web page.

**But Javascript can do more.**

What makes Javascript so powerful on the web is it's ability to interact with the **document**. The document is an interface to the HTML document that's being displayed. The document exposes many properties and events you can manipulate with Javascript. You can attach event listeners to pull the location of the mouse, view the page's cookies as well as dynamically add or remove certain elements from the document.

Take for example this HTML page. We are using the `getElementById()` method on the `document` object in order to select the `<div>` tag by it's `id` attribute and change the inner HTML of that tag to "Better text." 

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>My webpage</title>
  </head>
  <body>
    <div id="me">Sample text</div>
    <script>
      document.getElementById("me").innerHTML = "Better text";
    </script>
  </body>
</html>
```

The above webpage looks like this after it is viewed:

![change inner html](https://farm1.staticflickr.com/961/28395050418_cb6a593cf9.jpg)

As you can see from the above example, using Javascript can alter our page in dynamic ways. But **we haven't even touched the surface of what Javascript can do**.

> We will continue to explore how you can use Javascript in a webpage.