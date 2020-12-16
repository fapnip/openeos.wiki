**Create and play new mp3**

Example:
```js
// Create and play new sound
var mySound = new Sound({
  locator: "file:12bpm.mp3",
  loops: 0, // Play until I stop it
})
// Stop sound in 5 seconds.
setTimeout(function() {mySound.stop()}, 5000)
```
# Sound

## Constructor Options

### id
Optional String. Id to to use with Sound.get(id)

### locator
Required String. Valid EOS locator for sound file

### loops
Required Number.  Number of times to play the sound before stopping.  0 = forver. 

### volume
Optional Number. Volume level between 0 and 1

### onContinue
Optional Function. Called when all loops have completed.

## Constructor Methods

### Sound.get(id)
Return sound instance for given id

## Instance Methods

### destroy()
Remove sound.

### stop()
Stop given sound

### pause()
Pause given sound

### play()
Play given sound

[TODO: Add other methods]
