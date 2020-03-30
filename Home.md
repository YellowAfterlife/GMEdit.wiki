Welcome to the GMEdit wiki!

Check out the "Pages" section on the right side.

Here's a small breakdown of additional language features that GMEdit offers on top of GML:

<table><tbody><tr>
<th width="100%" colspan="2">Feature name</th>
</tr><tr>
<th width="50%">What you can do</th>
<th width="50%">Instead of what</th>
</tr>
<tr><td colspan="2" align="center">
<a href="https://github.com/GameMakerDiscord/GMEdit/wiki/Using-%23args-magic">#args</a> (argument shorthand)
</td></tr><tr><td>

```js
#args a, b
// optional arguments:
#args a, b = 4, ?c
 
 
```

</td><td>

```js
var a = argument0, b = argument1;
// optional arguments:
var a = argument[0];
var b = argument_count > 1 ? argument[1] : 4;
var c = argument_count > 2 ? argument[2] : undefined;
```

</td></tr>

<tr><td colspan="2" align="center">
<a href="https://github.com/GameMakerDiscord/GMEdit/wiki/Using-template-strings">Template strings</a> (with expression insertion)
</td></tr><tr><td>

```haxe
draw_text(5, 5, `health: $hp/$maxhp`);
```

</td><td>

```js
draw_text(5, 5, my_script("health: %/%", hp, maxhp));
```

</td></tr>


<tr><td colspan="2" align="center">
<a href="https://github.com/GameMakerDiscord/GMEdit/wiki/Using-%23import-magic">#import</a> (aliases / packages)
</td></tr><tr><td>

```js
#import variable_instance_get as v_get
var v = v_get(self, "some");
// multiple items:
#import scr_some_package.* as Pkg
Pkg.one(1);
return Pkg.two(2);
```

</td><td>

```js
// [transformed to in saved file]
var v = variable_instance_get(self, "some");
// multiple items:

scr_some_package_one(1);
return scr_some_package_two(2);
```

</td></tr>

<tr><td colspan="2" align="center">
<a href="https://github.com/GameMakerDiscord/GMEdit/wiki/Using-type-magic">Typed local variables</a> (method shorthand)
</td></tr><tr><td>

```js
var v:Grid = new Grid(4, 4);
v.set(0, 0, "hi");
var r = v.get(0, 0);

enum Some { one, two, sizeof }
var v:Some = Some();
v.one = 1;
r = v.two;
```

</td><td>

```js
var v = ds_grid_create(4, 4);
ds_grid_set(v, 0, 0, "hi");
var r = ds_grid_get(v, 0, 0);

enum Some { one, two, sizeof }
var v = array_create(Some.sizeof);
v[@Some.one] = 1;
r = v[Some.two];
```

</td></tr>

<tr><td colspan="2" align="center">
<a href="https://github.com/GameMakerDiscord/GMEdit/wiki/Using-%23lambda-magic">inline functions</a>
</td></tr><tr><td>

```js
on_click = #lambda { trace("hi!"); }
on_destroy = #lambda { trace("bye!"); }
 
 
 
 
```

</td><td>

```js
on_click = scr_obj_test_on_click;
on_destroy = scr_obj_test_on_destroy;
// ... in scr_obj_test_on_click:
trace("hi!");
// ... in scr_obj_test_on_destroy:
trace("bye!");
```

</td></tr>

<tr><td colspan="2" align="center">
<a href="https://github.com/GameMakerDiscord/GMEdit/wiki/Using-%23mfunc-magic">#mfunc</a> (macros with arguments)
</td></tr><tr><td>

```js
#mfunc swap(a, b) { var __swap = a; a = b; b = __swap; }
var a = 1, b = 2;
show_debug_message(string(a) + " " + string(b)); // 1 2
swap(a, b);
show_debug_message(string(a) + " " + string(b)); // 2 1
```

</td><td align="center">
Scripts or manual insertion,<br>depending on the macro.
</td></tr>

<tr><td colspan="2" align="center">
<a href="https://github.com/GameMakerDiscord/GMEdit/wiki/Using-%23gmcr-magic">coroutines</a> (scripts that can be suspended/resumed)
</td></tr><tr><td>

```js
/// array_foreach(array)
#gmcr
var arr = argument0;
var len = array_length_1d(arr);
for (var i = 0; i < len; i++) {
    yield arr[i];
}

// used like:
var iter = array_foreach(0, myarray);
while (array_foreach(iter)) {
    show_debug_message(iter[0]);
}
```

</td><td align="center">
<a href="https://gist.github.com/YellowAfterlife/52759fc0071360de803e0e9169e8a0ee">
For practical reasons,<br>you wouldn't do this to yourself
</a>

</td></tr>

<!-- template
<tr><td colspan="2" align="center">

</td></tr><tr>
-->
</tbody></table><!-- end of table -->
