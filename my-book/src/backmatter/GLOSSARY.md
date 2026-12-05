# Programming Code Glossary

A shared reference for general computer science, all 13 language curricula, and the Bash and PowerShell terminal tracks. Find a term in the shared vocabulary or the relevant language section, then use that track's INDEX.md or lesson sequence to locate instruction. Definitions distinguish concepts that are easy to confuse.

## Shared computer science vocabulary

### Algorithm

A finite, ordered method for solving a problem. It defines steps, decisions, inputs, and expected outputs; a program implements an algorithm.

### Argument

The actual value supplied to a function call. The parameter is the receiving name in the function definition.

### Assignment

Storing a value in a variable or assignable location. Assignment is not equality comparison.

### Boolean

A logical value that is true or false. Python spells literals True and False; the other languages use lowercase.

### Bug

A defect causing a crash, incorrect result, or unmet requirement.

### Class

A definition describing data and behavior for a kind of object.

### Compiler

A program translating source code and reporting compile-time problems. Java compiles to JVM bytecode; TypeScript emits JavaScript.

### Condition

An expression deciding which branch runs or whether a loop continues. Java requires Boolean conditions; Python and JavaScript also allow truth-value testing.

### Constant

A binding that cannot be reassigned. This does not necessarily make the referenced object immutable.

### Data type

A classification defining possible values and valid operations, such as integer, string, Boolean, array, or object.

### Debugging

Systematically reproducing a problem, narrowing its cause, inspecting state, testing a hypothesis, correcting the defect, and retesting.

### Declaration

An instruction introducing a name such as a variable, function, class, or type. Initialization gives a variable its first value.

### Expression

A combination of values, names, operators, and calls evaluated to produce a value.

### Function

A callable unit of code performing a task. It may accept parameters and return a result.

### Input

Data received from a person, file, command line, network, or another system. Validate external input.

### Instance

One particular object created from a class.

### Iteration

One repetition of a loop body, or traversal of a sequence or collection.

### Library

Reusable code packaged for use by programs. A standard library ships with a language or runtime.

### Literal

A value written directly in source code, such as 42, 3.5, a quoted string, or true.

### Loop

A control-flow structure repeating instructions. for commonly traverses items; while repeats while a condition is true.

### Method

A function associated with an object or class.

### Module

A file or unit grouping code and exposing selected names for reuse.

### Object

A value grouping data and often behavior. Java objects are class instances; JavaScript and TypeScript also have flexible property objects.

### Operator

A symbol or keyword performing an operation, such as arithmetic, comparison, or logic.

### Parameter

A named variable in a function definition that receives an argument from the caller.

### Return value

The value a function or method gives back to its caller.

### Scope

The region of code where a name can be accessed. Local, block, function, and module scope rules differ by language.

### Statement

A complete instruction such as a declaration, assignment, conditional, loop, or return.

### String

A sequence of text characters. Strings are immutable in all languages covered.

### Syntax

Formal rules defining valid source-code structure. Valid syntax does not guarantee correct logic.

### Testing

Checking program behavior against expected outcomes. Unit tests focus on a small function or method.

### Variable

A named binding used to refer to a value. Declaration, assignment, mutability, and type rules vary by language.


### Ahead-of-time compilation

Translation of source code into a target form before the program is run, commonly machine code or bytecode. AOT compilation can catch detectable errors early and support optimized deployment, but it adds a build step and does not prove runtime correctness.

### Algorithmic complexity

A description of how an algorithm's resource use grows as input size grows. Time complexity estimates work; space complexity estimates additional memory. Big O notation describes an asymptotic upper bound and is not a direct measurement of elapsed time.

### Base case

A condition in a recursive function that returns a result without making another recursive call. A reachable base case is necessary for recursion to terminate.

### Big O notation

A notation describing an algorithm's asymptotic growth rate, such as O(n), O(n²), or O(log n). It helps compare scalability while abstracting away machine-specific constants and lower-order terms.

### Child process

A process started by another process. A child commonly inherits a copy of its parent's environment at launch, but it cannot normally change the parent's variables or environment.

### Computational paradigm

A broad style for organizing computation, such as procedural, functional, or object-oriented programming. Languages often support several paradigms.

### Environment variable

A named string value stored in a process environment and commonly used to configure programs. A child process usually inherits environment values present when it starts; changing a child process's environment does not change its parent.

### Error handling

Program behavior for detecting, reporting, recovering from, or safely stopping after an error. It may use return values, result types, exceptions, retries, validation, or cleanup, depending on the language and situation.

### Exception

