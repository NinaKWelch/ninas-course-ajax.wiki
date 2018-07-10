## What is AJAX?

**AJAX** stands for _Asynchronous JavaScript And XML_. In a nutshell, it is the use of the XMLHttpRequest object to communicate with servers. It can send and receive information in various formats, including **JSON**, **XML**, **HTML**, and text files. AJAX’s most appealing characteristic is its "asynchronous" nature, which means it can communicate with the server, exchange data, and update the page without having to refresh the page.

The two major features of AJAX allow you to do the following:

- Make requests to the server without reloading the page
- Receive and work with data from the server

##  How to make an HTTP request

In order to make an HTTP request to the server with JavaScript, you need an instance of an object with the necessary functionality. This is where [XMLHttpRequest](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest) comes in.

The constructor `XMLHttpRequest()` initialises an XMLHttpRequest. It must be called before any other method calls.

This interface also inherits properties of `XMLHttpRequestEventTarget` and of `EventTarget`.



## Links

- [Ajax](https://developer.mozilla.org/en-US/docs/Web/Guide/AJAX/Getting_Started)
- [Using XMLHttpRequest](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/Using_XMLHttpRequest)
- [New Tricks in XMLHttpRequest2](https://www.html5rocks.com/en/tutorials/file/xhr2/)