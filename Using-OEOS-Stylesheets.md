**Example of how to include custom CSS in EOS**

Put the following in an EVAL action, or in your init script.  The CSS will be loaded upon tease start:
```js
/*--oeos-stylesheet
.myClass{
  background-color: blue;
}
*/
```

Notice that the CSS must start with `/*--oeos-stylesheet` and end with `*/`.  Additionally, the CSS **must not contain** `/*` or `*/`.