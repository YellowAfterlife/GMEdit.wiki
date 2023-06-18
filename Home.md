Welcome to the GMEdit wiki!

Check out the sidebar on the right side for a categorized view.

Here's a small breakdown of additional language features that GMEdit offers on top of GML:

<table><tbody><tr>
<th colspan="2">Feature name</th>
</tr><tr>
<th>What you can do</th>
<th>Instead of what</th>
</tr>
<tr><td colspan="2" align="center">
<a href="https://github.com/YellowAfterlife/GMEdit/wiki/Using-%23args-magic">#args</a> (named argument shorthand; mostly superseded in GMS2.3+)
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
var b = argument_count > 1
    ? argument[1] : 4;
var c = argument_count > 2
    ? argument[2] : undefined;
```

</td></tr>

<tr><td colspan="2" align="center">
<a href="https://github.com/YellowAfterlife/GMEdit/wiki/Using-null-conditional-operators">Null-conditional operators</a> (<tt>??</tt>, <tt>?.</tt>, <tt>?[</tt>; mostly superseded in GM2022+)
</td></tr><tr><td>

```haxe
var h = instance_nearest(x, y, obj_enemy)
    ?.cur_health ?? 0;
// (split into two lines to fit GitHub)
```

</td><td>

```haxe
var e = instance_nearest(x, y, obj_enemy);
var h = e != noone ? e.cur_health : 0;
 
```

</td></tr>

<tr><td colspan="2" align="center">
<a href="https://github.com/YellowAfterlife/GMEdit/wiki/Using-null-conditional-assignment">Null-conditional assignment</a> (<tt>??=</tt>; superseded in GM2022+)
</td></tr><tr><td>

```haxe
a ??= b;
```

</td><td>

```gml
if (a == undefined) a = b;
```

</td></tr>


<tr><td colspan="2" align="center">
<a href="https://github.com/YellowAfterlife/GMEdit/wiki/Using-template-strings">Template strings</a> (with expression insertion; superseded in GM2023+)
</td></tr><tr><td>

```haxe
draw_text(5, 5, `health: $hp/$maxhp`);
 
```

</td><td>

```js
draw_text(5, 5, my_script(
    "health: %/%", hp, maxhp));
```

</td></tr>


<tr><td colspan="2" align="center">
<a href="https://github.com/YellowAfterlife/GMEdit/wiki/Using-%23import-magic">#import</a> (aliases / packages)
</td></tr><tr><td>

```js
#import variable_instance_get as v_get
var v=v_get(id,"x");
// multiple items:
#import scr_some_package.* as Pkg
Pkg.one(1);
return Pkg.two(2);
```

</td><td>

```js
// [transformed to in saved file]
var v=variable_instance_get(id,"x");
// multiple items:

