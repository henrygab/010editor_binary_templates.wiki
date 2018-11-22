### Welcome
Neither this wiki nor the repository are authorized or sanctioned by Sweetscape Software (the people who put out that fine editor).

### Purpose
This wiki was created to help increase knowledge of the 010 Editor's binary template / scripting capability, with a focus on the less-obvious results of certain language features.

For those with existing knowledge of C / C++ / .NET, I list some behaviors that didn't fit my existing mental model.  I've spent significant time debugging issues caused by these differences.  My goal is to capture some of those behaviors, so you won't have to spend your time debugging similar issues.

### Learned Good Habits
When writing binary templates / scripts, it's easy to treat the code as C code, with some nice added capabilities (such as structures that take parameters).  Here's some quick tips that can help save you time long-term:

1. Use local variables **_only_** in functions (not in structure definitions). See [Issue #14](https://github.com/henrygab/010editor_binary_templates/issues/14).  If you do this, you might be able to benefit from optimized arrays.

2. Declare all local variables at the start of the function (or struct, if ignoring prior advice).  See [Issue #12](https://github.com/henrygab/010editor_binary_templates/issues/12).

3. Don't use the variable 'this' within a structure definition.  It will work fine... until it doesn't, due to optimized arrays.  The only exception is when you Assert() that sizeof(this) is the size of a single instance of your structure, to help you catch any accidental use of optimized arrays....

### Optimized Arrays
The editor has a really great feature for optimized arrays, which lets it support millions of elements in an array efficiently. Lookup information on this in the editor's help file under `Arrays, Duplicates, and Optimizing`.

It's a pretty neat hack, and … with great power, comes great … risks. (apologies to Peter Parker).  In fact, so many things don't work the same, that I suggest reviewing the following guidelines I am now using:

1. Don't use optimized arrays.  They are DANGEROUS.  No, really.   Don't use them.
2. Get in the habit of declaring every single struct with the explicit <optimize=false> attribute.
3. If your `typedef`'d struct has a fixed (on-disk) size  X, use `Assert(sizeof(this) == X)` to ensure someone isn't explicitly allocating you as an optimized array.  This is because the 'this' pointer will magically change from your expected type, into a fancy optimized array type, with a total size equal to `numElements * X`.
4. Once you understand optimized arrays, still don't use them, until you have a performance problem that needs them.
5. Once you have a perf problem that requires optimized arrays, and you don't use local variables, and you don't use the 'this' variable in the structure definition, then you might be able to use optimized arrays safely.  Still, ensure you have test cases that exercise **every** code path in your structure definition.  Even then, be cautious about using them.

### Local Variables
For non-optimized arrays, local variables work exactly as you might expect.  They store values that are associated with the structure.  Life is good.

When you struct is allocated as an array (default is optimized), new rules come into play.

**`A 'local' variable will only be instantiated once, and only when the first element of the optimized array is instantiated.`**

This fails to match the mental model I had of the structure (no pun intended) of what I was writing.  It was not only very unexpected, it was **_extremely_** hard to root cause the issue, without fully understanding the above rule that optimized arrays only instantiate local variables for the first instance.  Even then, it didn't always make sense right away.

Specifically:
1. Any `local` variable will only have its value calculated once.
2. If the local variable's value is based on values stored in the instance of the structure, the local variable's value will be tied to the first instance (index 0 of the array).  To be explicit: **_the value may be wrong for all but the first element of the array._**
3. The name `local` is a bit of a misnomer.

Note that there is, as of v9.0c, no way to declare a local variable that is always calculated based on the current element's values.