An object or runtime mechanism representing an exceptional condition that interrupts normal control flow. Languages differ in whether exceptions are checked, unchecked, or the primary error-reporting mechanism.

### Functional programming

A programming paradigm emphasizing function composition, expressions, immutable data, and minimizing side effects. Functional techniques can be used within languages that are not purely functional.

### Global scope

The widest ordinary variable scope available in a program or execution environment. Global state can create hidden dependencies; explicit parameters and return values are often easier to test and maintain.

### Hybrid execution model

A workflow combining compilation and runtime execution. For example, source may compile to bytecode or an intermediate representation that a virtual machine interprets or compiles just in time.

### Interpreted execution

Execution in which an interpreter or runtime evaluates program instructions, often without a separate native executable being the learner-visible build output. A runtime may still compile internally.

### Just-in-time compilation

Compilation performed during program execution, often by a runtime that identifies frequently executed code and translates it into optimized machine code.

### Logging

Recording diagnostic events about program execution. Logging supports investigation and monitoring; it does not itself recover from an error or make invalid data safe to use.

### Local scope

The region associated with a function, block, or other local construct where a name can be accessed. The exact lifetime and visibility rules vary by language.

### Mutable value

A value whose contents or state can be changed after creation. Mutability is distinct from rebinding a variable to a different value.

### Nested loop

A loop whose body contains another loop. If each of two nested loops scales with n, the repeated work may grow proportionally to n²; additional nesting can increase growth further.

### Object-oriented programming

A paradigm organizing software around objects that combine state and behavior. Common concepts include encapsulation, composition, inheritance, and polymorphism; not every object system uses classes.

### Parameter

A named input declared by a function, method, command, or procedure. The argument is the value supplied by the caller.

### Procedural programming

A paradigm organizing a program as an ordered sequence of operations grouped into procedures or functions. It can be clear and direct, but uncontrolled shared mutable state can make large programs difficult to maintain.

### Process

An instance of a running program with its own execution state and operating-system resources. Processes communicate through defined mechanisms rather than sharing ordinary local variables automatically.

### Recursion

A technique in which a function calls itself directly or indirectly to solve a problem in smaller or related steps. Correct recursion requires a reachable base case and progress toward it; deep calls can exhaust the call stack.

### Return value

The result a function or method gives back to its caller. Some languages or constructs also produce values implicitly; others distinguish returning a value from producing output.

### Side effect

A change or interaction beyond calculating a value, such as modifying shared state, writing a file, printing output, or sending a network request. Controlling side effects can make code easier to reason about and test.

### Stack overflow

A failure caused when execution requires more call-stack space than is available, often due to deep or unbounded recursion. An infinite recursive cycle can cause this even when each individual call is small.

### Subshell

A child shell environment created to run commands separately from the current shell. In Bash, pipeline components commonly run in subshells, so variable assignments made there may not affect the parent shell.

### Termination condition

A condition or finite boundary that causes a loop or recursive process to stop. A loop should have a reason it will eventually terminate, not merely a condition that is expected to change.

### Time complexity

An estimate of how an algorithm's running work grows with input size. It is usually expressed with asymptotic notation such as O(n) or O(n²), not as a guaranteed number of seconds.

### Validation

Checking that input or data meets required rules before relying on it. Validate data at trust boundaries, including user input, files, network responses, and environment configuration.

### Virtual machine

A software execution environment that runs an intermediate representation or bytecode and provides services such as memory management, runtime checks, and platform abstraction. A virtual machine is not necessarily a full emulation of a physical computer.

### Word splitting

A shell operation that can divide the result of an unquoted expansion into multiple words based on the shell's field-separator rules. In Bash, quoting an expansion such as "$name" generally preserves it as one argument.

### Filename expansion

A shell operation, also called globbing, that expands unquoted wildcard patterns such as *.txt into matching pathnames. Quoting prevents ordinary wildcard characters in a variable's value from being treated as patterns.

### Pipeline

A mechanism connecting the output of one command or operation to the input of another. Bash pipelines commonly connect byte or text streams; PowerShell pipelines pass .NET objects between commands.

### Object pipeline

PowerShell's pipeline model, in which commands typically pass structured .NET objects with properties and methods rather than only formatted text. Formatting a value for display is not the same as preserving its original object structure.


## Python glossary

### __init__

Initialization method called when an instance is initialized. Commonly assigns self attributes; allocation itself involves __new__.

### __name__ and main guard

Module attribute equal to __main__ when run as entry point. The if __name__ == __main__ guard protects entry-point code from running on import.

### append()

List method adding one item to the same list. It mutates the list and returns None.

### break and continue

