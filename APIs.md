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

### Default HTTP Method

The default HTTP method for a Fetch request is the GET method. We can choose a different HTTP method by passing a method property in the configuration object:



## Links

- [Google APIs](https://developers.google.com/apis-explorer/)
- [API Database](http://www.programmableweb.com/apis/directory)
- [Global Fetch](https://developer.mozilla.org/en-US/docs/Web/API/GlobalFetch/fetch)
- [Using Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
- [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)

