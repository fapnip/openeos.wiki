**Create and display a Say bubble**

Example:
```js
// Create and display new Say instance
new Say({
    label: "<p>Do you like ducks?</p>",
    mode: "autoplay",
    color: "#222222",
    onContinue: function() {
        new Choice({
            options: [{
                label: "Yes!",
                onSelect: function() {pages.goto('likes-ducks')},
            },{
                label: "No!",
                onSelect: function() {pages.goto('hates-ducks')},
            }]
        })
    }
})
```
# Say

## Constructor Options

### label
Required String.  HTML (xss filtered) to display in the bubble.

### mode
Optional string.  Default 'instant'

Options:
* **instant** - Display bubble and continue on immediately
* **pause** - Display bubble, then wait **duration** before continuing
* **autoplay** - Display bubble, then calculate and wait based on label size before continuing

### allowSkip
Optional boolean.  Allow user to skip wait with click/space/enter.

### duration
Optional String or Number.  (Required for pause)
If number, number of ms to wait.  If string, '1s' = 1 second, '1m' one minute, etc.

### onContinue
Required Function. (Optional if instant)  Called when say action has timed out, or clicked (if allowSkip)

### color
Optional String.  HTML background color of bubble.

### align
Optional String.  'left', 'center', 'right'.  Default: 'center'

### ready
Optional Function. Called when say bubble has been rendered and is ready.  Passes bubble's abstracted [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement) to function.

Example
```js
var mySay= new Say({
  label: '<p>Something to say</p>',
  ready: function(e) {
    e.innerHTML = '<div>I will replace everything in this say bubble.</div>'
  }
})
```

## Instance Methods

### label([string])
Get or set the option's label

### color([string])
Get or set the option's color

### getElement()
Get say bubble's abstracted [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement).
(Note:  Not all standard HTMLElement methods and properties are available, but many are.)