break exits the nearest loop. continue skips the rest of the current iteration and proceeds to the next.

### dict

Mutable mapping of keys to values. Keys must be hashable; values can be any objects.

### elif

Additional conditional branch evaluated only if earlier conditions are false. Python uses elif, not else if.

### except and finally

except handles a matching exception. finally is used for cleanup and runs whether or not an exception occurred, subject to process termination.

### float and int

float is binary floating point; many decimal fractions are approximate. int is arbitrary precision in ordinary Python implementations.

### for and while

for iterates over an iterable. while repeats while its condition is true.

### F-string

String prefixed with f that evaluates expressions in braces, for example f-string interpolation of a name.

### import

Loads a module and binds names for use, such as importing math.

### input()

Reads one line from standard input and returns a string. Convert it before numeric operations.

### is and is not

Identity comparisons testing whether references are the same object. Use == for value equality; is None is conventional.

### Iterable

Object supplying members one at a time, such as list, tuple, string, dictionary, set, or range.

### len()

Returns number of items in a collection or code points in a string, not necessarily user-perceived Unicode characters.

### list and tuple

list is mutable and ordered. tuple is ordered and immutable; a one-item tuple needs a trailing comma.

### None

Singleton meaning absence of a value. Compare using is None.

### open() and file modes

Opens a file. r reads, w writes and truncates, a appends. Prefer a with statement and specify UTF-8 encoding.

### range()

Arithmetic sequence used in loops. Stop is excluded: range(3) yields 0, 1, 2.

### return

Ends a function and optionally sends a value to caller. Falling off the end returns None.

### set

Mutable collection of unique hashable elements; no positional indexing.

### Slicing

Selects a sequence portion with start, stop, and optional step; start is included and stop excluded.

### with and context manager

Managed context with reliable cleanup. File contexts close files automatically through the context-manager protocol.

### Comprehension

Concise collection construction from an iterable, optionally filtered. Use a loop when clearer.

### Docstring

String literal first in a module, class, or function, stored in __doc__ and used to document behavior.

### Exception

Object representing an error. Common types include ValueError, TypeError, KeyError, IndexError, and FileNotFoundError.

### Generator

Iterator-producing function or expression yielding values lazily. Generator functions use yield.

### Lambda

Small anonymous function expression containing one expression. Use def for multi-statement or documented functions.

### MRO

Method Resolution Order: order Python searches base classes for attributes, especially with multiple inheritance.

### Mutable and immutable

Lists and dictionaries can change in place; strings, integers, and tuples cannot. A variable can be rebound either way.

### PEP 8

Python style guide recommending four-space indentation and snake_case names for functions and variables.

### Property

Managed attribute commonly created with property decorator, allowing attribute-style access with getter/setter logic.

### Type hint

Optional syntax describing expected types. Not generally enforced by Python at runtime; static tools can analyze hints.

### Virtual environment

Isolated Python interpreter/package context. The course uses uv to create and manage the project's `.venv`, install dependencies, and run commands without global pip installation.

### uv

A Python version, project, and package manager. `uv init` creates project configuration, `uv add package` installs and records a project dependency, `uv run command` executes inside the managed environment, `uv sync` installs the dependencies recorded in the project files, and `uv tree` displays the dependency tree. uv manages the project-local `.venv` and can install Python interpreters.

## JavaScript glossary

### Array

Indexed ordered collection that can change length. Methods include push, pop, map, filter, find, reduce, and forEach.

### async and await

An async function always returns a Promise. await waits for a Promise inside an async function without blocking the whole event loop.

### BigInt

Primitive for integers beyond Number's safe range. BigInt and Number arithmetic cannot be mixed directly.

### const, let, and var

const is block-scoped and cannot be reassigned; let is block-scoped and reassignable; var is function-scoped legacy syntax.

### console.log()

Writes values to the console; common terminal output in Node.js, not a file-writing API.

### Destructuring

Extracts array elements or object properties into variables.

### Event loop

Coordinates synchronous call-stack execution, queued callbacks, and asynchronous completions. Long synchronous work delays other tasks.

### export and import

ES module declarations exposing and bringing in bindings. Dynamic import returns a Promise.

### filter, map, and forEach

filter creates an array of passing elements; map creates a transformed array; forEach calls a callback and returns undefined.

### for...of and for...in

for...of iterates values from an iterable; for...in iterates enumerable property keys.

### Map and Set

Map stores key-value pairs with arbitrary key types. Set stores unique values.

### NaN

Special Number value for invalid numeric results. It is not equal to itself; use Number.isNaN().

### null and undefined

