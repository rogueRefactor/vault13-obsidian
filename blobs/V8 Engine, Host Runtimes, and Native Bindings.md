# V8 Engine, Host Runtimes, and Native Bindings

## 1. Core Mental Model: Engine vs. Host

The fundamental distinction in JavaScript execution is the boundary between the **JavaScript Engine** and the **Host Runtime**. V8 is strictly an execution environment; it has no inherent knowledge of system-level resources.

|**Component**|**Definition**|**Examples of Provided APIs**|
|---|---|---|
|**V8 Engine**|A standalone C++ engine that parses, compiles, and executes JavaScript and WebAssembly. It handles memory allocation, garbage collection, and language optimization.|`Array`, `Promise`, `Map`, `Math`, `JSON` (ECMAScript Built-ins)|
|**Node.js (Host)**|A runtime built around V8. It combines V8 with a C++ core, OS bindings, and an asynchronous I/O library (`libuv`) to interact with the underlying system.|`fs`, `process`, `require`, `Buffer`, `setTimeout`|
|**Browser (Host)**|A runtime environment that embeds V8 alongside a rendering engine and web APIs to interact with the user interface and network.|`document`, `window`, `fetch`, `localStorage`|

> **Architectural Axiom:** V8 executes the language; the Host Runtime provides the capabilities. V8 cannot read files, open sockets, or interact with the DOM by itself.

## 2. The V8 Embedding Lifecycle

When a C++ host (like Node.js or a custom runtime) embeds V8, it must systematically construct the JavaScript execution environment before any code can run.

### Phase 1: Engine Initialization

The host initializes the V8 platform, background threads, and garbage collection machinery. At this stage, V8 is awake but lacks an execution environment.

### Phase 2: Instantiating the Isolate and Scope

- **Isolate:** An independent instance of the V8 engine (`v8::Isolate`). It contains its own JS heap, garbage collector, and global state. _One Isolate = One isolated JavaScript world._
    
- **Handle Scope:** C++ memory is distinct from V8 memory. The `v8::HandleScope` manages temporary C++ references to V8 garbage-collected objects (like `v8::String` or `v8::Function`).
    

### Phase 3: Constructing the Global Template and Context

- **Global Object Template:** The host defines the shape of the JavaScript `globalThis` object (`v8::ObjectTemplate`). This is where **Native Bindings** are established.
    
- **Context:** The actual execution environment (`v8::Context`). It populates the global template with ECMAScript built-ins and the host's native bindings.
    

### Phase 4: Compilation and Execution

The host reads a `.js` file as a plain C++ `std::string`, converts it into a V8-managed string (`v8::String::NewFromUtf8`), compiles it into a `v8::Script`, and executes it within the defined Context.

## 3. The JavaScript-to-C++ Boundary (Native Bindings)

A **Native Binding** is a bridge mapping a JavaScript-visible identifier to a C++ callback function.

### Execution Flow Example: `readFile("input.txt")`

When JavaScript calls a host-provided function, control is transferred across the boundary:

1. **JS Invocation:** V8 encounters `readFile("input.txt")`.
    
2. **Global Lookup:** V8 recognizes `readFile` as a mapped native callback, not a JS function.
    
3. **Context Switching:** V8 halts JS execution, packages arguments into `v8::FunctionCallbackInfo`, and triggers the bound C++ function.
    
4. **Type Conversion (JS → C++):** The C++ binding extracts the JS string (`args[0]`) and converts it to a C++ string (`v8::String::Utf8Value`).
    
5. **System Call:** C++ executes the OS-level file read using standard I/O streams.
    
6. **Type Conversion (C++ → JS):** C++ converts the resulting `std::string` back into a `v8::String`.
    
7. **Return:** C++ assigns the string to the return value slot (`args.GetReturnValue().Set()`). V8 resumes JS execution, handing the value back to the script.
    

## 4. Taxonomy of JavaScript Identifiers

