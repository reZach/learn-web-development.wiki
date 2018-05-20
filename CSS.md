If HTML is the guts of the webpage, the CSS is the flair. CSS is what makes pages look good.

![sample css](https://farm1.staticflickr.com/955/28365937828_84a7410acf_b.jpg)

> A good example of CSS done right is Stack Overflow - the place you'll likely end up at when you have questions about CSS.

### What does CSS stand for?
CSS stands for **cascading style sheets**. CSS are visual styles that are applied to HTML elements. CSS can change any number of things, from font sizes to colors to margin to visibility to even animations! What separates a good site from a great site is great CSS.

> Using CSS effectively ties into understanding UX design - which we will cover later on.

**But what does the *cascading* piece mean?**

To understand what we mean when we say cascading style sheets, we first need to understand how CSS is loaded within the HTML.

### Loading CSS in HTML
We can load CSS in one of two ways in HTML, in a `<style>` tag or with inline styles. Let's grab our original example of the HTML page and include some internal CSS with a `<style>` tag as this is the most basic way to include CSS in our HTML.

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>My webpage</title>
    <style>
      p {
        color: red;
        background-color: black;
      }
    </style>
  </head>
  <body>
    <p>Hello world</p>
  </body>
</html>
```

This is how the above HTML looks in a browser

![simple css](https://farm1.staticflickr.com/944/27369021187_875cb83381.jpg)

We used a **selector**, `p` to target all paragraph tags and change their color and background-color **properties**. But, what if we changed the css around a little bit to this.

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>My webpage</title>
    <style>
      p {
        color: red;
        background-color: black;
      }
      p {
        color: yellow;
      }
    </style>
  </head>
  <body>
    <p>Hello world</p>
  </body>
</html>
```

**What would our page look like now?** Can you picture it?

![cascading css](https://farm1.staticflickr.com/823/28366725558_2a796d645f.jpg)

CSS cascades, that is, the most-recently parsed property applied to a selector will be used.

> There *is* a way to get around this, but it is a code smell and is considered bad practice. I'm not going to even mention how to do it.

### Selectors
I've mentioned this a few times, but let me formally define a selector now. A selector is an identifier that ties to an element or any number of elements within the HTML. The `p` selector I've used up above will target all `<p>` tags. Likewise a `body` selector will target the `<body>` tag. Using selectors, we can organize the CSS we write. 

> We will explore more selectors as we progress through the modules.

### What about inline styles?
Considered a bad practice, there *are* unique cases why you'd want to include CSS inline. Inline CSS differs from CSS included in a `<style>` tag because inline CSS only applies to the given element (and *not* over all elements that match the selector on a given page). Here's how inline CSS looks.

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>My webpage</title>
    <!-- We no longer need a <style> tag here! -->
  </head>
  <body>
    <p style="color:red;background-color:yellow;">Hello world</p>
  </body>
</html>
```

Our page still looks the same if we use inline or include CSS with a `<style>` tag.

> You also notice the `<!-- comment -->` that is in the `<head>` tag. This is a HTML comment. HTML comments won't be rendered in the webpage.

### Growing in style
Obviously, the webpages we visit are not as hideous as the one I designed. You can imagine however, that the webpages that look good must have *a lot* of CSS - and you are right. These websites use CSS frameworks that simplify the time it takes to create a consistent (and good) design. We'll touch on these later, but for now it's important to know they are out there. We will touch on how we would include CSS from a CSS framework later on.

### On we go
CSS and HTML can give us a webpage with flair, but the webpages we visit are interactive. We see modals, tooltip textboxes, videos that play when we click on them - what gives this to us? Javascript. 

Javascript is a beast unto itself, so we'll tread lightly into this ecosystem next.

[[Javascript]]