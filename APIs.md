## APIs and JSON

Instead of requesting the base URL, we can make a request from an API that returns JSON and convert that JSON response into a JavaScript object. We can do that with [JSON.parse()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse).

```
function handleSuccess () {
    const data = JSON.parse(this.responseText); // convert data from JSON to a JavaScript object
    console.log(data);
}

asyncRequestObject.onload = handleSuccess;
```

## Links

- [Google APIs](https://developers.google.com/apis-explorer/)
- [API Database](http://www.programmableweb.com/apis/directory)

