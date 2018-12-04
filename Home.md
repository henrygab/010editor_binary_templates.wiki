# Welcome
Neither this wiki nor the repository are authorized or sanctioned by Sweetscape Software (the people who put out that fine editor).

# Purpose
This wiki was created to help increase knowledge of the 010 Editor's binary template / scripting capability, with a focus on the less-obvious results of certain language features.

For those with existing knowledge of C / C++ / .NET, I list some behaviors that didn't fit my existing mental model.  I've spent significant time debugging issues caused by these differences.  My goal is to capture some of those behaviors, so you won't have to spend your time debugging similar issues.

# Good Habits for Starting Out
When writing binary templates / scripts, it's easy to treat the code as C code, with some nice added capabilities (such as structures that take parameters).  Here's some quick tips that can help save you time long-term:

1. Use local variables **_only_** in functions (not in structure definitions). See [Issue #14](https://github.com/henrygab/010editor_binary_templates/issues/14).  By doing this, you ensure that you can also benefit from optimized arrays, which is a huge performance win.

2. Declare all local variables at the start of the function (or struct, if ignoring prior advice).  See [Issue #12](https://github.com/henrygab/010editor_binary_templates/issues/12).

3. Don't use the variable `this` within a structure definition.  It will work fine... until it doesn't, due to optimized arrays.  There are two exceptions: `parentof(this)` is OK, and the hack described more fully below.

4. Declare the struct with the explicit `<optimize=false>` attribute.

5. Declare a function taking a ref to the struct, and calling that function in the struct definition.  (This makes any attempt to instantiate the struct as optimized array a compilation error.)

```c
// Example of hack to prevent use as optimized array (cause compilation error)
typedef struct {
    // if the next code line causes a compilation error,
    // it means a caller is trying to instantiate this
    // struct as an optimized array.  This struct has
    // not been validated as safe for optimized arrays,
    // so please remove the explicit `<optimize=true>`
    // attribute from the caller location.
    NoOptimize_FOO(this);
} FOO <optimize=false>;
void NoOptimize_FOO(const FOO& f) { }
```



# Optimized Arrays
The editor has a really great feature for optimized arrays, which lets it support millions of elements in an array efficiently. Lookup information on this in the editor's help file under `Arrays, Duplicates, and Optimizing`.

It's a pretty neat hack, and … with great power, comes great … risks. (apologies to Peter Parker).

1. Don't use optimized arrays when starting out.  They are DANGEROUS.  No, really. Don't use them.

2. Even once you understand optimized arrays, don't use them, until and unless you have a performance problem that requires their use.

3. Once you have a perf problem that requires optimized arrays, and you don't use local variables, and you don't use the 'this' variable in the structure definition, then you **_might_** be able to use optimized arrays safely.  Still, ensure you have test cases that exercise **every** code path in your structure definition.  Even then, be cautious about using them.

# Understanding Optimized Arrays

**`A 'local' variable will only be instantiated once, and only when the first element of the optimized array is instantiated.`**

The above rule did not match my pre-existing mental model of the structure (no pun intended) of the binary template I was writing.  Not only was the result very unexpected, it was **_extremely_** hard to root cause the issue, without help from support to understand the above rule.  Even then, it didn't always make sense right away, and took some testing to really start to understand.

You may consider the name `local` to be a bit of a misnomer.  Let's describe the rule another way, as it's so critical to understanding how to write a binary template:

1. Any `local` variable will only have its value calculated once.  This calculation will occur only when the first element of the array is analyzed.

2. Therefore, if the local variable's value is based on values stored in the instance (e.g., an element of the array), then the local variable's value will be based on that first instance (index 0 of the array).

To be explicit: **_a local variable's value may be wrong for all but the first element of the array._**

# Rules for Safely Using Optimized Arrays

After much … painful learning … I was able to confirm with Sweetscape support that the following rules can be used to detect if it's safe to enable optimization for a structure.

* Local variables in the struct **_MAY NOT_** depend on an instance value.

* Local variables in the struct **_MAY_** depend on a value that is a parameter to the struct.

* The struct **_MAY NOT_** use the variable `this`, because `typeof(this)` will differ depending on whether the struct was instantiated as a single instance, or instantiated as an optimized array.  As an exception, `parentof(this)` appears safe.

* The struct **_MAY NOT_** have a variable length that depends upon an instance value.

* The struct **_MAY_** have a variable length that depends on a value that is a parameter to the struct.

# Final notes
Note that there is, as of v9.0c, no way to declare a local variable that is always calculated based on the current element's values.  However, you can prevent instantiation of the structure as an optimized array.  See HACK above.
