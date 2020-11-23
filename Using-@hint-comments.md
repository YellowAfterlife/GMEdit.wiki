GameMaker Studio 2.3 brings [exciting changes](https://yal.cc/gamemaker-2-3-syntax-in-details/) including structures (lightweight, anonymous objects) and constructors.

This might make it tempting to structure your code in object-oriented way... until you realize that GML being a dynamic language means that you don't get contextual auto-completion when doing `Something.¦` or `myVar.¦`. But, not to worry, GMEdit can help you with this.

This feature further builds upon [local variable types](Using-type-magic) along with its own syntax.

## General idea

If you tell GMEdit which variables/functions your type has, GMEdit will use that information to show you just that;

For general uses, you will not need to do much at all.

## General use

For constructors with standard-issue static variable declarations, you only have to subsequently specify the type for your local variables to enjoy the features.

So, if you had
```js
function Vec2(_x, _y) constructor {
	x = _x;
	y = _y;
	static add = function(v) {
		return new Vec2(x + v.x, y + v.y);
	}
	static toString = function() {
		return "Vec2(" + string(x) + ", " + string(y) + ")";
	}
}
```
and then wrote `var v:Vec2;`, saved (to flush , and typed `v.`, you would get an auto-completion list with only your 2 variables and 2 functions in it, along with correct arguments for those functions.

---

(soon)