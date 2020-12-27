**Create and play new video instance**

**Notes:** 
* Unless the video being referenced by ID or locator has already been preloaded, all `new Video({...})` expressions, including preloads, must always immediately follow a user input action -- like in your Init Script, in a click listener function, after a paused say, choice, etc.  **You will have issues if you do not strictly follow this!**

* OEOS intentionally hides all controls for video playing.  The tease script is responsible for controlling volume/pause/play/seek of the video.

* Only supports video links from gfycat.com and redgif.com

Example:
```js
// Create and play a new video
var myVideo = new Video({
  locator: "https://thumbs.gfycat.com/OldThirstyAmericancicada-mobile.mp4",
  loops: 1, // Play once
  onContinue:  function() {
    new Say({label: 'Did you like that?'})
  }
})
```

Preload for Next Page Example:
```js
// Create and preload new video -- will not play until myVideo.play() is called
// myVideo.play() should not be called until next page is loaded, else video will probably not be preloaded
var myVideo = new Video({
  locator: "https://thumbs.gfycat.com/OldThirstyAmericancicada-mobile.mp4",
  loops: 1, // Play once
  preload: true
})

```

Preload then do something example:
```js
// Create and preload new video, prompt for action one preloaded
var myVideo = new Video({
  locator: "https://thumbs.gfycat.com/OldThirstyAmericancicada-mobile.mp4",
  loops: 1, // Play once
  preload: function() {
    new Choice({
      options: {
        label: 'Ready to play?',
        onSelect: function () {
          myVideo.play()
        }
      }
    })
  },
  onContinue:  function() {
    new Say({label: 'Did you like that?'})
  }
})

```

# Video

## Constructor Options

### id
Optional String. Id to use with Video.get(id)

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

### preload
Optional Function or Boolean.

If set `true`, will begin preload of video.  Subsequent navigation (`pages.goto(...)`) will be paused until preload completes.

If set to a function, function will be called when preload completes, and subsequent navigation (`pages.goto(...)`) will be paused until preload completes.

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

### seek([float])
Get or set the current playback position, in seconds.  (Floating point value.  13.5 would be 13 and a half seconds.)

### getElement()
Returns abstracted [HTMLVideoElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLVideoElement) for given video instance.

Note: Some native properties and methods for the abstracted HTMLVideoElement may be unavailable, but many are.

[TODO: Add other methods]
