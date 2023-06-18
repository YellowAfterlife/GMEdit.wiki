## Note

GMEdit's coroutine generator is not up to date with GMS2.3+ syntax and you may instead want to use [Coroutines](https://github.com/JujuAdams/Coroutines) library that achieves a similar result without making the script unreadable in GameMaker IDE.

## General idea
Certain ideas benefit from executing them sequentially - for example, if you have a cutscene with a number of effects spawned at different time points, it is desirable to have a simple mechanism to pause for a number of frame in a middle of a script. Similar applies to complex state machines and iteration over data structures - you want to temporarily back out of a script and do something else while preserving it's internal state and resuming from where you've left.

The general solution to such issues is [coroutines](https://en.wikipedia.org/wiki/Coroutine). GML does not have native support for coroutines, but, being a language with C-like syntax, that can be fixed with a bit of preprocessing.

## General use
To denote that a script should use coroutine syntax, include `#gmcr` at the beginning of it.

This enables you to use several additional keywords - most importantly, `yield`. Doing
```js
yield value;
```
stores the given value and exits the script while preserving the current state.

Scripts containing `yield` are restructured to accept a `context` value (an array containing script's local variables). First call to the script has the context as a non-array (e.g. `0`) and arguments passed as usual, and returns a context value. Subsequent calls only take the context value and return whether execution ended on `yield` (true) or finished (false). First element of the context array will contain the yield-ed or return-ed value.

---

For an actual example, say, you want a simple way to loop over all elements of an array. You could do a coroutine script,
```js
/// array_foreach(array)
#gmcr
var arr = argument0;
var len = array_length_1d(arr);
for (var i = 0; i < len; i++) {
    yield arr[i];
}
```
and then use it like
```js
var iter = array_foreach(0, myarray);
while (array_foreach(iter)) {
    show_debug_message(iter[0]);
}
```
which would `show_debug_message` each array element.

---

For sequential execution, you can store the context across multiple steps. Say, you have a boss that you want to dramatically explode. You could have a coroutine script like
```js
/// scr_explode()
#gmcr
repeat (15) {
    scrSmallExplosion(x + random_range(-16, 16), y + random_range(-16, 16));
    yield 3; // short pauses between small explosions
}
yield 15; // a longer pause between a pile of big explosions
repeat (8) {
    scrBigExplosion(x + random_range(-32, 32), y + random_range(-32, 32));
}
yield 35; // long pause before end
```
initialize it in **Create** event,
```js
explode = scr_explode(0);
alarm[0] = 1;
```
and re-schedule **Alarm 0** based on yielded value,
```js
if (scr_explode(explode)) {
    alarm[0] = explode[0];
} else {
    // (finished exploding)
    instance_destroy();
}
```

## Labels and gotos
As a side-effect of functionality done for coroutine support, the preprocessor also adds support for labels and [goto](https://en.wikipedia.org/wiki/Goto) statements. Syntax is as following:
```js
label your_label_name: // ":" is optional
goto your_label_name
```
Now, there aren't many cases where you legitimately _need_ **goto**, but if you have some sort of complicated branched dialogue script, it can be better than writing an overblown switch() block yourself,
```js
#gmcr
// ...
if (condition) goto some;
// ...
label some:
```
Note that if you did not use `yield` together with `goto`, script will not be reorganized to take a context argument, so would be called as per usual.

## Limitations
Since preprocessor for this is a largely standalone program that is vaguely unaware of project state, some restrictions apply:

* Enums/macros defined inside of a coroutine script are not visible outside of it (because they are inside of a comment).
* Only value-like macros are supported (because it doesn't know their values at time of preprocessing).
* Array-type local variables have to be initialized explicitly via `array_create` (because they are inside context array as-is).

## Technical explanation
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
which you could then call multiple times to do one "iteration" at a time.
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

With above in mind, the way actual preprocessor works is that original source code (with yields/gotos and `#gmcr` magic) is placed inside a comment while generated code sits above it; upon opening a file, the code is extracted from a comment; upon saving, implementation is re-generated before writing it and the code-comment to the file.