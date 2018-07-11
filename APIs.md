## APIs and JSON

Instead of requesting the base URL, we can make a request from an API that returns JSON and convert that JSON response into a JavaScript object. We can do that with [JSON.parse()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse).

```
function handleSuccess () {
    const data = JSON.parse(this.responseText); // convert data from JSON to a JavaScript object
    console.log(data);
}

asyncRequestObject.onload = handleSuccess;
```

## Fetch APIs

Fetch is a new API that was built to make requesting resources (primarily across a network) a whole lot easier. One thing that makes the new Fetch API a lot nicer than the old XHR way of doing things is that Fetch is [promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)-based.

On some browser (IE & Opera), Fetch may need a [polyfill](http://caniuse.com/#feat=fetch).

### Writing a Fetch Request

It's smallest form, a Fetch request is just the fetch() function and a string to the resource that's being requested.

```
fetch('<URL-to-the-resource-that-is-being-requested>');
```

### Authorisation

Fetch requests need to obey the cross-origin protocol of how resources are shared. This means that, by default, you can only make requests for assets and data on the same domain as the site that will end up loading the data.

You can fetch content form other sites via API authorisation.

The `headers` property of a Fetch request's configuration object can either be a plain [headers](https://developer.mozilla.org/en-US/docs/Web/API/Headers) object or it can be a [Headers](https://developer.mozilla.org/en-US/docs/Web/API/Headers/Headers) object.

```
fetch('<URL-to-the-resource-that-is-being-requested>', {headers: { Authorization: 'Client-ID abc123'} });

// or
const requestHeaders = new Headers();
requestHeaders.append('Authorization', 'Client-ID abc123');
fetch('<URL-to-the-resource-that-is-being-requested>', {headers: requestHeaders});

```

### HTTP Methods

The default HTTP method for a Fetch request is the [GET method](https://fetch.spec.whatwg.org/#requests). 

We can choose a different HTTP method by passing a [method property](https://fetch.spec.whatwg.org/#methods) in the configuration object:

```
fetch(`https://api.unsplash.com/search/photos?page=1&query=${searchedForText}`, {
    method: 'POST'
});
```

This will send the request with the POST HTTP header.

Fetch's specification does not limit what HTTP methods can be used, although it does recommend that all methods are written in uppercase for consistency with the HTTP Verbs specification.

### Handling Response

Fetch request will automatically return a promise that we can use to listen for the response. To handle response, all you have to do is call `.then()` on that Promise.

```
fetch(`https://api.unsplash.com/search/photos?page=1&query=${searchedForText}`, {
    headers: {
        Authorization: 'Client-ID abc123'
    }
}).then(function(response) {
    // returned response
});
```

### The Response Object

A response object has information about the response itself, it doesn't have the data. To actually get the data, we need to get the "body" of the response.

For example, if the API we're using will return JSON to us, we just need to call .json() on the response variable.

The `.json()` method on a Response object returns a Promise, so we need to chain on another `.then()` to actually get and start using the returned data.

```
...
}).then(function(response) {
    return response.json();
}).then(addImage);

function addImage(data) {}
```

There are a number of methods on a Response object. Each one will let the code handle different response types.

- `clone()` - Creates a clone of a Response object.
- `error()` - Returns a new Response object associated with a network error.
- `redirect()` - Creates a new response with a different URL.
- `arrayBuffer()` - Returns a promise that resolves with an ArrayBuffer.
- `blob()` - Returns a promise that resolves with a Blob (includes images).
- `formData()` - Returns a promise that resolves with a FormData object.
- `json()` - Returns a promise that resolves with a JSON object.
- `text()` - Returns a promise that resolves with a USVString (text).

### Using ES6 Arrow functions to shorten code

We can convert the first .then() function that gets the response, calls the .json() method on it, and returns a Promise all to a single line with an Arrow function:

```
}).then(response => response.json())
.then(addImage);

function addImage(data) {
    debugger;
}
```

## Displaying the Response

- Get the first image that's returned from Unsplash
- Create a <figure> tag with the small image
- Create a <figcaption> that displays the text that was searched for along with the first name of the person that took the image
- If no images were returned, display an error message to the user

```
const responseContainer = document.querySelector('#response-container');

function addImage(data) {
    let htmlContent = '';
    const firstImage = data.results[0];

    if (firstImage) {
        htmlContent = `<figure>
            <img src="${firstImage.urls.small}" alt="${searchedForText}">
            <figcaption>${searchedForText} by ${firstImage.user.name}</figcaption>
        </figure>`;
    } else {
        htmlContent = 'Unfortunately, no image was returned for your search.'
    }

    responseContainer.insertAdjacentHTML('afterbegin', htmlContent);
}

```

## Handling Errors

Possible errors:

- Issues with the network
- Issues with the fetch request
- Unsplash not having an image for the searched term (handled by addImage function)

A Fetch request returns a Promise, so `.catch()` method to handle errors is available to us from the Promise API.

```
}).then(response => response.json())
.then(addImage)
.catch(e => requestError(e, 'image'));

function addImage(data) {
    debugger;
}

function requestError(e, part) {
    console.log(e);
    responseContainer.insertAdjacentHTML('beforeend', `<p class="network-warning">Oh no! There was an error making a request for the ${part}.</p>`);
}
```

This code adds the `requestError` function and adds a `.catch()` request to the end of the Promise chain. The `.catch()` function will receive an error object (that we're storing in the e variable) and in turn calls `requestError` passing along the error object and the request that failed. If the Promise rejects anywhere along the line, the `requestError` function will log the error and display a warning message to the user that the request failed for some reason.


## Links

- [Google APIs](https://developers.google.com/apis-explorer/)
- [API Database](http://www.programmableweb.com/apis/directory)
- [Global Fetch](https://developer.mozilla.org/en-US/docs/Web/API/GlobalFetch/fetch)
- [Using Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
- [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
- [Fetch API by David Walsh](https://davidwalsh.name/fetch) !!

