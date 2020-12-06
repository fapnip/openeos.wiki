**Operations for managing page**

# PageManager

## Instance Methods

### pages.list()
Return array of all page ids

### pages.getCurrentPageId()
Returns id of current page

### pages.isEnabled(pageId)
Return true if page is enabled or missing, false if disabled.

### pages.enable(pageId)
Enable page

### pages.disable(pageId)
Disable page

### pages.captureImageClicks([boolean])
Get or set the current captureImageClicks setting.

If enabled, any registered [`image-click`](#image-click) listeners on the pages object will be executed when an image is clicked.

### pages.captureClicks([boolean])
Get or set the current captureClicks setting.

If enabled, any registered [`click`](#click) listeners on the pages object will be executed when the page is clicked and page click events will not bubble up to continue paused say events.

### pages.clearBubbles([keep])
Clear bubbles on page, keeping that last 'keep' bubbles.  If keep isn't supplied, all bubbles will be cleared.

### pages.hideBubbles([boolean])
Get or set the current hideBubbles setting.

If set, bubbles will not be displayed.

### pages.getImage()
Get the current image object

### pages.setImage(locator, [onLoad], [onError])
Sets the current image using the supplied image locator

**NOTE:**  Images loaded directly via setImage, and not via an EOS Image Action, are **not automatically pre-loaded** on page preload.  You would need to use [pages.preloadImage](#pagespreloadimagelocator-onload-onerror) at some previous point to preload the image.

* **locator** Required String locator or Array of locators
* **onLoad** Optional Function. Called after image has loaded
* **onError** Optional Function. Called if image load failed

Example:
```
pages.setImage('file:mypicture.jpg')
// or
pages.setImage('gallery:735c4bbe-f318-4993-809a-a71f258f3678/1104256')
// or
pages.setImage('https://i.ibb.co/Rh1zcyX/a45c0233f7377c0a1a069db739957d55.gif')
// or
pages.setImage(['https://i.ibb.co/Rh1zcyX/a45c0233f7377c0a1a069db739957d55.gif','file:mypicture.jpg'])
// or
pages.setImage('https://i.ibb.co/Rh1zcyX/a45c0233f7377c0a1a069db739957d55.gif', function(e) {
  console.log('My image:' + e.value.href + ' loaded at:', e.timeStamp)
})
```

### pages.restartImage([onLoad], [onError])
Restarts the current image.   Can be used to restart animated gifs.

* **onLoad** Optional Function. Called after image has restarted
* **onError** Optional Function. Called if image restart failed

### pages.hideImage([boolen])
Get or set the current hideImage setting.

If set, image will not be displayed.

### pages.addOnNextPageChange(function)
Adds a function that will be called only one time the next time the page changes.

### pages.removeOnNextPageChange(function)
Removes a function that would have been called next time the page changes.

### pages.fullHeightImage(locator)
Get or set the current fullHeightImage setting.

If set, image will be expanded to full height of the page.  If there are bubbles, they will display over the image.

### pages.preload(target)
Preloads page with the given target

### pages.preloadImage(locator, [onLoad], [onError])
Preloads an image using the given locator

### pages.oeosVersion([version])
Returns the current version, or -1, 0 or 1 if supplied version is less than, equal to, or greater than current version.

### pages.barColor([htmlColor])
Gets or sets the color of the top navigation bar of the page

### pages.bgLockColor([htmlColor|falsy])
Gets or sets or clears the color the page background should be locked to.

If set, background color will not change when image changes.

### pages.bgColor([htmlColor])
Gets or sets the color the page background.

Will change to calculated bgcolor on next image change.

### pages.goto(target)
Loads the target page

### pages.end()
Ends the current tease

### pages.addEventListener(type, function)
Adds a pages event listener of given type

### pages.removeEventListener(type, function)
Removes a pages event listener of given type

## Instance Events

### page-change

This event is fired on every page change, before the new page has executed, and before images on the new page have pre-loaded and/or displayed.

To register a page change event listener:
```
function doThisOnEveryPageChange(e) {
  console.log('Page changed from ' + e.value.from + ' to ' + e.value.to ' at:', e.timeStamp)
}
pages.addEventListener('page-change', doThisOnEveryPageChange)
``` 

To remove a page change event listener:
```
pages.removeEventListener('page-change', doThisOnEveryPageChange)
```

### visibilitychange

This event is fired when the browser tab/window displaying this tease loses or gains focus.

Can be used to pause / continue / restart audio, animations, etc.

To register a visibilitychange event listener:
```
function onVisibilityChange(e) {
  console.log('User has ' + (pages.visibilityState() === 'visible' ? 'returned to' : 'left') + ' the tease.')
}
pages.addEventListener('visibilitychange', onVisibilityChange)
``` 

To remove a visibilitychange event listener:
```
pages.removeEventListener('visibilitychange', onVisibilityChange)
```

### click

This event is fired when a page is clicked, but only if [`pages.captureClicks(true)`](#pagescaptureclicksboolean) is set.

To register a page click event listener:
```
// Define your function
function myClickHandler(e) {
  console.log('Page clicked;  x = ' + e.value.x + ', y = ' + e.value.y ' at:', e.timeStamp)
}
// Add your listener
pages.addEventListener('click', myClickHandler)
// Record if someone else was capturing page clicks
var wasCapturing = pages.captureClicks()
// Start capturing page clicks
pages.captureClicks(true)
``` 

To remove a page click event listener:
```
pages.removeEventListener('click', myClickHandler)
// Restore previous click capture state
pages.captureClicks(wasCapturing)
```


### image-click

This event is fired when the main page image is clicked, but only if [`pages.captureImageClicks(true)`](#pagescaptureclicksboolean) is set.

To register an image-click event listener:
```
// Define your function
function myClickHandler(e) {
  console.log('Image clicked;  x = ' + e.value.x + ', y = ' + e.value.y ' at:', e.timeStamp)
}
// Add your listener
pages.addEventListener('image-click', myClickHandler)
// Record if someone else was capturing image-clicks as well
var wasCapturing = pages.captureImageClicks()
// Start capturing image-clicks
pages.captureImageClicks(true)
``` 

To remove an image-click event listener:
```
pages.removeEventListener('image-click', myClickHandler)
// Restore previous image-click capture state
pages.captureImageClicks(wasCapturing)
```

### image-load

This event is fired when the main page image is loaded.

To register an image-load event listener:
```
// Define your function
function myImageLoadHandler(e) {
  console.log('My image:' + e.value.href + ' loaded at:', e.timeStamp)
}
// Add your listener
pages.addEventListener('image-load', myImageLoadHandler)
``` 

To remove an image-load event listener:
```
pages.removeEventListener('image-load', myImageLoadHandler)
```

### image-error

This event is fired when the main page image encounters an error while loading.

To register an image-error event listener:
```
// Define your function
function myImageErrorHandler(e) {
  console.error('My image:' + e.value.href + ' failed loading at:', e.timeStamp)
}
// Add your listener
pages.addEventListener('image-error', myImageErrorHandler)
``` 

To remove an image-error event listener:
```
pages.removeEventListener('image-error', myImageErrorHandler)
```