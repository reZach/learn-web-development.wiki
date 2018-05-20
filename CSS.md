If HTML is the guts of the webpage, the CSS is the flair. CSS is what makes pages look good.

![sample css](https://farm1.staticflickr.com/955/28365937828_84a7410acf_b.jpg)

> A good example of CSS done right is Stack Overflow - the place you'll likely end up at when you have questions about CSS.

### What does CSS stand for?
CSS stands for **cascading style sheets**. CSS are visual styles that are applied to HTML elements. CSS can change any number of things, from font sizes to colors to margin to visibility to even animations! What separates a good site from a great site is great CSS.

> Using CSS effectively ties into understanding UX design - which we will cover later on.

** But what does the *cascading* piece mean?

To understand what we mean when we say cascading style sheets, we first need to understand how CSS is loaded within the HTML.

### Loading CSS in HTML
We can load CSS in one of three ways in HTML, in a `<style>` tag, internal or with inline styles. Let's grab our original example of the HTML page and include some internal css as this is the most basic way to include CSS in our HTML

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>My webpage</title>
    <style>

    </style>
  </head>
  <body>
    <p>Hello world</p>
  </body>
</html>
```