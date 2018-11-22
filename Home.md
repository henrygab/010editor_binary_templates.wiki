### Welcome
Neither this wiki nor the repository are authorized or sanctioned by Sweetscape Software (the people who put out that fine editor).

### Purpose
This wiki was created to help increase knowledge of the 010 Editor's binary template / scripting capability, with a focus on the less-obvious results of certain language features.

For those with existing knowledge of C / C++ / .NET, there are definitely some behaviors that won't fit your existing mental model.  I've spent significant time debugging issues caused by these differences.  My goal is to capture some of those behaviors, so you won't have to spend your time debugging similar issues.

### Learned Good Habits
When writing binary templates / scripts, it's easy to treat the code as C code, with some nice added capabilities (such as structures that take parameters).  Here's some quick tips that can help save you time long-term:

1. Use local variables **_only_** in functions (not in structure definitions). See [Issue #14](https://github.com/henrygab/010editor_binary_templates/issues/14).
2. Declare all local variables at the start of the function (or struct, if ignoring prior advice).  See [Issue #12](https://github.com/henrygab/010editor_binary_templates/issues/12).
3. Don't use the variable 'this' within a structure definition.  It will work fine... until it doesn't, due to optimized arrays.

### Optimized Arrays
… placeholder to describe the performance benefits of optimized arrays …

### Local Variables
… placeholder to go into more depth on [Issue #14](https://github.com/henrygab/010editor_binary_templates/issues/14) …