null represents intentional absence of an object value. undefined commonly means missing, uninitialized, or no returned value.

### Number

IEEE 754 binary64 numeric primitive. Use Number.isFinite() and Number.isSafeInteger() where appropriate.

### Object

Property collection. Ordinary keys are strings or symbols; use Map for arbitrary key types.

### package.json

Node project metadata. Its type field selects ES module or CommonJS interpretation for .js files in that package scope.

### Promise

Represents an asynchronous result that is pending, fulfilled, or rejected. Handle with then/catch or async/await.

### readline

Node built-in module for line-by-line input from a stream such as standard input.

### require() and CommonJS

require loads modules using Node's CommonJS system; module.exports exposes values. ES modules use import.

### Spread syntax

Expands iterables or object properties. Array/object spreads make shallow copies, not deep clones.

### Strict equality ===

Compares without loose equality coercion. Preferred for most comparisons; objects compare by identity.

### Template literal

Backtick-delimited string supporting multiline text and expression interpolation.

### Arrow function

Function expression using arrow syntax. It has no own this or arguments; not interchangeable with every traditional function.

### Callback and closure

Callback is a function passed to be called later. Closure is a function plus access to surrounding lexical variables.

### ECMAScript

Standard defining JavaScript syntax and semantics. Node and browsers add different host APIs.

### Hoisting

Processing declarations before scope execution. Function declarations and var differ from let/const temporal-dead-zone behavior.

### JSON

Text format for objects, arrays, strings, numbers, booleans, and null. Use JSON.parse() and JSON.stringify().

### Node.js and npm

Node.js runs JavaScript outside browsers. npm manages dependencies, scripts, and lockfiles. Use `npm install` or `npm install --save-dev` in the project directory to keep dependencies local.

### npx

npm's package-execution command. It runs a package binary from the current project's dependencies when available, or can fetch a package into npm's cache for one-off execution. Prefer project-local development dependencies and `npx` or npm scripts over global npm installs.

### Prototype

Object used in property lookup when a property is not found directly.

### Type coercion and truthiness

Coercion converts types automatically or explicitly. Falsy values include false, 0, empty string, null, undefined, and NaN; empty arrays/objects are truthy.

## TypeScript glossary

### any and unknown

any disables most type checking. unknown accepts any value but requires narrowing before use; prefer unknown for untrusted data.

### as assertion

Tells compiler to treat an expression as a type. It does not convert or validate runtime data.

### enum

Defines named constants. Numeric enums can create runtime objects; string unions or const objects may be simpler.

### interface and type alias

interface describes object shape; type names a type expression including unions, intersections, tuples, and function types.

### never

Type representing values that should not occur; used for non-returning functions and exhaustive checks.

### Null and undefined in strict mode

With strictNullChecks, they are distinct types and must be handled or narrowed before non-null use.

### Union and intersection

Union uses vertical-bar syntax for alternatives; intersection combines requirements.

### Type annotation and inference

Annotation explicitly states a type; inference derives a type from values and context. Neither adds runtime validation.

### Generic

Type or function parameterized by a type variable, preserving type information across reusable operations.

### keyof and readonly

keyof produces a union of keys of a type. readonly prevents assignment through a type but does not freeze runtime objects.

### strict and tsconfig.json

strict enables stronger checks. tsconfig.json controls source inclusion, target, module resolution, strictness, and output.

### tsc

TypeScript compiler. Checks types and can emit JavaScript; prefer the project-local compiler.

### Discriminated union and narrowing

A shared distinguishing property enables compiler narrowing based on control flow.

### Structural typing

Compatibility based on members a value provides, not its declared type name.

### Type guard

Condition or function giving evidence about a value's type so compiler can narrow it.

### Type erasure

TypeScript-only annotations, interfaces, and aliases are removed during compilation. Validate external data at runtime.

### Utility type

Built-in transformations such as Partial, Required, Readonly, Pick, Omit, and Record.

## Java glossary

### abstract class

Cannot be instantiated directly; can contain implemented and abstract methods.

### Array and ArrayList

Array has fixed length and one component type; use its length field. ArrayList is a resizable List; generic arguments use reference types such as Integer.

### boolean, char, int, and long

boolean is true/false. char is a UTF-16 code unit. int is 32-bit signed; long is 64-bit signed.

### break and enhanced for

break exits the nearest loop or switch. Enhanced for traverses array or Iterable elements.

### catch and finally

catch handles an exception. finally performs cleanup; prefer try-with-resources for AutoCloseable resources.

### class, constructor, and this

class declares a type. Constructor initializes an instance and has no return type. this refers to the current instance.

