## General idea
[coroutines](https://en.wikipedia.org/wiki/Coroutine)
<WIP>

## Long technical explanation
The general idea is simple enough: to make it possible to resume execution mid-script, a *switch* block is used.

So, if we had
```js
show_debug_message("one");
yield;
show_debug_message("two");
```
this could be translated as
```js
switch (argument0) {
case 0:
    show_debug_message("one");
    return 1;
case 1:
    show_debug_message("two");
default: return -1;
}
```
which you could then call multiple times to do one step at once.
```js
#event create
step = 0;
alarm[0] = 10;

#event alarm0
step = scr_test(step);
if (step >= 0) alarm[0] = 10;
```
If we have local variables, they need to be saved as well, however. For this purpose the state-value can be upgraded to an array holding the offset, returned value, and local variables. So
```js
var i = 1;
yield i;
i += 1;
return i;
```
would become
```js
var state = argument0;
if (!is_array(state)) state = array_create(3);
while (true) switch (state[1]) {
case 0:
    state[@2] = 1; // var i = 1;
    state[@0] = state[2]; // yield i;
    state[@1] = 1;
    return true;
case 1:
    state[@2] += 1; // i += 1;
    state[@0] = state[2]; // return i;
    return false;
default: state[@0] = 0; return false;
}
```
and used as
```js
#event create
cr = scr_test(0);
alarm[0] = 10;

#event alarm0
if (scr_test(cr)) {
    show_debug_message("yield " + string(cr[0]));
} else show_debug_message("return " + string(cr[0]));
```