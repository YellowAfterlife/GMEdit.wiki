Big code example, simply run in an isolated gml file, open it externally with something like notepad, and observe all the errors.
```gml
#import array.* as array

var q:array = [], p;

q.push(1);
// OUTPUT -> array_push(q, 1);
// Correct

p = $"{q.push(1)}";
// OUTPUT -> p = $"{q.push(1)}";
// Yikes.

array_push(q, 1); // On save, this'll get replaced with 'q.push(1)'
p = $"{array_push(q, 1)}"; // On save, this doesn't get anything replaced!

#mfunc testmfunc(a) (a + 1)

p = $"{testmfunc(2)}"; // OUTPUT -> testmfunc(2), instead of testmfunc_mf0 2 testmfunc_mf1, fail!
// v If I'm gonna be honest I don't even know if this thing compiles in base GM2 
p = $"{() => show_message("Hi!")}"; // This is something you're never going to do (or are, I don't know you?), but it fails anyway
```
The thing is, this highlights correctly in the editor and even shows what it's referencing, but it doesn't actually work
Other things could fail but I don't know everything that can. But I'm assuming it's everything related to the preprocessor