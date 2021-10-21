# Overview

## User Perspective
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

## Developer Perspective
The multi-threading system is designed around [web workers](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Using_web_workers).
A thread block will create a new web worker from a code string and run that worker in a separate thread, each of these threads is able to communicate
with the thread that created it using asynchronous messages.

All of the message handling code is stored in the `MessageHandler.js` file. This file the sending and receiving of messages, the redirection
of logging messages to the workspace page, and the creation and deletion of threads. Each worker, including the main thread, loads `MessageHandler.js`,
which defines the `Handler` variable that workers can use to access the message handling functions.

As the messages are passed between workers asynchronously, there is a need to pause the main thread until child threads return a value.
This is accomplished with [generator functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/function*),
which the entire main program is wrapped around.

# The Generator Function
The generator function code is created by the `elea_init` block, the custom block that acts as the only way to initialise code.
It is important that all blocks that are executed are inside the generator function to ensure that everything executes synchronously.
It is for this reason that all floating (or 'unplugged') blocks are disabled, which is done using the 
`workspace.addChangeListener(Blockly.Events.disableOrphans)` line in `main.js`. 

The following image shows how code is inserted into the generator function:

[[images/generator_block_and_code.png]]

The generator must be called `main` and it must be saved globally so that the message handler can resume the function once a message is received.
`main.next()` is what actually starts the execution of the generator, but when creating child threads with `Handler.createThread()` it is advised
that you not use this, the MessageHandler will automatically run main once the THREAD_ID has been received. See [Thread IDs](#thread-ids)

## Normal Function Blocks
Normal function blocks are provided by Blockly, and are not generators. This naturally means that they cannot be paused and resumed, and hence
the multi-threading blocks will not work with them. In order to avoid this the threading blocks have been modified to automatically disable
themselves and print a warning if they are placed inside a function. If one wanted to add the ability to place thread blocks inside functions
they would need to modify the code generators for functions to declare generator or [async](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)
functions instead of normal ones, and to modify the function call block generators to also be able to handle said functions. The default definitions
can be found [here](https://github.com/google/blockly/blob/master/generators/javascript/procedures.js), and would not be difficult to modify.
The `async-await` branch of this repository has some experiments with this concept.

# The MessageHandler
## Overview
`MessageHandler.js` contains the code for the `Messagehandler` object, which manages threads, and the messages sent between them, as well as
definitions for `Message` and `RecvRequest` objects.

The main logic flow of the message handler can be seen in the diagram below. Each thread has its own message handler, which keeps a queue of
messages from different sources and a record of the latest receive request. If an incoming message has not been requested by stored recvRequest, then the message is put in the queue. When a recvRequest is made, the handler will check if there is a message queued from the requested source
thread and, if not, will record the pending recvRequest.

[[images/messagehandler.png]]

## Variables

| name             | type                         | description                                                                    |
|------------------|------------------------------|--------------------------------------------------------------------------------|
| THREAD_ID        | number                       | static ID of the thread, as received from the parent thread on thread creation |
| PARENT_ID        | number                       | a static ID that represents the ID of the parent thread                        |
| ANY_CHILD_SOURCE | number                       | a static ID that represents when the source of a message can be from any child |
| idCounter        | number                       | a counter used to assign IDs to new threads                                    |
| pendingRequest   | recvRequest                  | the pending receive request - is null if there is no pending request           |
| messageBuffer    | Map<number,Queue\<Message\>> | the buffer for queued messages - each source thread is assigned its own queue  |
| threadMap        | Map<number,Worker>           | a map to store the worker objects                                              |

## Methods

| name                  | args        | returns | async | description                                                                     |
|-----------------------|-------------|---------|-------|---------------------------------------------------------------------------------|
| sendMessage           | Message     | -       | no    | Sends the given Message Object to the desired thread                            |
| handleIncomingMessage | Message     | -       | -     | Processes in incoming message                                                   |
| recvRequest           | RecvRequest | -       | yes   | Processes the given RecvRequest object                                          |
| createThread          | string      | number  | no    | creates a new Worker using the given string - returns the new id                |
| removeThread          | number      | -       | no    | terminates the thread with the given ID and removes associated data in the maps |
| resetThreadIds        | -           | -       | no    | Resets the ID counter to 1 - new threads start counting at 1 again              |
| receiveId             | -           | -       | yes   | pauses execution until the THREAD_ID is received                                |

Messages marked async expect that the main function be yielded after they are run. For example: `yield( recvRequest(new RecvRequest(...)) )`.
Non-async functions should be called normally, and `handleIncomingMessage` should not be called at all, it should only by triggered by incoming messages from worker message handlers, and it expects that the main function has already yielded.

## Thread IDs
It is important to understand how thread IDs are assigned in order to understand how messages are routed.
Unlike what what might be assumed, thread IDs are not unique across all threads in the system, instead the ID represents a unique
*child* of a particular thread. This is because web workers can not directly message each-other, they can only message their parent thread,
and their child threads. It may be easier to think of each thread being part of two relationship groups; it is in a relationship with its parent thread and by extension its siblings created by that parent, and it is also in a relationship with the child threads it has created. These two
groups cannot communicate with each other, hence each group has its own 'set' of IDs, and the current thread will be represented by a different ID
in each set.

In any one set, the parent thread always has the ID defined by the `Handler.PARENT_ID` value, which is `0` by default. The children
threads in a set are assigned an ID by their parent on thread creation. Each Handler object maintains an `idCounter` variable to ensure that
their children all have unique IDs, however the `resetThreadIds()` function can be used to reset the number to 1, which is what is done in
the Elea blocks since it is guaranteed that no more threads will be created until all the existing threads are deleted.
This ID is sent via a special `id` message to the child during the
`Handler.createThread` function, and the message will be automatically used to populate the `THREAD_ID` field.
However, due to the asynchronous nature of messaging, it is possible that the main function will be run before the id message is processed; therefore, 
the coder needs to ensure that the message is received before they need to use the thread ID.
The recommended way to do this is to just not run `main.next()` on thread creation, the message handler will automatically run this once the ID has
been received. However, there is an alternative through the `Handler.receiveId()` function, which ensures
that the THREAD_ID is received before continuing. This should be run using the following line: `yield(Handler.receiveId())`.

It should be noted that the message handler is designed in such a way that no thread actually needs to know its own ID in order to function.
The reason for this is how messages are treated; when receiving a message from a child the thread always knows the thread is
addressed to them if the destination was set to `PARENT_ID` and if the message is from the parent it must be for them, because the parent knows all
the IDs of its children. However, the real magic is how the `source` fields of messages are defined. This field is vital in order for a thread
to send a response to another message, and to record which thread is printing to the console. To ensure that threads do not need to know their ID,
the source field if a message is not set by the sending thread, but by the receiving thread. This is possible due to the ability to set unique
message handler functions for each worker, when the workers are created we define a custom handler function that sets the source field of the message
to that of the newly created thread, and then passes the message to the standard `Handler.handleIncomingMessage()` function.

Here is a simplified version of the described code:

```javascript
    let id = this.idCounter++;
    let newThread = new Worker(initialiser);

    // ensure that messages from this thread specify the correct source
    newThread.addEventListener("message", function(msg) {
        msg.data.source = id;
        msg.data.sources.unshift(id);

        Handler.handleIncomingMessage(msg.data);
    });
```

Thanks to this the THREAD_ID field is not actually required for any of the functionality of the MessageHandler, but is it used by the Elea `thread_id`
block, which makes it important to store correctly anyway.

# Message Format
Each message is an object with the following fields:

| key         | type   | description                                         |
|-------------|--------|-----------------------------------------------------|
| data        | any    | the data being passed between threads               |
| source      | number | the id of the sending thread                        |
| destination | number | the id of the receiving thread                      |
| ctrl        | string | a control code for special messages                 |
| sources     | array  | a list of all threads that have handled the message |

Generally, the data field can contain anything that can be converted to JSON format, which includes most objects.
This should be able to handle any variables created in Elea, but see [this](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Structured_clone_algorithm)
page for a more detailed account of what is and isn't supported.

The destination id is handed to the message constructor, while the source is actually filled in by the receiving thread.
Each individual worker has its own event listener in the parent thread. To ensure that there is no chance of the source being missing,
each individual handler is setup to fill in the source id before handing the message to the `handleIncomingMessage()` function.
These handlers are defined in the `createThread()` function.

The `sources` array is also updated inside the handlers. New sources are added to the front of the array, so the original source is
the last element.

## Constructor

`new Message(destination, data, ctrl)`

Destination and data are required. The ctrl argument can be ignored, in which case the message is treated as normal.

## Ctrl Codes

| code      | data_type  | description                                                                             |
|-----------|------------|-----------------------------------------------------------------------------------------|
| print     | string     | a string to print to the console - these messages are forwarded to the workspace thread |
| log       | log_object | a log object - these messages are forwarded to the workspace thread                     |
| import    | string     | a variable import request - must send the name of the variable to import                |
| id        | number     | an ID message sent from the parent to the child on thread creation - used to fill in the `Handler.THREAD_ID` field |
| terminate |            | tells the main thread to terminate the worker - the workspace uses this to detect when the Blockly code is complete|

`print` and `log` codes are just to ensure that the message is sent up the chain of threads to the original workspace thread,
it also tells the workspace thread how to process the data. The `import` message only goes to the parent, and the response is
sent as a normal message; it does not have the import code itself.

Normal messages have a `null` code, and these messages are added to the standard message buffer.

# RecvRequest Format
A RecvRequest is an object with the following fields:

| key         | type   | description                                         |
|-------------|--------|-----------------------------------------------------|
| source      | number | the id of the thread to receive from                |

The source can be a specific unique ID, or it can be a group ID. Currently there is only one group ID, the `Handler.ANY_CHILD_SOURCE` group, which
represents any child of the current thread, and which is used by the `thread_run_limited` block in Elea.

## Constructor
`new RecvRequest(source)`

# Thread Blocks
Thread blocks are defined in the `threadblocks.js` file and behave the same as the other Blockly code generators, except that some of the Blocks
require that the code be generated twice. See [Definitions](#definitions) for more info on this.

## Run_Thread
The base thread block works very simply. It creates the worker initialisers, as defined in [building child threads](#building-child-threads),
and uses a basic for loop to create x number of these threads. The IDs of the created threads are added to an array, and afterwards
the block creates a receive request for each thread ID in order, and saves the results in the corresponding index of the output array.

## Run_Thread_limited
The limited thread block only runs up to a specific number of threads at once. The block works the same as the standard thread block,
but after it spawns up to the thread limit it enters a waiting loop. It makes an ANY_CHILD_SOURCE RecvRequest, and once it receives one it
spawns the next thread and uses the recorded source of the message to save the result in the correct index of the results array. 

Once all of the threads have been spawned the block does the last few receives, then deletes all the threads.

## Building Child Threads
Child threads are created by building a string of correctly formatted code, converting it into a [blob](https://developer.mozilla.org/en-US/docs/Web/API/Blob)
, passing that blob into [URL.createObjectURL()](https://developer.mozilla.org/en-US/docs/Web/API/URL/createObjectURL), and then using the resulting
URL as the initialiser for the workers.

The code that needs to be inserted into the worker is:
* Importing the MessageHandler
* The code for the blocks the user has placed inside the run_thread blocks - all inside of a generator function called main
* Function and Variable definitions

In addition to creating the worker code, it is also important to remember that the creation of this worker code is itself being built
as a string inside Blockly, which means we're using strings to build a piece of code that itself is also using strings to build another
piece of code. This can quickly get confusing, so the creation of the worker code (referring to the code using to create the worker blob), is
handled by a separate function `generate_worker_code()`. You can see how, in the below code snippet, we are building a code string that
sets a `_worker_code` variable with the return value of `generate_worker_code`, and how the contents returned are encapsulated in backticks
so that characters like newlines are still part of the string. Remember when Elea executes this code the outer layer of quotes will be removed,
so `_worker_code` will be an actual variable, and the reults of `generate_worker_code` will be treated as actual code unless we add quotes around it.

```javascript
  let code = "";
  code += "_worker_code = `" + generate_worker_code(statements_simulation_steps, return_val) + "`;\n"
```

### String Escapes
Because we are dealing with several layers of strings it is important that there are no special characters that would break the string encapsulation.
There are currently two known characters that cause issues, backticks and backslashes. These characters can be safely escaped by adding a backslash
before them, which is done by the `escape_string()` function.

This issue is tracked in [Issue #3](https://github.com/CogentRedTester/elea/issues/3).

### Definitions
In order for code to behave as expected in threads we need to ensure that variable and functions from the main thread are defined in all child
threads. This so easily done as Blockly does not provide easy access to these definition strings. When functions are defined by a block, Blockly
will save the code string in an internal array stored at `Blockly.JavaScript.definitions_`. What complicates things is that, because Blockly
populates the array as it iterates through the blocks, any functions which are defined in blocks processed after the thread block will not have
their definitions in the array yet. This necessitates that the code be generated twice, once to generate the function definitions, and again
to extract those definitions for threads. Further complicating things is that Blockly will wipe the contents of `Blockly.JavaScript.definitions_`
whenever it starts to generate code again. Luckily, Blockly does not do this in-place, instead it simply discards the previous array and sets
`definitions_` to point to a new array. This means that the removal of the previous array is left to the JavaScript garbage collector, and hence
by saving a reference to the array during the original code generation we can maintain a copy of the definitions.

The previous definitions array is saved to the `PREV_DEFINITIONS` variable. Additionally, to reduce unnecessary computation there is a
variable, `USING_THREADS`, which is set by the thread blocks. The 2nd generation pass will only occur when `USING_THREADS` is true.

Blockly variables are also included as the first item of the definitions array.

## Import Block
The import block allows a thread to request the value of a specific variable from its parent. It does this by sending a message with an
`import` control code, and with the name of the variable in the `data` field. When the receiving thread receives this message the
MessageHandler will automatically respond to the source thread with the contents of the specified variable. Because Blockly variables are
all declared in the global scope the receiving thread can access the desired variable by simply using the name of the variable in the `self`
object. The value is returned as a normal message to the original thread, and it is the responsibility of the code to ensure that it is received
correctly. The current implementation looks like this:
```JavaScript
  code += "Handler.sendMessage(new Message(Handler.PARENT_ID, '"+input_var+"', 'import'));\n"
  code += input_var+" = ( yield(Handler.recvRequest(new RecvRequest(Handler.PARENT_ID))) ).data;\n"
```