scr_some_package_one(1);
return scr_some_package_two(2);
```

</td></tr>

<tr><td colspan="2" align="center">
<a href="https://github.com/YellowAfterlife/GMEdit/wiki/Using-type-magic">Typed local variables</a> (method shorthand)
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
<a href="https://github.com/YellowAfterlife/GMEdit/wiki/Using-%23lambda-magic">inline functions</a> (superseded in GMS2.3+)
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
<a href="https://github.com/YellowAfterlife/GMEdit/wiki/Using-arrow-functions">arrow functions</a> (for GMS2.3+)
</td></tr><tr><td>

```js
array_sort(arr, (a, b) => a - b);
 
 
```

</td><td>

```js
array_sort(arr, function(a, b) {
    return a - b;
});
```

</td></tr>

<tr><td colspan="2" align="center">
<a href="https://github.com/YellowAfterlife/GMEdit/wiki/Using-%23mfunc-magic">#mfunc</a> (macros with arguments)
</td></tr><tr><td>

```js
#mfunc swap(a, b) { var _z=a;a=b;b=_z;}
var a = "1", b = "2";
show_debug_message(a + " " + b); // 1 2
swap(a, b);
show_debug_message(a + " " + b); // 2 1
```

</td><td align="center">
Scripts or manual insertion,<br>depending on the macro.
</td></tr>

<tr><td colspan="2" align="center">
<a href="https://github.com/YellowAfterlife/GMEdit/wiki/Using-%23gmcr-magic">coroutines</a> (scripts that can be suspended/resumed)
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

## FAQ

<details><summary>What do GameMaker versions mean?</summary>

GameMaker has changed its naming convention a few times through the years, which can make it hard to make sense of if you didn't keep watch. Here are some notable GameMaker versions and what they mean in context of external editors:

- 1999-2011: GameMaker 1.0 .. 8.1  
  The older versions could only target Windows and used a simple sequential numbering scheme.  
  Projects were stored as a single compressed file, for better (load/save time on small projects) or worse (save time on big projects, hard to run diffs on)
- 2011: GameMaker: HTML5  
  Quickly superseded by GameMaker: Studio, this version introduced ability to export games for web browsers.
- 2012: GameMaker: Studio  
  GM:S introduced most of the target platforms that we see to this day (desktop, mobile, console) and slightly updated the IDE.  
  Project format was updated to a directory-based one with XML metadata files and resources stored as separate text/media files.
- 2016: GameMaker Studio 2  
  Initial GMS2 release featured a brand new IDE and some programming language+API updates.  
  Project format was updated to a directory-based one with JSON metadata files and resources stored as separate text/media files.
- 2020: GameMaker Studio 2.3  
  GMS2.3 [significantly updated the syntax](https://yal.cc/gamemaker-2-3-syntax-in-details/) (introducing anonymous objects, function literals, constructors, exception handling, and more).  
  Project format was updated to a slightly off-spec JSON with trailing commas and cleaner formatting for version control.
- 2022: GameMaker 2022+  
  In 2022, GameMaker switched to a `year.month.minor.build` version format.  
  Minor project format changes and new syntactic features are regularly introduced.

</details>
<details><summary>What's "superseded"?</summary>

There is a particular pattern where GMEdit features and syntax extensions eventually make it into GameMaker itself.

Most of it is likely due to using similar sources of inspiration (many of GMEdit linter features and syntax extension mimic ECMAScript or Haxe, GML typically borrows from ECMAScript or C#), some seems a little more inspired by GMEdit (like `#` color literals or upcoming code editor updates in GM2023).

Features that have been completely superseded are disabled for newer GameMaker versions, while partially superseded ones can still be manually enabled to use them if there's an advantage over the built-in implementation.

Some things are less likely to be superseded - for example, the linter's design substantially differs between GMEdit and GM IDE (with GMEdit relying on flexible user-provided type annotations and GM IDE trying to deduct type information from the code).

</details>
<details><summary>Are syntax extensions safe to use?</summary>

The premise behind most of the GMEdit's syntax extensions is simple enough:

When you save a file with a custom syntactic feature (say, an `(err)=>{}` arrow function), it is converted to a form that GameMaker IDE and the compiler can understand (which is `function(err)/*=>*/{}` for arrow functions).

When you load a file, GMEdit converts these back into nicer-to-look-at shorthands.

Most of the GMEdit's syntax extensions look like perfectly regular GML code with an occasional annotation comment. You could write it yourself, but that would take a little longer, and that's the point.

Exceptions from this rule are:

- [Inline functions/literals](https://github.com/YellowAfterlife/GMEdit/wiki/Using-%23lambda-magic#general-idea) for old GameMaker versions, which move the function contents to its respective file and display the name instead.
- [Macro-functions](https://github.com/YellowAfterlife/GMEdit/wiki/Using-%23mfunc-magic#the-premise), which replace a macro "call" with its arguments separated by "segment" macros.
- [Coroutines](https://github.com/YellowAfterlife/GMEdit/wiki/Using-%23gmcr-magic), which stick the original script code in a comment and place the generated one below.

</details>