### final and static

final prevents reassignment, overriding, or subclassing depending on use. static associates a member with the class.

### HashMap, HashSet, and TreeMap

HashMap stores pairs without guaranteed order. HashSet stores unique values. TreeMap orders keys.

### implements and interface

A class uses implements to satisfy an interface contract. Interfaces define member contracts.

### JDK, JRE, and JVM

JDK provides development tools including javac. JRE describes runtime components. JVM executes bytecode.

### List and Map

List is an ordered collection allowing duplicates. Map stores key-value associations.

### main method

Traditional entry point: public static void main(String[] args).

### null

Absence of an object reference. Calling an instance method through null causes NullPointerException; primitives cannot hold null.

### package and import

Package organizes types and access. Import allows simple type names; importing a package does not import subpackages.

### private and public

private restricts member access; public exposes a member wherever its declaring type is accessible.

### return and void

return ends a method and may send a value. void means no return value.

### Scanner

java.util input parser. Mixing nextInt() and nextLine() can leave a newline for the next read.

### String and equals()

String is immutable. Compare contents with equals(), not ==, which compares reference identity.

### switch

Selects a branch; Java supports switch statements and newer switch expressions.

### throw and throws

throw raises an exception object. throws declares checked exceptions a method may propagate.

### Try-with-resources

Automatically closes resources implementing AutoCloseable.

### Wrapper and autoboxing

Wrapper classes such as Integer correspond to primitives. Unboxing null throws NullPointerException.

### Checked exception

Compiler requires code to catch or declare it with throws, unless it is unchecked.

### Encapsulation, inheritance, and polymorphism

Encapsulation hides internal state; inheritance extends a superclass; polymorphism lets a general reference invoke concrete overridden behavior.

### Garbage collection

Reclaims unreachable heap objects. It does not replace closing files or sockets.

### Generics

Type parameters provide compile-time type safety; Java implements generics with type erasure.

### Maven and Gradle wrappers

Project-local scripts that run a declared Maven or Gradle version for a project. Maven commonly uses `./mvnw` on macOS/Linux and `mvnw.cmd` on Windows; Gradle uses `./gradlew` and `gradlew.bat`. The wrapper avoids requiring each learner to install a global build tool.

### JUnit, overloading, and overriding

JUnit tests behavior with assertions. Overloading changes parameter lists. Overriding replaces inherited instance behavior; use @Override.

## Kotlin supplement glossary

### data class

Compiler generates equals, hashCode, toString, and copy based on primary-constructor properties.

### fun, val, and var

fun declares a function. val is a read-only binding. var is reassignable.

### Null safety and nullable type

Kotlin distinguishes non-null String from nullable String?. Java interoperability and external data may still require checks.

### Safe call and Elvis operator

Safe call ?. accesses only when receiver is non-null. Elvis ?: supplies a fallback when its left side is null.

### when and smart cast

when is a multi-branch expression or statement. Smart cast narrows a stable value after a type or null check.

### Extension function

Function with a receiver type, callable with member-like syntax; it does not add a real class member.

### object and companion object

object declares a singleton. Companion object provides class-associated members but is not identical to Java static.

### Coroutine

Concurrency abstraction for suspending/resuming work. kotlinx.coroutines supplies the framework; suspend alone is not the framework.


## C glossary

### Array

A fixed-size contiguous sequence of elements of one declared type. In C, an array expression often converts to a pointer to its first element, but an array and a pointer are not the same type.

### Buffer

A region of memory used to hold data temporarily. Code must track the buffer's capacity and avoid reading or writing beyond its bounds.

### Header file

A file, commonly ending in .h, containing declarations, macros, and type definitions shared across translation units. Including a header makes its declarations available; it does not by itself compile a separate implementation.

### Pointer

A value that stores the address of an object or function, or a null pointer. Dereferencing an invalid, uninitialized, or out-of-lifetime pointer causes undefined behavior.

### Null character

The character with value zero, written '\0', used to mark the end of a C string. It is not the same as a null pointer.

### C string

A sequence of characters terminated by a null character. Its storage must include space for the terminator, and functions that process it rely on that termination.

### Struct

A user-defined type grouping named members, potentially of different types, into one object.

### Stack and heap

Common terms for automatic storage and dynamically allocated storage. C's formal storage-duration rules are more precise than this simplified distinction; memory allocated with malloc must be released with free.

### Undefined behavior

Behavior for which the C standard imposes no requirements. Examples include out-of-bounds access and signed integer overflow; a program cannot rely on a particular result.

### malloc and free

