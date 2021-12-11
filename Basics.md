Hello! If you have no idea what you're doing, this is the place for you.

What is **hknweb**? It is a *web application* (or *web server*) based on the [Django web framework][django].

What's a web application?

## Web 101

![web server-client diagram (client requests / server responses)](https://mdn.mozillademos.org/files/8659/web-server.svg)

Source: https://developer.mozilla.org/en-US/docs/Learn/Common_questions/What_is_a_web_server

A *web server* is a program, designed with most input / output over the Internet, rather than through the command-line (terminal) or through a graphical interface. It is named a [*server*][server] because often, we run web server software on very few computers, but handle thousands of people at once (*clients*).

As an example, the HKN website ([hkn.eecs.berkeley.edu](https://hkn.eecs.berkeley.edu)) gets around 2,500 every week, mostly students accessing the exam archives.

### Languages

How do we write a web server? It can be written in any language with access to network input / output (I/O), but many developers and companies choose *scripting* languages, like Python and Ruby, for very specific reasons:

- **No compilations**: create new features faster without compiling
- **Flexibility**: looser typing usually entails faster coding
- **Loose latency requirements**: the slowness of Python (vs. C) is dwarfed by the time spent transferring data on the internet
- **Excellent package managers**: high-quality libraries are easily installed with new projects, making code reuse easier

In very specific circumstances, a compiled language like Java, C++, Rust, or Go may be preferable:
- **Extreme demand for performance**: handling billions of users, like Google
- **Power consumption**: faster programs consume less power, and take less money on power
- **Large teams**: stronger safety features make working together easier / bugs less frequent
- **Security**: compiled languages are very difficult to reverse-engineer; Python and Javascript must execute on text scripts, and are simpler to de-obfuscate

### Concepts

A web server, conceptually, is quite simple:

- Input: HTTP URL (https://hkn.eecs.berkeley.edu/exams/course/CS/162) + header (options) + body (data)
- Output: HTML content (web page)

While the exact nature of a network request is [CS 168](http://cs168.io) material, the important acronyms are:
- [HTTP][http]: transfers data, specifically web pages, between computers
- [HTML][html]: describes the syntax of a web page

Our web server gets three kinds of data in an HTTP *request*, our input:
- **Endpoint**: the URL. Our website ignores the `hkn.eecs.berkeley.edu` (which is used for IP resolution), and focuses on the *route* after it: `/exams/course/CS/162`. With text parsing, it can find what *resource* the request wants (the list of 162 exams) and *route* the request to the exam *handler*, which is usually just a function specifically for exam requests.
- **Verb**: the action. For most tasks, this is the HTTP verb `GET`. However, for tasks like form submissions, other verbs like `POST` and `PUT` might describe the task better.
- **Data**: the data to transfer. For `GET`s, this is empty, but for form submissions, this contains the actual data (encoded as text).

Once it gets this data, it can return an HTTP *response*, our output:
- [**Status**][status]: describes if the request is good, and the operation worked. Is 200 if OK, 404 if Not Found (i.e. your URL is wrong, you dun goofed), 500 if there was an Internal Server Error (we dun goofed). 
- **Data**: the data to transfer. This usually contains the web page file, encoded as text, but may also be PDFs, images, or any other file squished into a byte stream.

That's the basics of a web server. All of the code we write (Python) revolves around this: what data is requested, and how we should respond. Django exists because so much of this is common to all web servers, and it handles the messy bits: reconstructing the request from a raw text stream, accessing databases, generating HTML pages, flattening a Python request object back into a raw text stream, sending it over the network.

So how do I make a web page?

## HTML

Recommended reading: [MDN Learn HTML](https://developer.mozilla.org/en-US/docs/Learn/HTML),
[Django templates][dj-templates].

HTML is short for *Hypertext Markup Language*, which means it's basically fancy text.

How fancy? A normal (basic) HTML page looks like this:

```html
<html>
<head>
  <meta charset="utf-8">
  <title>Page Title</title>
</head>
<body>
  <h1>Major title</h1>
  <p>Hello fren</p>
  <h2>Minor title</h2>
  <p>But why tho</p>
</body>
</html>
```

HTML organizes text so web browsers can *render* pages properly. If not structured correctly, browsers
will guess what it should look like, but sometimes they get it wrong:

<blockquote class="twitter-tweet" data-lang="en"><p lang="en" dir="ltr">gru makes a website <a href="https://t.co/Q3DG3FT6At">pic.twitter.com/Q3DG3FT6At</a></p>&mdash; S&#39;poopy Watercolour (@SWatercolour) <a href="https://twitter.com/SWatercolour/status/975409886514372610?ref_src=twsrc%5Etfw">March 18, 2018</a></blockquote>

![gru makes a website](https://pbs.twimg.com/media/DYlaHCoW0AEmiiX.jpg)

I've edited this shamelessly from [MDN](https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML/Getting_started):

> ## Anatomy of an HTML
> Let's explore our paragraph element a bit further:
>
> ![<p>my cat is very grumpy</p>](https://mdn.mozillademos.org/files/9347/grumpy-cat-small.png)
>
> The main parts of our element are:
>   - The opening tag: the element name (in this case, p), wrapped in angle brackets. This marks the start of an element (where the start of the paragraph is).
>   - The closing tag: the same as the opening tag, but with a `/` forward slash. This marks the end of an element (where the end of the paragraph is). Forgetting a closing tag is a common beginner error and can lead to strange results.
>   - The content: the content of the element (in this case, just text).
>   - The element: the whole shebang (opening tag + content + closing tag).

There are various tags for different kind of content:
- Text (`<p>`)
- Headers (`<h1> ... <h6>`)
- Links (`<a href="link">`)
- Images (`<img src="link">`)
- Emphasized `<em>` / strong `<strong>` text
- Lists (unordered: `<ul>`, ordered: `<ol>`) and their items (`<li>`)
- Tables `<table>`, table rows `<tr>`, table headers `<th>`, and data `<td>`

Even tags that do nothing: `<div>`, `<span>`.
Why would you want to do nothing?

## CSS

CSS stands for Cascading Style Sheets. They are styles used for formatting HTML, and specifically they can *cascade*: elements pass on their styles to nested elements.

CSS is too complex to discuss here, but understand that it can be applied to an element like so:

```html
<style>
p {
  visibility: hidden;
}
</style>
<p>Testing please ignore</p>
```

CSS can be included *inline* in HTML with the `<style>` tag, or *linked* in a separate file:
```html
<link rel="stylesheet" href="/styles/main.css">
```

It can apply to HTML elements three ways:
- *Tags*: applies to an entire group of tags, like `p` or `table`.
- *Class*: applies to all elements with a specific *class*
- *ID*: applies to a single element with a specific *ID*

Adding an element to a class looks like this:

```html
<style>
.spooky {
  visibility: hidden;
}
</style>
<p class="spooky">Testing please ignore</p>
```

Specifying an element with an id looks like this:

```html
<style>
#spooky {
  visibility: hidden;
}
</style>
<p id="uniquely_spooky">Testing please ignore</p>
```

So how do we add a style to a bunch of nearby elements, without giving it an unnecessary tag like `<p>`?

Use a `<div>` for a large block:
```html
<div class="spooky">
  <p>Testing please ignore</p>
  <p>But why tho</p>
</div>
```

or `<span>` for a single line:
```html
<span class="spooky"><p>Testing please ignore</p></span>
```

### hknweb specifics

#### Django templates

Our website uses a very particular flavor of HTML, [Django templates][dj-templates].
They are essentially HTML, but with extra syntax using `{}`:

```html
{% if user.is_special %}
  <p>{{user.name}}</p>
{% endif %}
```

They allow us to manipulate and generate HTML, using Python *context* (a dictionary, passed into the [render][dj-render] function in a view) to run `{% fn %}` template logic and `{{value}}` substitutions.

See the full [Django template reference][dj-template-ref] for more.

#### Tachyons CSS

***Disclaimer**: we encourage you to design your pages using Tachyons, but if this is too difficult conventional CSS is okay. There is a [verbose version](https://github.com/tachyons-css/tachyons-verbose) with more human-readable style names.*

We picked a CSS library named [Tachyons][tachyons], which actually tries to stay away from CSS class cascading and CSS file imports.

While most conventional CSS encourages adding a custom class (`class='header-main'`) for each element you style,
and tries to encourage reuse, it does tend to run into the issue of spooky CSS interactions due to cascading precedence rules. Basically, the Gru comic happens, but because there's a lot of CSS separation and multiple inheritance it becomes hard to track down the problematic CSS.

Tachyons encourages specifying CSS classes in the HTML, which means content and style are in the same place, so effects are obvious, and Tachyons makes its styles hyper-targeted, so they cascade minimally.

[django]: https://www.djangoproject.com/
[server]: https://www.wikiwand.com/en/Client%E2%80%93server_model
[http]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods
[html]: https://developer.mozilla.org/en-US/docs/Web/HTML
[status]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status
[dj-templates]: https://docs.djangoproject.com/en/2.2/topics/templates/
[dj-render]: https://docs.djangoproject.com/en/2.2/topics/http/shortcuts/#render
[tachyons]: https://tachyons.io/
[dj-template-ref]: https://docs.djangoproject.com/en/2.2/ref/templates/language/