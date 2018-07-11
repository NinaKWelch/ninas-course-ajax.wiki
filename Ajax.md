## What is AJAX?

**AJAX** stands for _Asynchronous JavaScript And XML_. 

In a nutshell, it is the use of the [XMLHttpRequest](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest) object to communicate with servers. It can send and receive information in various formats, including **JSON**, **XML**, **HTML**, image files, text files etc. 

AJAX’s most appealing characteristic is its "asynchronous" nature, which means it can communicate with the server, exchange data, and update the page without having to refresh the page.

The two major features of AJAX allow you to do the following:
- Make requests to the server without reloading the page
- Receive and work with data from the server

##  How to make an HTTP request

The constructor initialises an XMLHttpRequest (it must be called before any other method calls).

```
const asyncRequestObject = new XMLHttpRequest();
```

This interface also inherits properties of [XMLHttpRequestEventTarget](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequestEventTarget) and of [EventTarget](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget).

There are a number of methods that are available to the object. One of the most important is the [open](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/open) method.

```
asyncRequestObject.open('GET', 'https://unsplash.com');
```

### Handling Success

To send the request, we need to use the [send](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/send) method with [onload](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequestEventTarget/onload) property to handle the successful response of an XHR request. 

```
function handleSuccess () {
    // in the function, the `this` value is the XHR object
    // this.responseText holds the response from the server

    console.log( this.responseText ); // the HTML of https://unsplash.com/
}

asyncRequestObject.onload = handleSuccess;
asyncRequestObject.send();
```
### Handling Errors

`Onload` is called when the response is successful. If something happens with the request and it can't be fulfilled, then we need to use the [onerror](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequestEventTarget/onerror) property. 

```
function handleError () {
    // in the function, the `this` value is the XHR object
    console.log( 'An error occurred' );
}

asyncRequestObject.onerror = handleError;
```

### The Full Request

Here is the complete request:

```
function handleSuccess () { 
  console.log( this.responseText ); 
// the HTML of https://unsplash.com/}

function handleError () { 
  console.log( 'An error occurred \uD83D\uDE1E' );
}

const asyncRequestObject = new XMLHttpRequest();
asyncRequestObject.open('GET', 'https://unsplash.com');
asyncRequestObject.onload = handleSuccess;
asyncRequestObject.onerror = handleError;
asyncRequestObject.send();
```

### XHR Usage Review

There are a number of steps you need to take to send an HTTP request asynchronously with JavaScript.

To Send An Async Request
- create an XHR object with the `XMLHttpRequest` constructor function
- use the `.open()` method - set the HTTP method and the URL of the resource to be fetched
- set the `.onload` property - set this to a function that will run upon a successful fetch
- set the `.onerror` property - set this to a function that will run when an error occurs
- use the `.send()` method - send the request

To Use The Response
- use the `.responseText` property - holds the text of the async request's response

***

## AJAX with jQuery

jQuery's `ajax()` method is used to handle all asynchronous requests. The most common way to use `ajax()` method is with javaScript configuration object, since everything can be set inside the configuration object.

```
$.ajax(<just a configuration object>);
```

### Making an Ajax Call

A simple Ajax request would look like this:

```
$.ajax({
    url: 'https://swapi.co/api/people/1/'
});
```

Just like setting up an XHR object, the response is handled separately with a `.done()` method. We pass the .done() method a function that will run when the Ajax call is done.

```
function handleResponse(data) {
    console.log('the ajax request has finished!');
    console.log(data);
}

$.ajax({
    url: 'https://swapi.co/api/people/1/'
}).done(handleResponse);
```

With the jQuery code:
- we do not need to create an XHR object
- instead of specifying that the request is a GET request, it defaults to that and we just provide the URL of the resource we're requesting
- instead of setting `onload`, we use the `done()` method

### jQuery Methods

jQuery has a number of other methods that can be used to make asynchronous calls. These methods are:

- `get()`
- `getJSON()`
- `getScript()'
- `post()`
- `load()`

Each one of these functions in turn calls jQuery's main `.ajax()` method. These are called "convenience methods" because they provide a convenient interface and do some default configuration of the request before calling `.ajax()`.

It's often considered good practice to use the `$.ajax()` method over the jQuery provided convenience methods.

*** 

## Links

- [Ajax](https://developer.mozilla.org/en-US/docs/Web/Guide/AJAX/Getting_Started)
- [Using XMLHttpRequest](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest/Using_XMLHttpRequest)
- [New Tricks in XMLHttpRequest2](https://www.html5rocks.com/en/tutorials/file/xhr2/)
- [XMLHttpRequest Living Standard](https://xhr.spec.whatwg.org/)
- [jQuery.ajax()](http://api.jquery.com/jQuery.ajax/)