Standard library functions for allocating and releasing dynamic storage. Check allocation results and release each owned allocation exactly once when it is no longer needed.

### Compilation unit

A source file after preprocessing, compiled as one unit. Multiple compilation units can be linked into one program.

## C++ glossary

### RAII

Resource Acquisition Is Initialization: a C++ design technique that ties resource lifetime to object lifetime. Constructors acquire resources and destructors release them, including during stack unwinding.

### Reference

An alias for an existing object. A reference must be initialized when declared and cannot later be reseated to refer to another object.

### Pointer

An object that stores an address. A pointer may be null and must be valid before dereferencing; prefer ownership-aware types when managing dynamic resources.

### Smart pointer

A library type that expresses ownership of dynamically allocated objects. std::unique_ptr provides exclusive ownership; std::shared_ptr uses shared ownership; std::weak_ptr observes a shared object without extending its lifetime.

### Vector

std::vector is a resizable sequence container whose elements are stored contiguously. Reallocation can invalidate pointers, references, and iterators to its elements.

### Iterator

An object used to traverse elements in a container or range. Operations supported by an iterator depend on its category and the container.

### Template

A compile-time pattern for defining functions or types parameterized by types or values. Templates are instantiated for particular arguments during compilation.

### Namespace

A named scope that groups declarations and helps avoid name collisions. The std namespace contains the C++ standard library.

### const and constexpr

const prevents modification through a particular access path after initialization. constexpr marks values or functions eligible for constant evaluation when the required conditions are met.

### Undefined behavior

Behavior for which the C++ standard imposes no requirements. Once a program has undefined behavior, observed results are not reliable evidence of what the program will do elsewhere.

## C# glossary

### .NET

A developer platform containing runtimes, libraries, SDK tools, and languages such as C#. Modern .NET is cross-platform.

### Common Language Runtime (CLR)

The .NET execution environment responsible for services such as managed code execution, garbage collection, and exception handling.

### Intermediate Language (IL)

A CPU-independent instruction representation produced by C# compilation. The .NET runtime executes IL using runtime compilation and related mechanisms.

### Managed code

Code executed under a runtime that provides services such as memory management and type safety checks. Managed does not mean free of logic errors or resource-management responsibilities.

### Namespace

A named grouping for types that helps organize code and avoid naming conflicts. A using directive can make names in a namespace easier to reference.

### Property

A member that provides controlled access to a value through get and optionally set or init accessors. Property syntax resembles field access but can execute code.

### Nullable reference type

A compile-time annotation system that helps identify possible null references. Nullable reference annotations do not automatically add runtime null checks.

### LINQ

Language Integrated Query: C# syntax and APIs for querying sequences and other data sources. Query operators may execute immediately or defer execution until results are enumerated.

### async and await

C# language features for writing asynchronous methods. An async method commonly returns Task or Task<T>; await asynchronously waits for completion without blocking the current thread in the ordinary asynchronous case.

### using statement and using declaration

Constructs that ensure an IDisposable resource is disposed when control leaves the relevant scope. They support deterministic cleanup of files, streams, and similar resources.

## Go glossary

### Goroutine

A lightweight concurrent execution unit managed by the Go runtime. Goroutines are inexpensive compared with operating-system threads but still consume resources and need a clear stopping strategy.

### Channel

A typed communication mechanism used to send values between goroutines. Channels can be buffered or unbuffered and can be closed to signal that no more values will be sent.

### Interface

A type defined by a set of method requirements. A concrete type implements a Go interface implicitly by providing the required methods.

### Slice

A descriptor providing a view over a segment of an underlying array. Slices have length and capacity; multiple slices can share the same underlying array.

### Map

A built-in key-value data structure. Map iteration order is unspecified, and concurrent reads and writes require synchronization.

### Error value

Go commonly represents failure as a value implementing the error interface. Callers are expected to inspect returned errors and decide how to handle or propagate them.

### defer

A statement scheduling a function call to run when the surrounding function returns. Deferred calls execute in last-in, first-out order.

### Pointer

A value holding the address of a variable. Go pointers allow indirect access to values but do not support arbitrary pointer arithmetic.

### Module

A collection of Go packages versioned and managed together, described by a go.mod file.

### Race condition

A defect in which program behavior depends on the timing of concurrent operations. Go's race detector can help identify data races during testing.

## Julia glossary

### Multiple dispatch

A method-selection model in which the chosen method depends on the types of all positional arguments. It is a central feature of Julia.

### Method

An implementation of a generic function for a particular combination of argument types. A generic function can have many methods.

### Generic function

A function name associated with a collection of methods selected through multiple dispatch. Adding a method extends the behavior for new argument types.

