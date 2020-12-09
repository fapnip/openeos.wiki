**Create and display a Prompt bubble**

Example:
```js
// Create and display new Prompt instance
new Say({
  label:"<p>What's your name?</p>"
})
new Prompt({
  onInput: function (value) {
    new Say({
      label:'<p>Hi ' + value + '!</p>'
    })
  }
})
```
# Prompt

## Constructor Options

### onInput
Required Function. Called with value of prompt

## Instance Methods

### none
