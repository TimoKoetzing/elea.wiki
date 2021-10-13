# Multi-Threading Documentation

## Overview

### User Perspective
The multi-threading system is designed around [web workers](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Using_web_workers).
A thread block will create a new web worker from a code string and run that worker in a separate thread, each of these threads is able to communicate
with the thread that created it using asynchronous messages.

The thread blocks in Elea are designed to run a series of provided blocks in x number of threads, these blocks are placed inside
the thread block similar to how loop blocks work.
Once all the interior blocks have been run the thread returns the value specified in the `save` field to the original thread, which saves
this value in the `results` array. Each thread has its own dedicated cell in the results array, which is defined by that thread's ID.
Thread blocks do not continue until every thread has returned a result.

In the below image the save field is set to return the `fib` variable, and the result array is stored to a variable called `result`.

[[images/thread_block.png]]

Each thread has its own custom variable scope, that means that a thread cannot access variables defined in other threads, or the parent thread.
By default, all variables in a child thread are undefined, however the `import` block can allow threads to fetch the value of a variable defined
in the parent thread. There is currently no way for variables to send values to the parent except through the `save` and `result` fields.

In the below example the variable `i` will have the value 21 inside the thread. Any changes to `i` inside that thread will not propagate to `i` in
the parent.

[[images/import_block.png]]

### Developer Perspective