To understand V8's boundaries, you must categorize identifiers into three distinct groups:

|**Category**|**Source**|**Description**|**Examples**|
|---|---|---|---|
|**Keywords**|Language Grammar|Parsed directly by V8 as syntax. They cannot be used as native binding names (e.g., exposing a C++ function named `if` breaks compilation).|`if`, `for`, `class`, `const`, `return`|
|**Built-ins**|V8 Engine|Standard ECMAScript objects and functions provided natively by V8's internal implementation.|`Object`, `Array`, `Date`, `Math`|
|**Native Bindings**|Host Runtime|Functions injected into the global context by the embedding C++ program to expose system operations.|`readFile`, `print`, `fs`, `document`|

_Note: There is no hard technical limit on the number of native bindings a host can inject, though practical limits apply regarding memory, startup time, and namespace collision._

## 5. V8 Capabilities vs. Host Responsibilities

|**V8 Natively Handles**|**Host Runtime Must Provide**|
|---|---|
|Parsing and compiling JS syntax|File system and OS interactions|
|Garbage collection and memory management|Network sockets and HTTP implementations|
|Generating optimized machine code (JIT)|Process metrics (cwd, env vars, exit codes)|
|Executing WebAssembly|The DOM, Window, or Browser Storage|
|Internal profiling and execution contexts|Module systems (e.g., `require()`, CommonJS)|
|Executing callback functions|**The Event Loop and Timer scheduling** (`setTimeout`)|