### Type stability

A property of code where the compiler can predict expression result types from the input types. Type-stable code often enables better specialization and performance.

### Broadcast

An operation that applies a function elementwise across arrays or other broadcastable values. Julia's dotted syntax supports fused broadcast expressions.

### Comprehension

An expression that constructs an array or other collection by iterating over values and optionally filtering them.

### Module

A namespace-like unit that groups definitions and controls which names are exported for convenient use elsewhere.

### Immutable struct

A composite type whose fields cannot be reassigned after construction. Immutability of a struct does not necessarily make every object referenced by its fields immutable.

### Macro

A metaprogramming construct that transforms code expressions before ordinary evaluation. Julia macros receive and return expression objects.

### Package environment

A project-specific record of dependencies and compatible versions, commonly represented by Project.toml and Manifest.toml.

## Lua glossary

### Table

Lua's primary compound data structure, used for arrays, dictionaries, records, and object-like structures. Tables are reference values and can be modified.

### Metatable

A table that defines special behavior for another table or value through metamethods, such as indexing, arithmetic, or function-call behavior.

### Metamethod

A specially named function stored in a metatable that customizes an operation, such as __index or __add.

### nil

Lua's value representing absence. Assigning nil to a table key removes that key from the table.

### Truthiness

Lua treats only false and nil as false in conditions. Values such as 0 and the empty string are true.

### Local variable

A variable declared with local, visible within its lexical block. Variables declared without local are global lookups or assignments according to the environment.

### Closure

A function together with access to variables from its enclosing lexical scope. Lua closures can retain access to local variables after the outer function returns.

### Coroutine

A cooperative execution sequence that can yield and later resume. Lua coroutines are not automatically parallel threads.

### ipairs and pairs

Standard functions for iterating tables. ipairs traverses consecutive integer keys starting at 1; pairs traverses key-value entries without a guaranteed order.

### Module

A reusable unit commonly returned from a Lua file and loaded with require. Module conventions vary by Lua version and project.

## Rust glossary

### Ownership

Rust's system for determining which binding is responsible for a value and when that value is dropped. Ownership rules help prevent use-after-free and many data races.

### Borrowing

Temporarily accessing a value through a reference without taking ownership. Borrowing rules constrain how references may be used.

### Immutable and mutable reference

An immutable reference, written &T, permits reading. A mutable reference, written &mut T, permits mutation and must obey Rust's exclusive mutable-borrow rules.

### Lifetime

A compile-time description of how long references remain valid. Lifetime annotations express relationships between reference validity periods; they do not extend an object's actual lifetime.

### Move

An operation transferring ownership of a value to another binding or function. After a move, the original binding generally cannot be used unless the type implements Copy.

### Copy trait

A marker trait for types whose values are copied rather than moved in ordinary assignment and argument passing. Copy is intended for simple value-like types.

### Result

An enum representing either success, Ok(T), or failure, Err(E). It is commonly used for operations that can fail and encourages explicit error handling.

### Option

An enum representing either Some(value) or None. It models a value that may be absent without using a null pointer.

### Pattern matching

Selecting behavior based on a value's shape or variant, commonly with match. Rust requires match expressions to account for all possible cases unless a wildcard handles the remainder.

### Trait

A definition of shared behavior that types can implement. Traits support generic constraints and abstraction without requiring class inheritance.

### Cargo

Rust's package manager and build tool. Cargo.toml declares package metadata and dependencies; Cargo.lock records resolved dependency versions for applications.

### Panic

A mechanism for reporting an unrecoverable programming failure or invariant violation. Use Result for expected recoverable errors rather than using panic as ordinary error handling.

## Swift glossary

### Value type

A type whose values are copied when assigned or passed according to the type's semantics. Structs and enums are value types in Swift; copy-on-write may optimize collection storage.

### Reference type

A type whose instances are accessed through references. Classes are reference types, so multiple variables can refer to the same instance.

### Optional

A type representing either a wrapped value or nil. Optional values must be safely unwrapped or handled before using the wrapped value.

### Optional binding

A conditional construct, such as if let or guard let, that checks whether an optional contains a value and introduces a non-optional binding in the successful scope.

### Protocol

A declaration of requirements that conforming types must satisfy. Protocols support abstraction and polymorphism without requiring class inheritance.

### Extension

A declaration that adds methods, computed properties, initializers, or protocol conformance to an existing type without modifying its original source definition.

### Closure

A self-contained block of functionality that can be passed and stored. Closures can capture values from their surrounding context.

### ARC

