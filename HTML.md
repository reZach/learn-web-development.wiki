HTML is the guts of the information that is sent from server to client. But, what exactly *is* HTML?

### HTML is the structure
HTML (hypertext markup language) is the necessary *markup* to tell your browser how to render the page. In fact, each browser can render the markup in its own way. Most browsers render the content in the same way, with the seldom times Internet Explorer doesn't. 

> Internet Explorer works, but you'll hear many gripes from others as you develop and test your webpage on Internet Explorer, *especially* when you are writing specific CSS.

**What do you mean by "markup"?**

HTML is a language that is denoted by **tags**. Tags can contain other tags, information, or contain nothing within them at all. The simplest of HTML pages looks like this:

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>My webpage</title>
  </head>
  <body>
    <p>Hello world</p>
  </body>
</html>
```

Here's an explanation of the above code. `<!DOCTYPE html>` says to the web browser that this content is html. The `<html>...</html>` tags denote the content of the actual web page. Think of this tag as the container around all of the other tags on your webpage. The `<head>` tag contains tags that aren't visible to the user on the page. Things you would stick in the `<head>` tag are the title of the web page, as well as the character set. `<meta charset="utf-8" />` sets the characters on your page with the utf-8 encoding. This line is the de-facto standard. Use it. The `<body>...</body>` tags hold all the visible pieces of your webpage. The `<p>` tag is a paragraph tag and is commonly used to render paragraphs of content.

When viewed, this is the above code in a web browser:
![simple webpage](https://farm1.staticflickr.com/956/28364881828_6f360292ef_b.jpg)

> It looks great, doesn't it?

### Tags
The tags themselves in HTML can either be closed or self-closing. You will notice the `<p>` tag, it has a matching `</p>` tag. Most of the tags in HTML are closed tags, you must include a beginning and an end - anything in between will exist in that tag. Self-closing tags look like the `<meta />` tag above. 

There is no hard and fast rule which tags are closed or self-closing - you will easily pick up and remember them as you familiarize yourself with HTML.

### The down-low
In short, when a client asks a server for a web page, the server sends us HTML which tell the browsers (our client machines) how to render a given webpage. The content of the HTML is what the user sees. We could obviously improve our design a bit; let's look next at CSS and how we can make that happen.

[[CSS]]