**A Note on the Event Loop:** While V8 executes the code inside a `setTimeout` callback, it is the **Host Runtime** (e.g., Node's `libuv` or the browser) that tracks the passage of time, schedules the callback, and instructs V8 exactly _when_ to execute it.
# V8, Node.js, and Native Bindings

## Core Mental Model

```txt
V8 is a JavaScript/WebAssembly engine.

Node.js is a runtime built around V8.

Node.js = V8 + C++ core + libuv + OS bindings + JS APIs
Chrome  = V8 + browser engine + DOM + Web APIs
```

V8 can execute JavaScript, but it does not automatically provide system-level abilities like file access, networking, environment variables, timers, or process control.

Those abilities are added by the **host runtime**.

```txt
V8:
  Runs JavaScript.

Host runtime:
  Gives JavaScript powers outside the language.
```

Examples:

```txt
Array, Object, Promise, Map, Set, Math
  → JavaScript / V8 built-ins

fs, process, require, Buffer, setTimeout
  → Node.js / host runtime APIs

document, window, localStorage, fetch
  → Browser APIs
```

> [!important]  
> V8 does not know how to read files, open sockets, access the OS, or provide DOM APIs by itself. It only runs JavaScript and allows the host program to expose native functions into JavaScript.

---

## V8 Embedding Example

This is a tiny Node-like runtime written in C++.

It does four important things:

```txt
1. Starts V8
2. Creates a JavaScript execution context
3. Binds C++ functions into JavaScript
4. Loads and runs a .js file
```

### C++ Embedder

```cpp
// embedder.cc

#include <fstream>
#include <iostream>
#include <memory>
#include <string>

#include "libplatform/libplatform.h"
#include "v8.h"

std::string ReadFile(const std::string& path) {
    std::ifstream file(path);
    return std::string(
        std::istreambuf_iterator<char>(file),
        std::istreambuf_iterator<char>()
    );
}

// JS: print("hello")
void Print(const v8::FunctionCallbackInfo<v8::Value>& args) {
    v8::Isolate* isolate = args.GetIsolate();

    for (int i = 0; i < args.Length(); i++) {
        v8::String::Utf8Value value(isolate, args[i]);
        std::cout << *value;
    }

    std::cout << std::endl;
}

// JS: readFile("input.txt")
void ReadFileBinding(const v8::FunctionCallbackInfo<v8::Value>& args) {
    v8::Isolate* isolate = args.GetIsolate();

    if (args.Length() < 1) {
        args.GetReturnValue().Set(v8::String::NewFromUtf8Literal(isolate, ""));
        return;
    }

    v8::String::Utf8Value path(isolate, args[0]);
    std::string content = ReadFile(*path);

    args.GetReturnValue().Set(
        v8::String::NewFromUtf8(
            isolate,
            content.c_str(),
            v8::NewStringType::kNormal
        ).ToLocalChecked()
    );
}

int main(int argc, char* argv[]) {
    if (argc < 2) {
        std::cerr << "Usage: ./embedder script.js\n";
        return 1;
    }

    v8::V8::InitializeICUDefaultLocation(argv[0]);
    v8::V8::InitializeExternalStartupData(argv[0]);

    std::unique_ptr<v8::Platform> platform = v8::platform::NewDefaultPlatform();
    v8::V8::InitializePlatform(platform.get());
    v8::V8::Initialize();

    v8::Isolate::CreateParams create_params;
    create_params.array_buffer_allocator =
        v8::ArrayBuffer::Allocator::NewDefaultAllocator();

    v8::Isolate* isolate = v8::Isolate::New(create_params);

    {
        v8::Isolate::Scope isolate_scope(isolate);
        v8::HandleScope handle_scope(isolate);

        v8::Local<v8::ObjectTemplate> global = v8::ObjectTemplate::New(isolate);

        global->Set(
            isolate,
            "print",
            v8::FunctionTemplate::New(isolate, Print)
        );

        global->Set(
            isolate,
            "readFile",
            v8::FunctionTemplate::New(isolate, ReadFileBinding)
        );

        v8::Local<v8::Context> context =
            v8::Context::New(isolate, nullptr, global);

        v8::Context::Scope context_scope(context);

        std::string js_code = ReadFile(argv[1]);

        v8::Local<v8::String> source =
            v8::String::NewFromUtf8(
                isolate,
                js_code.c_str(),
                v8::NewStringType::kNormal
            ).ToLocalChecked();

        v8::Local<v8::Script> script =
            v8::Script::Compile(context, source).ToLocalChecked();

        script->Run(context).ToLocalChecked();
    }

    isolate->Dispose();
    v8::V8::Dispose();
    v8::V8::DisposePlatform();

    delete create_params.array_buffer_allocator;

    return 0;
}
```

### JavaScript File

```js
// app.js

const content = readFile("input.txt");

print("Content from C++ file system binding:");
print(content);
```

### Input File

```txt
// input.txt

Hello from a real file.
JavaScript asked C++ to read this.
```

---

## Sequential Execution Flow

When this command runs:

```bash
./embedder app.js
```

the flow is:

```txt
C++ program starts
        ↓
V8 is initialized
        ↓
A V8 isolate is created
        ↓
A JavaScript context is created
        ↓
C++ functions are attached to the JS global object
        ↓
app.js is read as plain text
        ↓
The JS source text is converted into a V8 string
        ↓
V8 compiles the JS source
        ↓
V8 executes the JS code
        ↓
JS calls readFile("input.txt")
        ↓
V8 jumps into the bound C++ function
        ↓
C++ reads input.txt
        ↓
C++ converts the result into a JS string
        ↓
V8 returns that string back to JS
        ↓
JS continues execution
```

---

## V8 Initialization

This part starts the V8 engine:

```cpp
v8::V8::InitializeICUDefaultLocation(argv[0]);
v8::V8::InitializeExternalStartupData(argv[0]);

std::unique_ptr<v8::Platform> platform = v8::platform::NewDefaultPlatform();
v8::V8::InitializePlatform(platform.get());
v8::V8::Initialize();
```

This prepares the JavaScript engine machinery:

```txt
parser
compiler
runtime internals
string handling
memory management
garbage collection
platform support
```

At this stage, no JavaScript has run yet.

---

## Isolate

```cpp
v8::Isolate* isolate = v8::Isolate::New(create_params);
```

An `Isolate` is one independent V8 engine instance.

```txt
Isolate =
  separate JS heap
  separate garbage collector
  separate runtime state
  separate global environment
```

Mental model:

```txt
One isolate = one isolated JavaScript world
```

---

## Handle Scope

```cpp
v8::Isolate::Scope isolate_scope(isolate);
v8::HandleScope handle_scope(isolate);
```

These tell V8 that the current C++ code is operating inside this isolate.

The `HandleScope` manages temporary references to V8 objects.

For example:

```txt
v8::String
v8::Object
v8::Function
v8::Script
```

These objects live inside the V8 heap, not normal C++ memory.

---

## Global Object Template

```cpp
v8::Local<v8::ObjectTemplate> global =
    v8::ObjectTemplate::New(isolate);
```

This prepares the shape of the JavaScript global object.

In JavaScript, global names may look like this:

```js
console
setTimeout
process
Buffer
readFile
print
```

But V8 alone does not provide all of these.

The host decides what extra global functions or objects to expose.

---

## Native Function Binding

The binding happens here:

```cpp
global->Set(
    isolate,
    "readFile",
    v8::FunctionTemplate::New(isolate, ReadFileBinding)
);
```

This creates a mapping:

```txt
JavaScript name     C++ callback
-------------------------------------
readFile        →   ReadFileBinding(...)
```

So when JavaScript does:

```js
readFile("input.txt");
```

V8 internally knows:

```txt
Call the C++ function ReadFileBinding(...)
```

Another binding:

```cpp
global->Set(
    isolate,
    "print",
    v8::FunctionTemplate::New(isolate, Print)
);
```

Mapping:

```txt
JavaScript name     C++ callback
-------------------------------------
print           →   Print(...)
```

> [!important]  
> This is the core bridge: C++ exposes a function into the JavaScript context, and V8 lets JavaScript call it as if it were a normal JS function.

---

## Context

```cpp
v8::Local<v8::Context> context =
    v8::Context::New(isolate, nullptr, global);
```

A `Context` is the actual JavaScript execution environment.

It contains:

```txt
global object
global functions
built-in JS objects
scope environment
```

Because the global template included `readFile` and `print`, JavaScript now sees:

```js
readFile(...)
print(...)
```

as global functions.

---

## Loading JavaScript

```cpp
std::string js_code = ReadFile(argv[1]);
```

If the program was run as:

```bash
./embedder app.js
```

then:

```txt
argv[1] = "app.js"
```

The file content is read as a normal C++ string:

```cpp
std::string js_code
```

At this point, the JavaScript code is just text.

V8 has not executed it yet.

---

## Converting Source Text into V8 String

```cpp
v8::Local<v8::String> source =
    v8::String::NewFromUtf8(
        isolate,
        js_code.c_str(),
        v8::NewStringType::kNormal
    ).ToLocalChecked();
```

V8 cannot compile a plain C++ `std::string`.

The C++ string must be converted into:

```cpp
v8::String
```

Now the JS source code exists inside V8-managed memory.

---

## Compiling JavaScript

```cpp
v8::Local<v8::Script> script =
    v8::Script::Compile(context, source).ToLocalChecked();
```

V8 parses and compiles the JavaScript source.

Example source:

```js
const content = readFile("input.txt");

print("Content from C++ file system binding:");
print(content);
```

V8 understands:

```txt
const
function calls
string literals
variable assignment
global lookup
```

It also sees that `readFile` and `print` exist in the context’s global object.

---

## Running JavaScript

```cpp
script->Run(context).ToLocalChecked();
```

Now JavaScript execution begins.

The first line is:

```js
const content = readFile("input.txt");
```

V8 evaluates the right side first:

```js
readFile("input.txt")
```

This is where JavaScript crosses into C++.

---

## JS to C++ Boundary

JavaScript calls:

```js
readFile("input.txt")
```

But `readFile` was created from:

```cpp
v8::FunctionTemplate::New(isolate, ReadFileBinding)
```

So V8 calls:

```cpp
ReadFileBinding(args)
```

The JS argument:

```js
"input.txt"
```

arrives in C++ as:

```cpp
args[0]
```

The callback signature is:

```cpp
void ReadFileBinding(
    const v8::FunctionCallbackInfo<v8::Value>& args
)
```

`args` contains:

```txt
arguments passed from JS
current isolate
return value slot
callback metadata
```

---

## Converting JS Values to C++ Values

Inside the C++ binding:

```cpp
v8::String::Utf8Value path(isolate, args[0]);
```

This converts the JS value:

```js
"input.txt"
```

into something C++ can use:

```cpp
const char*
```

Then C++ reads the file:

```cpp
std::string content = ReadFile(*path);
```

This is a real system-level operation.

JavaScript itself did not read the file.

C++ did.

---

## Returning from C++ to JavaScript

C++ has the result as:

```cpp
std::string content
```

But JavaScript cannot directly receive a `std::string`.

So C++ converts it into a V8 string:

```cpp
v8::String::NewFromUtf8(
    isolate,
    content.c_str(),
    v8::NewStringType::kNormal
).ToLocalChecked()
```

Then it sets the JavaScript return value:

```cpp
args.GetReturnValue().Set(...);
```

Meaning:

```txt
Return this value back to JavaScript
```

So this JavaScript line:

```js
const content = readFile("input.txt");
```

receives a normal JS string.

From JS’s point of view:

```js
const content = "Hello from a real file.\nJavaScript asked C++ to read this.";
```

---

## Complete Boundary Flow

For this line:

```js
const content = readFile("input.txt");
```

the internal flow is:

```txt
JS starts executing line
        ↓
V8 sees function call readFile(...)
        ↓
V8 checks the global object
        ↓
readFile points to a native C++ callback
        ↓
V8 packages JS arguments into FunctionCallbackInfo
        ↓
V8 calls C++ function ReadFileBinding(args)
        ↓
C++ extracts args[0]
        ↓
C++ converts JS string to C++ string
        ↓
C++ reads file using OS/file APIs
        ↓
C++ gets file content
        ↓
C++ converts std::string to v8::String
        ↓
C++ sets args.GetReturnValue()
        ↓
V8 returns that value into JavaScript
        ↓
JS assigns it to content
```

---

## Calling Another Native Binding

Next JS line:

```js
print("Content from C++ file system binding:");
```

`print` is also a C++ binding.

JavaScript calls:

```js
print(...)
```

V8 jumps into:

```cpp
void Print(const v8::FunctionCallbackInfo<v8::Value>& args)
```

Inside C++:

```cpp
v8::String::Utf8Value value(isolate, args[i]);
std::cout << *value;
```

So JavaScript string values are converted into C++ strings and printed using:

```cpp
std::cout
```

Then JavaScript continues.

---

## Keywords, Built-ins, and Bindings

These are different things.

```txt
1. JavaScript keywords
   if, for, return, class, const, let, async, await

2. JavaScript built-ins
   Array, Object, Promise, Map, Set, Math, JSON, Date

3. Host/native bindings
   readFile, print, fs, process, setTimeout, document
```

---

## JavaScript Keywords

Keywords are part of JavaScript grammar.

Examples:

```js
if
for
while
return
class
function
const
let
```

V8 parses these directly as syntax.

For example:

```js
if (x > 10) {
  print("large");
}
```

V8 does not look up `if` like this:

```js
globalThis.if
```

`if` is not a global function.

It is syntax.

```txt
if       → JavaScript grammar keyword
readFile → global function binding
```

---

## JavaScript Built-ins

V8 provides ECMAScript built-ins.

Examples:

```js
Object
Array
Function
Promise
Map
Set
WeakMap
Date
RegExp
Error
JSON
Math
```

These work in plain V8 because they belong to the JavaScript language environment:

```js
const arr = [1, 2, 3];
const doubled = arr.map(x => x * 2);

const map = new Map();
map.set("name", "Arpan");

const p = Promise.resolve(10);
```

---

## Native Bindings

Native bindings are functions or objects that the host exposes to JavaScript.

In this toy runtime:

```txt
print
readFile
```

In Node.js:

```txt
fs
http
net
process
Buffer
require
```

In browsers:

```txt
window
document
fetch
localStorage
navigator
```

V8 does not decide these.

The host runtime decides them.

---

## Number of Native Bindings

There is no fixed number of native bindings that V8 allows.

A host can expose many native functions:

```cpp
global->Set(isolate, "readFile", FunctionTemplate::New(isolate, ReadFileBinding));
global->Set(isolate, "writeFile", FunctionTemplate::New(isolate, WriteFileBinding));
global->Set(isolate, "deleteFile", FunctionTemplate::New(isolate, DeleteFileBinding));
global->Set(isolate, "openSocket", FunctionTemplate::New(isolate, OpenSocketBinding));
global->Set(isolate, "spawnProcess", FunctionTemplate::New(isolate, SpawnProcessBinding));
```

Conceptually:

```txt
You can expose as many bindings as you want.
```

Practical limits:

```txt
memory
startup cost
maintainability
security
API design
name collisions
```

Usually APIs are grouped instead of exposed globally:

```js
fs.readFile()
fs.writeFile()
net.openSocket()
process.exit()
```

instead of:

```js
readFile()
writeFile()
openSocket()
exit()
```

---

## Keyword Names as Bindings

You should not expose native functions using keyword names.

Bad idea:

```cpp
global->Set(
    isolate,
    "if",
    v8::FunctionTemplate::New(isolate, SomeCppFunction)
);
```

This JS is invalid:

```js
if("hello")
```

because `if` is parsed as syntax.

But this may still work as property access:

```js
globalThis["if"]("hello");
```

Because `"if"` is now just a property key.

```txt
if()
  → invalid, because if is syntax

globalThis["if"]()
  → valid, because "if" is a string property name
```

---

## Core Abilities of V8

V8 can:

```txt
parse JavaScript
compile JavaScript
execute JavaScript
optimize JavaScript
manage JavaScript memory
garbage collect JavaScript heap objects
provide ECMAScript built-ins
execute WebAssembly
allow C++ applications to embed it
allow C++ to expose native functions to JavaScript
```

---

## Parsing JavaScript

V8 understands JavaScript syntax:

```js
let x = 10;

if (x > 5) {
  x++;
}

class User {
  constructor(name) {
    this.name = name;
  }
}
```

This is language-level work.

No Node.js or browser API is required.

---

## Executing JavaScript

V8 can execute pure JavaScript computation:

```js
function add(a, b) {
  return a + b;
}

const result = add(10, 20);
```

This needs only the JavaScript engine.

---

## Memory Management

When JavaScript creates objects:

```js
const user = {
  name: "Arpan",
  age: 25
};

const arr = [1, 2, 3];
```

V8 allocates memory for those values on the V8 heap.

V8 also garbage-collects values that are no longer reachable.

V8 manages:

```txt
objects
arrays
strings
functions
closures
prototype chains
hidden classes/internal object shapes
garbage collection
```

---

## Optimization

V8 does not simply interpret JavaScript forever.

Mental model:

```txt
JS source code
   ↓
parser
   ↓
bytecode
   ↓
interpreter runs it
   ↓
V8 observes hot code
   ↓
optimizing compiler generates faster machine code
```

Example:

```js
function sum(arr) {
  let ans = 0;

  for (const x of arr) {
    ans += x;
  }

  return ans;
}
```

If this function runs many times, V8 may optimize it internally.

---

## WebAssembly

V8 can also execute WebAssembly.

So V8 is not only:

```txt
JavaScript engine
```

but more accurately:

```txt
JavaScript + WebAssembly engine
```

---

## Embedding

C++ applications can embed V8.

That means a C++ program can:

```txt
start V8
create a JS context
run JS code
expose C++ functions to JS
receive values back from JS
```

This is the same broad idea behind Node.js.

Node.js is much larger, but the core concept is similar:

```txt
C++ host embeds V8
C++ exposes native abilities
JavaScript calls those abilities
V8 transfers control between JS and C++
```

---

## What V8 Cannot Do Alone

V8 cannot directly provide:

```txt
file system access
network sockets
HTTP server APIs
environment variables
process control
stdin/stdout abstractions
DOM
window/document
browser storage
Node.js module system
require/module/exports
Node.js Buffer
OS-level timers/event loop behavior
```

---

## File System Access

This is not V8 by itself:

```js
const fs = require("fs");
const data = fs.readFileSync("input.txt", "utf8");
```

This requires Node.js.

V8 can run JavaScript, but Node provides:

```txt
fs module
module system
native C++ file bindings
libuv / OS integration
```

---

## Process Access

This is also not V8 by itself:

```js
process.env
process.cwd()
process.exit()
```

`process` is provided by Node.js.

V8 does not automatically know:

```txt
current working directory
environment variables
process ID
OS signals
exit code
stdin/stdout
```

---

## DOM Access

This is not V8 by itself:

```js
document.querySelector("button");
window.location.href;
document.body.innerHTML = "Hello";
```

The DOM is provided by the browser environment.

```txt
V8 understands JavaScript.
Chrome provides document/window/DOM APIs.
```

---

## Browser APIs

These are browser APIs, not pure V8:

```js
fetch(...)
localStorage
navigator
location
document
window
alert
requestAnimationFrame
```

V8 can execute the JavaScript that calls these APIs, but the browser must provide the actual APIs.

---

## Timers and Event Loop

This is not only V8:

```js
setTimeout(() => {
  console.log("later");
}, 1000);
```

V8 can execute the callback function.

But the host runtime must provide:

```txt
timer storage
clock checking
event loop
callback scheduling
callback invocation
```

Mental model:

```txt
V8:
  Can run the callback.

Host runtime:
  Knows when 1000ms passed.
  schedules the callback.
  asks V8 to execute it.
```

---

## Node.js Layering

When you write Node.js code:

```js
const fs = require("fs");
const data = fs.readFileSync("input.txt", "utf8");
```

the rough layered flow is:

```txt
Your JS code
    ↓
Node.js JS library layer
    ↓
Node.js internal binding layer
    ↓
C++ code
    ↓
libuv / OS system calls
    ↓
result comes back
    ↓
JS receives result / callback / promise
```

Our toy runtime skipped most layers and directly exposed:

```js
readFile(...)
```

as a global function.

So the toy version is:

```txt
JS code
    ↓
V8 native callback
    ↓
C++ function
    ↓
OS/file API
    ↓
C++ returns value
    ↓
JS receives value
```

---

## Final Summary

```txt
V8:
  Executes JavaScript and WebAssembly.
  Provides ECMAScript built-ins.
  Manages JS memory.
  Optimizes JS execution.
  Allows native C++ bindings.

V8 does not:
  provide Node.js APIs,
  browser APIs,
  file access,
  networking,
  process APIs,
  DOM,
  timers,
  or module systems by itself.

Node.js:
  embeds V8,
  adds system-level C++ bindings,
  exposes those bindings through JavaScript APIs.

Native binding:
  a mapping from a JavaScript-visible name
  to a C++ callback function.

Example:
  readFile("input.txt")
      ↓
  V8 calls C++ ReadFileBinding(...)
      ↓
  C++ reads file
      ↓
  C++ returns v8::String
      ↓
  JavaScript receives normal string
```

> [!summary]  
> V8 gives JavaScript execution. The host runtime gives JavaScript access to the outside world.