Automatic Reference Counting: Swift's reference-counting mechanism for managing class-instance lifetimes. Strong reference cycles can keep instances alive; weak or unowned references can break cycles when appropriate.

### Defer

A statement scheduling code to run immediately before control leaves the current scope, commonly for cleanup.

### Error protocol

A protocol adopted by types representing errors. Throwing functions can signal an error, and callers use do, try, and catch to handle it.

### Concurrency and actor

Swift concurrency provides async/await and tasks for asynchronous work. An actor protects its isolated mutable state from unsynchronized concurrent access.

## Bash glossary

### Shell variable

A named value maintained by the current shell. In Bash, assignment uses name=value with no spaces around the equals sign; expansion commonly uses $name or ${name}.

### Exported variable

A shell variable marked for inclusion in the environment of subsequently started child processes, commonly with export NAME. A child process cannot normally change the parent shell's variable.

### Positional parameter

A shell parameter representing a command-line or function argument. $1 is the first argument, $# is the argument count, and "$@" preserves each argument as a separate word.

### Quoting

Syntax controlling how the shell interprets text and expansions. Single quotes preserve literal characters; double quotes allow selected expansions while suppressing word splitting and filename expansion.

### Command substitution

A construct such as $(command) that runs a command and substitutes its standard output, with trailing newlines removed.

### Subshell

A separate shell execution environment. Changes to ordinary shell variables inside a subshell do not update the parent shell.

### Pipeline

A sequence of commands joined by |, where standard output from one command becomes standard input to the next. Bash pipeline components commonly execute in subshells.

### Exit status

An integer status returned by a command. By convention, zero indicates success and nonzero indicates some form of failure.

### Shell function

A named group of shell commands callable within the current shell. Functions receive positional parameters and can return an exit status; they commonly communicate data through standard output.

### set -e and pipefail

Bash options that alter how a script responds to command failures. Their behavior has important exceptions and context rules; they are not substitutes for deliberate status checks and error handling.

## PowerShell glossary

### PowerShell variable

A named value referenced with a dollar sign, such as $Name. PowerShell variable names are generally case-insensitive and follow PowerShell's scope rules.

### Environment variable

A process-environment value accessed through the Env: provider, commonly as $env:NAME. Child processes inherit environment values at launch; ordinary PowerShell variables are not automatically inherited.

### Scope modifier

A prefix such as $local:, $script:, or $global: that identifies the scope in which a variable is read or assigned. Scope modifiers should be used deliberately because shared state creates dependencies.

### Script scope

The scope associated with the currently executing script. A variable can be explicitly referenced with the $script: prefix.

### Function parameter

A named input declared in a function's param block. Callers can supply values with named arguments such as -FileName "notes.txt".

### Pipeline object

A structured object passed from one PowerShell command to another. The receiving command can inspect its properties and methods rather than parsing only formatted text.

### Current pipeline item

The object currently being processed in a pipeline script block, referenced by $_ or $PSItem. It is contextual and should not be treated as a permanent variable holding the whole pipeline.

### Automatic variable

A variable created and maintained by PowerShell to expose session or execution information. Examples include $_, $PSItem, $PSVersionTable, and $LASTEXITCODE.

### Child process

A separate process launched by PowerShell. It inherits the current process environment but does not automatically receive ordinary PowerShell variables or share the parent's variable scopes.

### Scope

The region in which a variable can be accessed. PowerShell functions normally execute in child scopes; local assignments do not automatically overwrite parent-scope variables.

## Cross-language distinctions

| Concept | Python | JavaScript | TypeScript | Java | Kotlin |
|---|---|---|---|---|---|
| Variable | assignment; optional hints | let / const | let / const plus types | declared type; final | var / val |
| Boolean | True / False | true / false | true / false | true / false | true / false |
| Function | def | function / arrow | typed function / arrow | method in class | fun |
| Null-like | None | null / undefined | both; strict null checks | null reference | nullable types such as String? |
| Sequence | list / tuple | Array | Array<T> / T[] | array / List<E> | List<T> / MutableList<T> |
| Equality | == value; is identity | === strict equality | JavaScript runtime === | equals() for objects; == for primitives | == structural; === referential |

## Runtime and type-system distinctions

- Python type hints are optional metadata; ordinary execution does not enforce them.
- JavaScript is dynamically typed and its runtime does not enforce TypeScript annotations.
- TypeScript checks types before execution, then emits JavaScript. Type annotations are erased; validate external data at runtime.
- Java checks declared types at compile time. References can still be null, and generics use type erasure.
- Kotlin distinguishes nullable and non-nullable types, but Java interoperability and external data can still require runtime checks.
