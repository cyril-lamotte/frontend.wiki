
Depuis l'iframe, utiliser [postMessage](https://developer.mozilla.org/fr/docs/Web/API/Window/postMessage) :

```js
window.parent.postMessage("Mon message", "*");
```

Dans l'autre page :

```js
// Listener for messages from iframe.
window.addEventListener("message", messagefromIframe, false);

/**
 * Manage frame response.
 *
 * @param {Object} event - Message event
 */
function messagefromIframe(event) {
  console.log(event);

  // We sould check origin.
  //if (event.origin !== "http://example.org:8080")
  //  return;

  // Message source window.
  //console.log(event.source);

  console.log(event.data);
}
```