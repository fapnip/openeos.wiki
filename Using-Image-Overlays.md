**Example of how to display stuff over the main page image**

Put the following in an EVAL Action at the point where you'd like to display your stuff:
```js
// Wrap in immediate function to avoid pollution of global scope
(function(){

  // Create a new overlay object
  var myOverlay = new Overlay({
    type: 'image',
    ready: function(el) {
      // When the overlay's element is ready:
      // Create a new element for my red dot example
      var myRedDot = document.createElement('div')
      myRedDot.style.backgroundColor = 'red' // Make it red
      myRedDot.style.borderRadius = '100%' // Round
      myRedDot.style.width = '20%' // 20% of image width
      myRedDot.style.height = '0' // Hack to make height same as width
      myRedDot.style.paddingBottom = '20%' // Hack to make height same as width
      myRedDot.style.position = 'absolute' // position absolute
      myRedDot.style.top = '50%' // in the middle
      myRedDot.style.left = '50%' // in the center
      myRedDot.style.transform = 'translate(-50%, -50%)' // offset so it's centered
      // Allow the red dot to get pointer events (clicks, etc)
      myRedDot.style.pointerEvents = 'all'
      // Add mouse over action to red dot
      myRedDot.onmouseover = function() {
        myRedDot.style.backgroundColor = 'blue' // Make it blue
      }
      // Add mouse out action to red dot
      myRedDot.onmouseout = function() {
        myRedDot.style.backgroundColor = 'red' // Make it red again
      }
      // Add on click action
      myRedDot.onclick = function(e) {
        // Say something when clicked
        new Say({label: 'Hey!', tpye: 'instant'})
        // Don't allow the click event to bubble up
        e.preventDefault()
        // Remove the overlay after click
        myOverlay.remove()
      }
      
      // Add the red dot to the overlay element
      el.appendChild(myRedDot)
    }
  })
  
  pages.addOnNextImage(function(){
    // Remove my overlay when the images changes
    myOverlay.remove()
  })

})()
```
