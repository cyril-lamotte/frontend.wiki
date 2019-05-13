```js
/**
 * Determine if the specified DOM object is in the viewport.
 *
 * @param {Object} el - DOM object
 * @returns {Bool} True if element is in the viewport.
 */
app.isInViewport = function(el) {

  var bounding = el.getBoundingClientRect();

  // is above.
  if (bounding.top + bounding.height <= 0) {
    return false;
  }

  var screenHeight = (window.innerHeight || document.documentElement.clientHeight);

  // is bellow.
  if (bounding.top > screenHeight) {
    return false;
  }

  // is in the viewport.
  return true;
};
```