Sometimes known as [null coalescing assignment](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/proposals/csharp-8.0/null-coalescing-assignment) or [logical nullish assignment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Logical_nullish_assignment), `??=` is a shorthand "operator" for assigning something into a variable if it is currently set to `undefined`.

So,
```
a.b ??= c;
```
very literally translates to
```
if (a.b == undefined) a.b = c;
```
in the saved GML file. Should you use `++` or `--` in the left-hand expression, you are your own enemy.

This is primarily useful for optional arguments in GMS2.3, like so:
```js
function test(a, b, c) {
   b ??= "b";
   c ??= "c";
   show_debug_message([a, b, c]);
}
// ...
test(1); // [1, b, c]
test(1, 2); // [1, 2, c]
test(1, 2, 3); // [1, 2, 3]
```

## Limitations

* Left-hand expressions may not contain function calls.  
  Or, rather, you can use them and GMEdit will save the code correctly, but will not collapse it back on load since I'm parsing the if-statement with a regular expression.