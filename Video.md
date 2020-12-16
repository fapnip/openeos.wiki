**Create and play new video instance**

Example:
```js
// Create and play a new video
var myVideo = new Video({
  locator: "https://thumbs2.redgifs.com/HandyMedicalGermanspaniel-mobile.mp4",
  loops: 1, // Play once
  onContinue:  function() {
    new Say({label: 'Did you like that?'})
  }
})
```
# Video

## Constructor Options

### id
Optional String. Id to to use with Video.get(id)

### locator
Required String. Valid URL to video. 

Supported video domains:
https://thumbs*.redgifs.com/

### loops
Required Number.  Number of times to play the video before stopping.  0 = forver. 

### volume
Optional Number. Volume level between 0 and 1

### onContinue
Optional Function. Called when all loops have completed.

## Constructor Methods

### Video.get(id)
Return video instance for given id

## Instance Methods

### destroy()
Remove video.

### stop()
Stop given video

### pause()
Pause given video

### play()
Play given video

[TODO: Add other methods]
