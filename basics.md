# Basics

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

## HTML Content

TODO.

[django]: https://www.djangoproject.com/
[server]: https://www.wikiwand.com/en/Client%E2%80%93server_model
[http]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods
[html]: https://developer.mozilla.org/en-US/docs/Web/HTML
[status]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status