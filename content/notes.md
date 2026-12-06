# What is javascript ?
JavaScript is a high-level, interpreted (JIT-compiled), dynamically typed, single-threaded, multi-paradigm programming language used to build interactive web applications. It runs in browsers and also on servers through environments like Node.js.

# JavaScript Features 

1. Lightweight
2. Interpreted (JIT-compiled)
3. Dynamically typed
4. Loosely (weakly) typed
5. Single-threaded
6. Synchronous by default, with asynchronous support (callbacks, promises, async/await)
7. Prototype-based
8. Object-oriented
9. Scripting language
10. Runs on both client (browser) and server (Node.js)

# Another Definition for JS
JavaScript is a lightweight, interpreted (JIT-compiled), dynamically typed,
loosely typed, prototype-based, object-oriented scripting language.
It is single-threaded and synchronous by default, but supports asynchronous
programming using callbacks, promises, and async/await.
It runs in the browser and on the server (Node.js).


# What is Scripting Language?
A scripting language is a programming language that is interpreted at runtime (line by line or via JIT) instead of being compiled into a separate executable file beforehand. It is mainly used to automate tasks and add behavior to existing applications.

Ex: JavaScript, Python, PHP

# Key Points
1. Code is executed by an interpreter or runtime engine (no separate compile step)
2. Usually used to control or automate another application (e.g., a web browser)
3. Generally easy to learn and quick to write
4. Typically dynamically typed
5. Runs inside a host environment (browser, Node.js)

# What is programming language ?

A programming language is a formal language with a set of rules (syntax) and instructions used to write programs that tell a computer what to do. The code is translated by a compiler or interpreter into machine code (0s and 1s) that the computer can execute.

1. Low-level----Machine language, Assembly
2. High-level-----JavaScript, Python, Java


# Programming Language vs Scripting Language
1. Every scripting language is a programming language.
2. Not every programming language is a scripting language.
3. Scripting languages are usually interpreted and used to automate tasks.
4. Programming languages can be compiled or interpreted and are used to build complete applications.


# Server-Side Rendering (SSR) vs Client-Side Rendering (CSR)

| Feature | Server-Side Rendering (SSR) | Client-Side Rendering (CSR) |
|---|---|---|
| **Definition** | HTML is generated on the server and sent to the browser as a ready-to-display page | Browser receives a minimal HTML file and JavaScript builds the page in the browser |
| **Where rendering happens** | Server | Browser (client) |
| **Initial page load** | Faster (content is ready on arrival) | Slower (must download and run JS first) |
| **Subsequent navigation** | Slower (often requests a new page from the server) | Faster (only data is fetched, no full reload) |
| **SEO** | Excellent (crawlers get full HTML) | Weaker (content depends on JS execution), though modern crawlers handle it better |
| **Server load** | High (server renders every request) | Low (browser does the work) |
| **Client device load** | Low | High (depends on user's device) |
| **Interactivity** | Needs hydration before the page becomes interactive | Interactive once JS finishes loading |
| **Best for** | Blogs, e-commerce, news sites, marketing pages | Dashboards, web apps, SPAs, admin panels |
| **Caching** | Harder for dynamic pages (easier with CDN for static output) | Easy (static files cached on CDN) |
| **Social media previews** | Works well (meta tags in HTML) | Poor unless extra setup is done |
| **Examples / Tools** | Next.js (SSR), Nuxt.js, Remix, PHP, Django templates | React (CRA), Vue, Angular (default SPA setup) |
| **Page flow** | Request → Server builds HTML → Browser shows page → Hydration | Request → Empty HTML + JS bundle → JS runs → Browser builds page |



# What is Tokens ?
A token is the smallest meaningful unit of a JavaScript program. When the JS engine reads your code, it first breaks it into tokens (this step is called lexical analysis or tokenization) before parsing and executing it.

# Types of Tokens
1. Keywords        -> let, const, if, function, return
2. Identifiers     -> variable and function names (a, userName, getData)
3. Literals        -> 20, "hello", true, null
4. Operators       -> +, -, =, ===, &&
5. Punctuators     -> ( ) { } [ ] ; , .
6. Template tokens -> `Hello ${name}`


Ex: let a = 20;
let   -> keyword
a     -> identifier
=     -> operator
20    -> literal
;     -> punctuator

# What is Keywords?
Keywords are reserved words in JavaScript that have a predefined meaning for the language. They are used to perform specific actions or define the structure of a program, and they cannot be used as variable, function, or identifier names.

Ex: break, case, catch, class, const, continue, debugger, default, delete,
do, else, export, extends, finally, for, function, if, import, in,
instanceof, new, return, super, switch, this, throw, try, typeof,
var, while, null, true, false

# Note
 JavaScript has around 36 core reserved keywords. so the total is roughly 50+ depending on the ECMAScript version


# what is an identifier ?
An identifier is the name given to a variable, function, class, object property, label, or parameter so that it can be referred to later in the program.

# Rules for Identifiers
1. Must start with a letter (a-z, A-Z), underscore (_), or dollar sign ($)
2. After the first character, it can contain letters, digits (0-9), _ or $
3. Cannot start with a digit
4. Cannot contain spaces
5. Cannot contain special characters like @, #, %, -, +, etc. (other than _ and $)
6. Cannot be a reserved keyword (let, if, for, class, etc.)
7. Case sensitive (name, Name, and NAME are different identifiers)
8. No length limit
9. Can use Unicode letters (e.g., let café = 1;)

# What is an Operator ?
An operator is a symbol or keyword that performs an operation on one or more values (called operands) and produces a result.

# Types of Operators
1. Arithmetic Operators (+,-,*,/,%,**,++,--)
2. Assignment Operators(=,+=,-=,*=,/=,%=,**=)
3. Comparison Operators(==,===,>,<,>=,<=,!=,!==)
4. Logical Operators(&&,||,!)

# What is a literal?
A literal is a fixed value written directly in the source code. It represents the value itself, not a variable or an expression that computes it.

# What is Datatype in JS?
A data type defines the kind of value a variable can hold and what operations can be performed on it. JavaScript is dynamically typed, so the type is decided at runtime and can change.

# Types of Data Types

JavaScript has two categories:
1. Primitive (7 types)
2. Non-primitive / Reference (Object)

# 1. Primitive (7 types)
1. String
2. Number
3. Boolean
4. undefined
5. null
6. bigint
7. symbol

# 2. Non-primitive / Reference (Object)

1. Arrays
2. Object
3. function

# What is Conditional Statements in JavaScript?
Conditional statements are used to make decisions in a program. They execute a block of code only if a specified condition is true (or falsy/truthy), allowing the program to follow different paths.

# Types of Conditional Statements
1. if
2. if...else
3. if...else if...else
4. switch
5. Ternary operator (? :)
6. Nested if


# Conditional Statements in JavaScript

## 1. if Statement

Runs the block only if the condition is true.

```js
let age = 20;
if (age >= 18) {
  console.log("Adult");
}
```

## 2. if...else Statement

```js
let age = 15;
if (age >= 18) {
  console.log("Adult");
} else {
  console.log("Minor");
}
```

## 3. if...else if...else Statement

Used when there are multiple conditions.

```js
let marks = 75;
if (marks >= 90) {
  console.log("Grade A");
} else if (marks >= 60) {
  console.log("Grade B");
} else {
  console.log("Grade C");
}
```

## 4. switch Statement

Compares one value against many cases (uses strict comparison `===`).

```js
let day = 2;
switch (day) {
  case 1:
    console.log("Monday");
    break;
  case 2:
    console.log("Tuesday");
    break;
  default:
    console.log("Invalid day");
}
```

> **Note:** `break` stops execution from falling through to the next case.

## 5. Ternary Operator

Short form of `if...else`.

```js
let result = age >= 18 ? "Adult" : "Minor";
```

## 6. Nested if

An `if` inside another `if`.

```js
if (age >= 18) {
  if (hasID) {
    console.log("Allowed");
  }
}
```



# What is loops in JS
A loop is a control flow statement that executes a block of code repeatedly as long as a specified condition is true. Loops save time and avoid writing the same code again and again.

Ex: 
```js
      // Without a loop
      console.log(1);
      console.log(2);
      console.log(3);
      
      // With a loop
      for (let i = 1; i <= 3; i++) {
        console.log(i);
      }

```

# Types of Loops
1. for
2. while
3. do...while
4. for...in
5. for...of

# Loops in JavaScript

## 1. `for` Loop

Used when you know how many times to repeat.

```js
for (let i = 1; i <= 5; i++) {
  console.log(i);
}
```

**Syntax:**

```
for (initialization; condition; increment/decrement) {
  // code
}
```

## 2. `while` Loop

Checks the condition **first**, then runs. Used when the number of repetitions is not known.

```js
let i = 1;
while (i <= 5) {
  console.log(i);
  i++;
}
```

## 3. `do...while` Loop

Runs the code **at least once**, then checks the condition.

```js
let i = 10;
do {
  console.log(i);   // prints 10 even though the condition is false
  i++;
} while (i <= 5);
```

## 4. `for...in` Loop

Loops over the **keys (property names)** of an object.

```js
let user = { name: "Ravi", age: 25 };
for (let key in user) {
  console.log(key, user[key]);
}
// name Ravi
// age 25
```

> **Note:** Avoid using `for...in` on arrays (it gives indexes as strings and may include inherited properties).

## 5. `for...of` Loop

Loops over the **values** of iterable objects like arrays, strings.

```js
let fruits = ["apple", "banana", "mango"];
for (let fruit of fruits) {
  console.log(fruit);
}
```


## Classification

| Type | Loops | Condition checked |
|---|---|---|
| **Entry-controlled** | `for`, `while` | Before running the body |
| **Exit-controlled** | `do...while` | After running the body |


## `for...in` vs `for...of`

| Feature | `for...in` | `for...of` |
|---|---|---|
| **Gives** | Keys / indexes | Values |
| **Works on** | Objects (enumerable properties) | Iterables (arrays, strings, Maps, Sets) |
| **Plain objects** | Yes | No (objects are not iterable) |



# What is a Function in JS?
A function is a reusable block of code that performs a specific task. It runs only when it is called (invoked), can accept inputs (parameters), and can return an output.

```js
function add(a, b) {
  return a + b;
}

console.log(add(2, 3)); // 5

```
# Function Terminology
1. Function name -> add
2. Parameters    -> a, b (placeholders in the definition)
3. Arguments     -> 2, 3 (actual values passed when calling)
4. Return value  -> the result sent back using return
5. Function call -> add(2, 3)


# Types of Functions
1. Named Function
2. Anonymous Function
3. Function Expression
4. Arrow Function
5. IIFE (Immediately Invoked Function Expression)
6. Higher-Order Function
7. Callback Function
8. Generator Function
9. Pure Function
10. Async Function
11. Recursive Function

# Types of Functions in JavaScript

## 1. Named Function

A function that has a name. It is created using the `function` keyword and can be called before it is defined (hoisting).

```js
function greet(name) {
  return "Hello " + name;
}

console.log(greet("Ravi")); // Hello Ravi
```

## 2. Anonymous Function

A function without a name. It is usually used as a value or passed as an argument.

```js
setTimeout(function () {
  console.log("Hi");
}, 1000);
```

## 3. Function Expression

A function stored inside a variable. It can be called only after the line where it is defined (not hoisted).

```js
const add = function (a, b) {
  return a + b;
};

console.log(add(2, 3)); // 5
```

## 4. Arrow Function

A shorter syntax for writing functions (ES6). It does not have its own `this` and cannot be used as a constructor.

```js
const square = (x) => x * x;

console.log(square(4)); // 16
```

## 5. IIFE (Immediately Invoked Function Expression)

A function that runs immediately after it is defined. It is used to avoid polluting the global scope.

```js
(function () {
  console.log("Runs immediately");
})();
```

## 6. Higher-Order Function

A function that takes another function as an argument or returns a function.

```js
const numbers = [1, 2, 3];
const doubled = numbers.map((n) => n * 2);

console.log(doubled); // [2, 4, 6]
```

## 7. Callback Function

A function passed as an argument to another function, to be executed later.

```js
function process(callback) {
  console.log("Processing...");
  callback();
}

process(() => console.log("Done"));
// Processing...
// Done
```

## 8. Generator Function

A function that can pause and resume its execution using `yield`. It is defined with `function*`.

```js
function* count() {
  yield 1;
  yield 2;
  yield 3;
}

const gen = count();
console.log(gen.next().value); // 1
console.log(gen.next().value); // 2
```

## 9. Pure Function

A function that always returns the same output for the same input and has no side effects (does not change outside variables).

```js
function add(a, b) {
  return a + b;
}

console.log(add(2, 3)); // 5
```

## 10. Async Function

A function declared with `async` that always returns a promise and allows the use of `await` inside it.

```js
async function getData() {
  const res = await fetch("https://jsonplaceholder.typicode.com/todos/1");
  const data = await res.json();
  return data;
}

getData().then((data) => console.log(data));
```

## 11. Recursive Function

A function that calls itself until a stopping condition (base case) is met.

```js
function factorial(n) {
  if (n <= 1) return 1;   // base case
  return n * factorial(n - 1);
}

console.log(factorial(5)); // 120
```

## Summary Table

| Function Type | Key Point |
|---|---|
| Named Function | Has a name, hoisted |
| Anonymous Function | No name |
| Function Expression | Stored in a variable, not hoisted |
| Arrow Function | Short syntax, no own `this` |
| IIFE | Runs immediately |
| Higher-Order Function | Takes or returns a function |
| Callback Function | Passed as an argument, runs later |
| Generator Function | Pauses and resumes with `yield` |
| Pure Function | Same input, same output, no side effects |
| Async Function | Returns a promise, uses `await` |
| Recursive Function | Calls itself |


# String Built-in Methods in JavaScript
# Property
1. length

# Character Access
2. charAt()
3. charCodeAt()
4. at()


# Searching
5. indexOf()
6. lastIndexOf()
7. includes()
8. startsWith()
9. endsWith()
10. search()
11. match()
12. matchAll()

# Extracting
13. slice()
14. substring()
15. substr() (deprecated)

# Modifying / Transforming
16. toUpperCase()
17. toLowerCase()
18. trim()
19. trimStart()
20. trimEnd()
21. padStart()
22. padEnd()
23. repeat()
24. replace()
25. replaceAll()
26. concat()
27. split()

# Comparison
28. localeCompare()

# Conversion
29. toString()

# Static Methods
30. String.fromCharCode()



# String Built-in Methods in JavaScript

> Strings are **immutable**. Every method returns a **new value** and never changes the original string.

---

## Property

### 1. `length`

Returns the number of characters in the string. It is a property, so there are no parentheses.

- **Accepts:** nothing
- **Returns (condition matches):** the number of characters (number)
- **Returns (no match):** `0` for an empty string

```js
"Hello".length;  // 5
"".length;       // 0
```

---

## Character Access

### 2. `charAt(index)`

Returns the character at the given index.

- **Accepts:** `index` (number, default `0`)
- **Returns (match):** the character at that index
- **Returns (no match):** `""` (empty string) if the index is out of range

```js
"Hello".charAt(1);   // "e"
"Hello".charAt(10);  // ""
```

### 3. `charCodeAt(index)`

Returns the UTF-16 character code at the given index.

- **Accepts:** `index` (number, default `0`)
- **Returns (match):** a number (0 to 65535)
- **Returns (no match):** `NaN` if the index is out of range

```js
"A".charCodeAt(0);     // 65
"Hello".charCodeAt(10); // NaN
```

### 4. `at(index)`

Returns the character at the given index. It supports **negative indexes** (counting from the end).

- **Accepts:** `index` (number, can be negative)
- **Returns (match):** the character at that index
- **Returns (no match):** `undefined` if the index is out of range

```js
"Hello".at(1);    // "e"
"Hello".at(-1);   // "o"
"Hello".at(10);   // undefined
```

---

## Searching

### 5. `indexOf(searchString, position)`

Returns the index of the **first** occurrence of the text.

- **Accepts:** `searchString` (string), `position` (optional start index)
- **Returns (match):** the index of the first occurrence (number)
- **Returns (no match):** `-1`

```js
"hello world".indexOf("o");   // 4
"hello world".indexOf("z");   // -1
```

### 6. `lastIndexOf(searchString, position)`

Returns the index of the **last** occurrence of the text.

- **Accepts:** `searchString` (string), `position` (optional, searches backward from here)
- **Returns (match):** the index of the last occurrence
- **Returns (no match):** `-1`

```js
"hello world".lastIndexOf("o");  // 7
"hello world".lastIndexOf("z");  // -1
```

### 7. `includes(searchString, position)`

Checks whether the string contains the given text.

- **Accepts:** `searchString` (string), `position` (optional start index)
- **Returns (match):** `true`
- **Returns (no match):** `false`

```js
"hello world".includes("world");  // true
"hello world".includes("abc");    // false
```

> Throws a `TypeError` if you pass a regular expression.

### 8. `startsWith(searchString, position)`

Checks whether the string starts with the given text.

- **Accepts:** `searchString` (string), `position` (optional index to start checking from)
- **Returns (match):** `true`
- **Returns (no match):** `false`

```js
"JavaScript".startsWith("Java");  // true
"JavaScript".startsWith("Script"); // false
```

### 9. `endsWith(searchString, endPosition)`

Checks whether the string ends with the given text.

- **Accepts:** `searchString` (string), `endPosition` (optional, treats the string as this long)
- **Returns (match):** `true`
- **Returns (no match):** `false`

```js
"JavaScript".endsWith("Script");  // true
"JavaScript".endsWith("Java");    // false
```

### 10. `search(regexp)`

Searches for a match using a regular expression and returns its index.

- **Accepts:** a regular expression (or a string, which is converted to a regex)
- **Returns (match):** the index of the first match
- **Returns (no match):** `-1`

```js
"hello 123".search(/\d/);   // 6
"hello".search(/\d/);       // -1
```

### 11. `match(regexp)`

Finds matches of a regular expression in the string.

- **Accepts:** a regular expression
- **Returns (match):**
  - without the `g` flag: an array with the first match plus details (`index`, `input`, `groups`)
  - with the `g` flag: an array of **all** matches
- **Returns (no match):** `null`

```js
"a1b2c3".match(/\d/);    // ["1", index: 1, input: "a1b2c3", groups: undefined]
"a1b2c3".match(/\d/g);   // ["1", "2", "3"]
"abc".match(/\d/);       // null
```

### 12. `matchAll(regexp)`

Returns all matches along with their details, as an iterator.

- **Accepts:** a regular expression (must have the `g` flag)
- **Returns (match):** an iterator of match arrays (use `[...result]` or `for...of`)
- **Returns (no match):** an empty iterator (`[...result]` gives `[]`)

```js
const result = "a1b2".matchAll(/\d/g);
console.log([...result].map(m => m[0]));  // ["1", "2"]

[..."abc".matchAll(/\d/g)];  // []
```

> Throws a `TypeError` if the regex does not have the `g` flag.

---

## Extracting

### 13. `slice(start, end)`

Extracts part of a string from `start` up to (but not including) `end`.

- **Accepts:** `start` (number, can be negative), `end` (optional, can be negative)
- **Returns (match):** the extracted substring
- **Returns (no match):** `""` if `start >= end` or `start` is beyond the string length

```js
"JavaScript".slice(0, 4);    // "Java"
"JavaScript".slice(-6);      // "Script"
"JavaScript".slice(5, 2);    // ""
```

### 14. `substring(start, end)`

Extracts part of a string between two indexes.

- **Accepts:** `start` (number), `end` (optional). Negative values are treated as `0`.
- **Returns (match):** the extracted substring. If `start > end`, the values are swapped.
- **Returns (no match):** `""` if `start` equals `end` or both are beyond the length

```js
"JavaScript".substring(0, 4);   // "Java"
"JavaScript".substring(4, 0);   // "Java"  (swapped)
"JavaScript".substring(2, 2);   // ""
```

### 15. `substr(start, length)` (deprecated)

Extracts a number of characters starting from `start`. Avoid it in new code; use `slice()` instead.

- **Accepts:** `start` (number, can be negative), `length` (optional number of characters)
- **Returns (match):** the extracted substring
- **Returns (no match):** `""` if `length` is `0` or negative, or `start` is beyond the string

```js
"JavaScript".substr(4, 6);    // "Script"
"JavaScript".substr(4, 0);    // ""
```

---

## Modifying / Transforming

### 16. `toUpperCase()`

Converts the string to uppercase.

- **Accepts:** nothing
- **Returns:** a new uppercase string (the same text if it is already uppercase)

```js
"hello".toUpperCase();  // "HELLO"
```

### 17. `toLowerCase()`

Converts the string to lowercase.

- **Accepts:** nothing
- **Returns:** a new lowercase string (the same text if it is already lowercase)

```js
"HELLO".toLowerCase();  // "hello"
```

### 18. `trim()`

Removes whitespace from both ends of the string.

- **Accepts:** nothing
- **Returns (match):** a new string without leading and trailing whitespace
- **Returns (no match):** the same string if there is no whitespace to remove

```js
"  hello  ".trim();   // "hello"
"hello".trim();       // "hello"
```

### 19. `trimStart()`

Removes whitespace from the **start** of the string.

- **Accepts:** nothing
- **Returns (match):** a new string without leading whitespace
- **Returns (no match):** the same string

```js
"  hello  ".trimStart();   // "hello  "
```

### 20. `trimEnd()`

Removes whitespace from the **end** of the string.

- **Accepts:** nothing
- **Returns (match):** a new string without trailing whitespace
- **Returns (no match):** the same string

```js
"  hello  ".trimEnd();   // "  hello"
```

### 21. `padStart(targetLength, padString)`

Adds characters to the **start** until the string reaches the target length.

- **Accepts:** `targetLength` (number), `padString` (optional, default is a space)
- **Returns (match):** a new string padded at the start
- **Returns (no match):** the original string if `targetLength` is less than or equal to the string length

```js
"5".padStart(3, "0");      // "005"
"hello".padStart(3, "0");  // "hello"
```

### 22. `padEnd(targetLength, padString)`

Adds characters to the **end** until the string reaches the target length.

- **Accepts:** `targetLength` (number), `padString` (optional, default is a space)
- **Returns (match):** a new string padded at the end
- **Returns (no match):** the original string if `targetLength` is less than or equal to the string length

```js
"5".padEnd(3, "0");       // "500"
"hello".padEnd(3, "0");   // "hello"
```

### 23. `repeat(count)`

Repeats the string a given number of times.

- **Accepts:** `count` (non-negative number)
- **Returns (match):** the string repeated `count` times
- **Returns (no match):** `""` when `count` is `0`; throws a `RangeError` if `count` is negative or `Infinity`

```js
"ab".repeat(3);   // "ababab"
"ab".repeat(0);   // ""
```

### 24. `replace(pattern, replacement)`

Replaces the **first** match (or all matches if the regex has the `g` flag).

- **Accepts:** `pattern` (string or regex), `replacement` (string or function)
- **Returns (match):** a new string with the replacement made
- **Returns (no match):** the original string, unchanged

```js
"cat cat".replace("cat", "dog");    // "dog cat"
"cat cat".replace(/cat/g, "dog");   // "dog dog"
"cat".replace("bird", "dog");       // "cat"
```

### 25. `replaceAll(pattern, replacement)`

Replaces **all** matches.

- **Accepts:** `pattern` (string or regex with the `g` flag), `replacement` (string or function)
- **Returns (match):** a new string with all matches replaced
- **Returns (no match):** the original string, unchanged

```js
"cat cat".replaceAll("cat", "dog");   // "dog dog"
"cat".replaceAll("bird", "dog");      // "cat"
```

> Throws a `TypeError` if you pass a regex without the `g` flag.

### 26. `concat(...strings)`

Joins one or more strings to the original string.

- **Accepts:** one or more strings (other types are converted to strings)
- **Returns:** a new combined string; with no arguments it returns a copy of the original

```js
"Hello".concat(" ", "World");   // "Hello World"
"Hello".concat();               // "Hello"
```

### 27. `split(separator, limit)`

Splits a string into an array of substrings.

- **Accepts:** `separator` (string or regex), `limit` (optional maximum number of items)
- **Returns (match):** an array of substrings
- **Returns (no match):** an array containing the whole string, `[str]`, if the separator is not found

```js
"a,b,c".split(",");        // ["a", "b", "c"]
"abc".split("");           // ["a", "b", "c"]
"a,b,c".split(",", 2);     // ["a", "b"]
"abc".split(",");          // ["abc"]
```

---

## Comparison

### 28. `localeCompare(compareString)`

Compares two strings in the current locale (dictionary order).

- **Accepts:** `compareString` (string), optional `locales` and `options`
- **Returns:**
  - negative number if the string comes **before** `compareString`
  - `0` if both are **equal**
  - positive number if the string comes **after** `compareString`

```js
"a".localeCompare("b");   // -1 (a comes before b)
"a".localeCompare("a");   // 0
"b".localeCompare("a");   // 1
```

---

## Conversion

### 29. `toString()`

Returns the string value itself.

- **Accepts:** nothing
- **Returns:** the string (a primitive string)

```js
const str = "Hello";
str.toString();   // "Hello"
```

---

## Static Methods

### 30. `String.fromCharCode(...codes)`

Creates a string from UTF-16 character codes. It is called on `String`, not on a string value.

- **Accepts:** one or more numbers (character codes)
- **Returns (match):** a string made from those codes
- **Returns (no match):** `""` if no arguments are given

```js
String.fromCharCode(72, 105);   // "Hi"
String.fromCharCode();          // ""
```

---

## Quick Summary Table

| Method | Returns when found / valid | Returns when not found / invalid |
|---|---|---|
| `charAt()` | character | `""` |
| `charCodeAt()` | char code | `NaN` |
| `at()` | character | `undefined` |
| `indexOf()` | index | `-1` |
| `lastIndexOf()` | index | `-1` |
| `includes()` | `true` | `false` |
| `startsWith()` | `true` | `false` |
| `endsWith()` | `true` | `false` |
| `search()` | index | `-1` |
| `match()` | array | `null` |
| `matchAll()` | iterator | empty iterator |
| `slice()` | substring | `""` |
| `substring()` | substring | `""` |
| `substr()` | substring | `""` |
| `replace()` | new string | original string |
| `replaceAll()` | new string | original string |
| `split()` | array of parts | `[wholeString]` |
| `padStart()` / `padEnd()` | padded string | original string |
| `repeat()` | repeated string | `""` (count `0`) |
| `localeCompare()` | `-1`, `0`, or `1` (sign of result) | not applicable |



# Array Built-in Methods in JavaScript

# Property
1. length

# Adding / Removing Elements
2. push()
3. pop()
4. shift()
5. unshift()
6. splice()

# Accessing / Extracting
7. at()
8. slice()
9. concat()
10. join()
11. flat()
12. flatMap()

# Searching
13. indexOf()
14. lastIndexOf()
15. includes()
16. find()
17. findIndex()
18. findLast()
19. findLastIndex()

# Iteration
20. forEach()
21. map()
22. filter()
23. reduce()
24. reduceRight()
25. some()
26. every()
27. entries()
28. keys()
29. values()

# Sorting / Reordering
30. sort()
31. reverse()
32. toSorted()
33. toReversed()
34. toSpliced()
35. with()

# Filling / Copying
36. fill()
37. copyWithin()

# Conversion
38. toString()
39. toLocaleString()

# Static Methods
40. Array.isArray()
41. Array.from()
42. Array.of()


# Array Built-in Methods in JavaScript

> **Mutating** = changes the original array. **Non-mutating** = returns a new value and leaves the original array unchanged.

---

## Quick Reference: Mutating vs Non-Mutating

| Category | Methods |
|---|---|
| **Mutating (changes original)** | `push`, `pop`, `shift`, `unshift`, `splice`, `sort`, `reverse`, `fill`, `copyWithin` |
| **Non-mutating, returns new array** | `slice`, `concat`, `flat`, `flatMap`, `map`, `filter`, `toSorted`, `toReversed`, `toSpliced`, `with`, `Array.from`, `Array.of` |
| **Non-mutating, returns a value** | `at`, `join`, `indexOf`, `lastIndexOf`, `includes`, `find`, `findIndex`, `findLast`, `findLastIndex`, `reduce`, `reduceRight`, `some`, `every`, `toString`, `toLocaleString`, `Array.isArray` |
| **Non-mutating, returns iterator** | `entries`, `keys`, `values` |
| **Returns nothing (`undefined`)** | `forEach` |

---

## Property

### 1. `length`

Returns the number of elements. It is a property (no parentheses). You can also set it to truncate the array.

- **Mutates original:** Only if you assign to it
- **Returns:** a number

```js
const arr = [1, 2, 3];
arr.length;        // 3
arr.length = 2;    // arr is now [1, 2]
[].length;         // 0
```

---

## Adding / Removing Elements

### 2. `push(...items)`

Adds one or more elements to the **end**.

- **Mutates original:** Yes
- **Returns:** the **new length** of the array

```js
const arr = [1, 2];
arr.push(3, 4);   // returns 4
console.log(arr); // [1, 2, 3, 4]
```

### 3. `pop()`

Removes the **last** element.

- **Mutates original:** Yes
- **Returns (match):** the removed element
- **Returns (empty array):** `undefined`

```js
const arr = [1, 2, 3];
arr.pop();        // 3
console.log(arr); // [1, 2]
[].pop();         // undefined
```

### 4. `shift()`

Removes the **first** element.

- **Mutates original:** Yes
- **Returns (match):** the removed element
- **Returns (empty array):** `undefined`

```js
const arr = [1, 2, 3];
arr.shift();      // 1
console.log(arr); // [2, 3]
[].shift();       // undefined
```

### 5. `unshift(...items)`

Adds one or more elements to the **start**.

- **Mutates original:** Yes
- **Returns:** the **new length** of the array

```js
const arr = [3, 4];
arr.unshift(1, 2);  // returns 4
console.log(arr);   // [1, 2, 3, 4]
```

### 6. `splice(start, deleteCount, ...items)`

Removes, replaces, or inserts elements at any position.

- **Mutates original:** Yes
- **Returns:** an array of the **removed elements** (empty array `[]` if nothing was removed)

```js
const arr = [1, 2, 3, 4, 5];
arr.splice(1, 2);          // returns [2, 3]; arr = [1, 4, 5]
arr.splice(1, 0, "a");     // returns [];     arr = [1, "a", 4, 5]
arr.splice(1, 1, "b");     // returns ["a"];  arr = [1, "b", 4, 5]
```

---

## Accessing / Extracting

### 7. `at(index)`

Returns the element at the index. Supports **negative** indexes.

- **Mutates original:** No
- **Returns (match):** the element
- **Returns (out of range):** `undefined`

```js
const arr = [10, 20, 30];
arr.at(0);     // 10
arr.at(-1);    // 30
arr.at(10);    // undefined
```

### 8. `slice(start, end)`

Copies a portion of the array from `start` up to (not including) `end`.

- **Mutates original:** No
- **Returns:** a **new array** with the selected elements (`[]` if nothing is selected)

```js
const arr = [1, 2, 3, 4, 5];
arr.slice(1, 3);    // [2, 3]
arr.slice(-2);      // [4, 5]
arr.slice(10);      // []
console.log(arr);   // [1, 2, 3, 4, 5] (unchanged)
```

### 9. `concat(...arraysOrValues)`

Joins arrays or values into a new array.

- **Mutates original:** No
- **Returns:** a **new array**

```js
const a = [1, 2];
const b = [3, 4];
a.concat(b, 5);   // [1, 2, 3, 4, 5]
console.log(a);   // [1, 2] (unchanged)
```

### 10. `join(separator)`

Joins all elements into a string. Default separator is a comma.

- **Mutates original:** No
- **Returns:** a **string** (empty string `""` for an empty array)

```js
["a", "b", "c"].join("-");   // "a-b-c"
["a", "b", "c"].join();      // "a,b,c"
[].join("-");                // ""
```

### 11. `flat(depth)`

Flattens nested arrays up to the given depth (default `1`).

- **Mutates original:** No
- **Returns:** a **new flattened array**

```js
[1, [2, [3]]].flat();           // [1, 2, [3]]
[1, [2, [3]]].flat(2);          // [1, 2, 3]
[1, [2, [3, [4]]]].flat(Infinity); // [1, 2, 3, 4]
```

### 12. `flatMap(callback)`

Runs `map()` and then flattens the result by one level.

- **Mutates original:** No
- **Returns:** a **new array**

```js
[1, 2, 3].flatMap(n => [n, n * 2]);   // [1, 2, 2, 4, 3, 6]
```

---

## Searching

### 13. `indexOf(item, fromIndex)`

Returns the first index of the item (uses strict equality `===`).

- **Mutates original:** No
- **Returns (match):** the index
- **Returns (no match):** `-1`

```js
[10, 20, 30].indexOf(20);   // 1
[10, 20, 30].indexOf(99);   // -1
```

### 14. `lastIndexOf(item, fromIndex)`

Returns the last index of the item.

- **Mutates original:** No
- **Returns (match):** the index
- **Returns (no match):** `-1`

```js
[1, 2, 1].lastIndexOf(1);   // 2
[1, 2, 1].lastIndexOf(9);   // -1
```

### 15. `includes(item, fromIndex)`

Checks whether the array contains the item. Unlike `indexOf`, it can find `NaN`.

- **Mutates original:** No
- **Returns (match):** `true`
- **Returns (no match):** `false`

```js
[1, 2, 3].includes(2);       // true
[1, 2, 3].includes(9);       // false
[NaN].includes(NaN);         // true
[NaN].indexOf(NaN);          // -1
```

### 16. `find(callback)`

Returns the **first element** that satisfies the condition.

- **Mutates original:** No
- **Returns (match):** the first matching element
- **Returns (no match):** `undefined`

```js
[5, 12, 8, 20].find(n => n > 10);   // 12
[5, 12, 8, 20].find(n => n > 100);  // undefined
```

### 17. `findIndex(callback)`

Returns the **index** of the first element that satisfies the condition.

- **Mutates original:** No
- **Returns (match):** the index
- **Returns (no match):** `-1`

```js
[5, 12, 8, 20].findIndex(n => n > 10);   // 1
[5, 12, 8, 20].findIndex(n => n > 100);  // -1
```

### 18. `findLast(callback)`

Like `find()`, but searches from the **end**.

- **Mutates original:** No
- **Returns (match):** the last matching element
- **Returns (no match):** `undefined`

```js
[5, 12, 8, 20].findLast(n => n > 10);   // 20
[5, 12, 8, 20].findLast(n => n > 100);  // undefined
```

### 19. `findLastIndex(callback)`

Like `findIndex()`, but searches from the **end**.

- **Mutates original:** No
- **Returns (match):** the index
- **Returns (no match):** `-1`

```js
[5, 12, 8, 20].findLastIndex(n => n > 10);   // 3
[5, 12, 8, 20].findLastIndex(n => n > 100);  // -1
```

---

## Iteration

### 20. `forEach(callback)`

Runs a function once for each element. You cannot stop it with `break`.

- **Mutates original:** No (unless your callback changes it)
- **Returns:** `undefined` (always)

```js
[1, 2, 3].forEach(n => console.log(n));   // 1, 2, 3
const result = [1, 2, 3].forEach(n => n); // result is undefined
```

### 21. `map(callback)`

Transforms every element and returns the results.

- **Mutates original:** No
- **Returns:** a **new array** of the same length

```js
[1, 2, 3].map(n => n * 2);   // [2, 4, 6]
```

### 22. `filter(callback)`

Keeps only the elements that satisfy the condition.

- **Mutates original:** No
- **Returns (match):** a **new array** with matching elements
- **Returns (no match):** an empty array `[]`

```js
[1, 2, 3, 4].filter(n => n % 2 === 0);   // [2, 4]
[1, 2, 3, 4].filter(n => n > 10);        // []
```

### 23. `reduce(callback, initialValue)`

Reduces the array to a **single value** from left to right.

- **Mutates original:** No
- **Returns:** the final accumulated value (the `initialValue` for an empty array)
- **Error:** throws `TypeError` on an empty array with no `initialValue`

```js
[1, 2, 3, 4].reduce((sum, n) => sum + n, 0);   // 10
[].reduce((sum, n) => sum + n, 0);              // 0
```

### 24. `reduceRight(callback, initialValue)`

Same as `reduce()`, but works from **right to left**.

- **Mutates original:** No
- **Returns:** a single value

```js
["a", "b", "c"].reduceRight((acc, s) => acc + s, "");   // "cba"
```

### 25. `some(callback)`

Checks whether **at least one** element satisfies the condition.

- **Mutates original:** No
- **Returns (match):** `true`
- **Returns (no match):** `false` (also `false` for an empty array)

```js
[1, 2, 3].some(n => n > 2);    // true
[1, 2, 3].some(n => n > 10);   // false
```

### 26. `every(callback)`

Checks whether **all** elements satisfy the condition.

- **Mutates original:** No
- **Returns (all match):** `true` (also `true` for an empty array)
- **Returns (any fails):** `false`

```js
[2, 4, 6].every(n => n % 2 === 0);   // true
[2, 3, 6].every(n => n % 2 === 0);   // false
```

### 27. `entries()`

Returns an iterator of `[index, value]` pairs.

- **Mutates original:** No
- **Returns:** an **iterator** (use `for...of` or spread)

```js
const arr = ["a", "b"];
[...arr.entries()];   // [[0, "a"], [1, "b"]]
```

### 28. `keys()`

Returns an iterator of the indexes.

- **Mutates original:** No
- **Returns:** an **iterator**

```js
[..."ab"].keys();            // iterator
[...["a", "b"].keys()];      // [0, 1]
```

### 29. `values()`

Returns an iterator of the values.

- **Mutates original:** No
- **Returns:** an **iterator**

```js
[...["a", "b"].values()];    // ["a", "b"]
```

---

## Sorting / Reordering

### 30. `sort(compareFn)`

Sorts the array **in place**. Without a compare function it sorts as **strings** (so numbers sort incorrectly).

- **Mutates original:** Yes
- **Returns:** the **same array** (reference to the original, sorted)

```js
[10, 9, 1].sort();                 // [1, 10, 9]  (string order)
[10, 9, 1].sort((a, b) => a - b);  // [1, 9, 10]  (ascending)
[10, 9, 1].sort((a, b) => b - a);  // [10, 9, 1]  (descending)
```

### 31. `reverse()`

Reverses the array **in place**.

- **Mutates original:** Yes
- **Returns:** the **same array** (reversed)

```js
const arr = [1, 2, 3];
arr.reverse();     // [3, 2, 1]
console.log(arr);  // [3, 2, 1]
```

### 32. `toSorted(compareFn)` (ES2023)

Same as `sort()`, but returns a **new** sorted array.

- **Mutates original:** No
- **Returns:** a **new array**

```js
const arr = [3, 1, 2];
arr.toSorted((a, b) => a - b);   // [1, 2, 3]
console.log(arr);                // [3, 1, 2] (unchanged)
```

### 33. `toReversed()` (ES2023)

Same as `reverse()`, but returns a **new** reversed array.

- **Mutates original:** No
- **Returns:** a **new array**

```js
const arr = [1, 2, 3];
arr.toReversed();   // [3, 2, 1]
console.log(arr);   // [1, 2, 3] (unchanged)
```

### 34. `toSpliced(start, deleteCount, ...items)` (ES2023)

Same as `splice()`, but returns a **new** array and leaves the original unchanged.

- **Mutates original:** No
- **Returns:** a **new array** with the changes applied

```js
const arr = [1, 2, 3, 4];
arr.toSpliced(1, 2, "x");   // [1, "x", 4]
console.log(arr);           // [1, 2, 3, 4] (unchanged)
```

### 35. `with(index, value)` (ES2023)

Returns a new array with the element at the index replaced.

- **Mutates original:** No
- **Returns (valid index):** a **new array**
- **Returns (invalid index):** throws `RangeError`

```js
const arr = [1, 2, 3];
arr.with(1, 99);    // [1, 99, 3]
console.log(arr);   // [1, 2, 3] (unchanged)
arr.with(10, 99);   // RangeError
```

---

## Filling / Copying

### 36. `fill(value, start, end)`

Fills elements with a static value.

- **Mutates original:** Yes
- **Returns:** the **same array**

```js
[1, 2, 3, 4].fill(0);        // [0, 0, 0, 0]
[1, 2, 3, 4].fill(0, 1, 3);  // [1, 0, 0, 4]
new Array(3).fill("x");      // ["x", "x", "x"]
```

### 37. `copyWithin(target, start, end)`

Copies part of the array to another position **within the same array**.

- **Mutates original:** Yes
- **Returns:** the **same array**

```js
[1, 2, 3, 4, 5].copyWithin(0, 3);   // [4, 5, 3, 4, 5]
```

---

## Conversion

### 38. `toString()`

Converts the array to a comma-separated string.

- **Mutates original:** No
- **Returns:** a **string**

```js
[1, 2, 3].toString();   // "1,2,3"
[].toString();          // ""
```

### 39. `toLocaleString()`

Converts the array to a string using locale-specific formatting for each element.

- **Mutates original:** No
- **Returns:** a **string**

```js
[1234.5, new Date(0)].toLocaleString("en-US");
// "1,234.5,1/1/1970, 12:00:00 AM" (depends on locale and timezone)
```

---

## Static Methods

### 40. `Array.isArray(value)`

Checks whether a value is an array.

- **Mutates original:** Not applicable
- **Returns (array):** `true`
- **Returns (not array):** `false`

```js
Array.isArray([1, 2]);    // true
Array.isArray("hello");   // false
Array.isArray({});        // false
```

### 41. `Array.from(iterable, mapFn)`

Creates a **new array** from an iterable or array-like object (string, Set, Map, `arguments`, etc.).

- **Mutates original:** No
- **Returns:** a **new array**

```js
Array.from("abc");                       // ["a", "b", "c"]
Array.from(new Set([1, 1, 2]));          // [1, 2]
Array.from({ length: 3 }, (_, i) => i);  // [0, 1, 2]
```

### 42. `Array.of(...items)`

Creates a **new array** from the given arguments.

- **Mutates original:** Not applicable
- **Returns:** a **new array**

```js
Array.of(3);        // [3]
Array(3);           // [ <3 empty items> ]  (different!)
Array.of(1, 2, 3);  // [1, 2, 3]
```

---

## Summary Table: Return Values

| Method | Returns | Mutates? | If match / success | If no match / fail |
|---|---|---|---|---|
| `push()` | new length | Yes | length | n/a |
| `pop()` | removed element | Yes | element | `undefined` |
| `shift()` | removed element | Yes | element | `undefined` |
| `unshift()` | new length | Yes | length | n/a |
| `splice()` | removed elements array | Yes | `[removed]` | `[]` |
| `at()` | element | No | element | `undefined` |
| `slice()` | new array | No | `[items]` | `[]` |
| `concat()` | new array | No | combined array | n/a |
| `join()` | string | No | joined string | `""` |
| `flat()` | new array | No | flattened array | n/a |
| `flatMap()` | new array | No | flattened array | `[]` |
| `indexOf()` | number | No | index | `-1` |
| `lastIndexOf()` | number | No | index | `-1` |
| `includes()` | boolean | No | `true` | `false` |
| `find()` | element | No | element | `undefined` |
| `findIndex()` | number | No | index | `-1` |
| `findLast()` | element | No | element | `undefined` |
| `findLastIndex()` | number | No | index | `-1` |
| `forEach()` | `undefined` | No | `undefined` | `undefined` |
| `map()` | new array | No | transformed array | `[]` (empty array) |
| `filter()` | new array | No | matching items | `[]` |
| `reduce()` | single value | No | final value | `initialValue` (empty array) |
| `some()` | boolean | No | `true` | `false` |
| `every()` | boolean | No | `true` | `false` |
| `sort()` | same array | Yes | sorted array | n/a |
| `reverse()` | same array | Yes | reversed array | n/a |
| `toSorted()` | new array | No | sorted array | n/a |
| `toReversed()` | new array | No | reversed array | n/a |
| `toSpliced()` | new array | No | changed copy | n/a |
| `with()` | new array | No | changed copy | `RangeError` |
| `fill()` | same array | Yes | filled array | n/a |
| `copyWithin()` | same array | Yes | modified array | n/a |
| `toString()` | string | No | string | `""` |
| `Array.isArray()` | boolean | n/a | `true` | `false` |
| `Array.from()` | new array | No | new array | `[]` |
| `Array.of()` | new array | n/a | new array | `[]` |

# What is Scope in JavaScript?
Scope defines where a variable can be accessed in your code. It decides the visibility and lifetime of variables, functions, and objects.

### Types of Scope

1. Global Scope
2. Function Scope
3. Block Scope
4. Module Scope
5. Lexical Scope (how scopes are nested and looked up)


# Scope in JavaScript

## 1. Global Scope

A variable declared outside any function or block. It can be accessed from anywhere in the program.

```js
let appName = "MyApp";   // global

function show() {
  console.log(appName);  // accessible
}

show();                  // MyApp
console.log(appName);    // MyApp
```

**Notes:**

- `var` declared globally (in a classic script) becomes a property of `window` in browsers. `let` and `const` do not.
- Assigning to an undeclared variable (`x = 5;`) creates an accidental global (avoid this).

## 2. Function Scope

Variables declared inside a function are accessible **only inside that function**. `var`, `let`, and `const` are all function scoped when declared directly in a function.

```js
function greet() {
  var message = "Hello";
  let userName = "Ravi";
  console.log(message, userName);   // Hello Ravi
}

greet();
console.log(message);    // ReferenceError
console.log(userName);   // ReferenceError
```

## 3. Block Scope

A block is anything inside `{ }` (`if`, `for`, `while`, plain blocks). `let` and `const` are **block scoped**. `var` is **not** block scoped.

```js
if (true) {
  let x = 10;
  const y = 20;
  var z = 30;
}

console.log(x);   // ReferenceError
console.log(y);   // ReferenceError
console.log(z);   // 30  (var ignores block scope)
```

**Loop example:**

```js
for (var i = 0; i < 3; i++) {}
console.log(i);   // 3  (var leaks out)

for (let j = 0; j < 3; j++) {}
console.log(j);   // ReferenceError
```

## 4. Module Scope

In ES modules (`<script type="module">` or `.mjs`), top-level variables are private to that file unless exported.

```js
// file: math.js
const secret = 42;            // not visible outside this file
export const add = (a, b) => a + b;
```

```js
// file: app.js
import { add } from "./math.js";
console.log(add(2, 3));   // 5
console.log(secret);      // ReferenceError
```

## 5. Lexical Scope

An inner function can access variables of its outer (parent) functions, based on **where the code is written**, not where it is called.

```js
function outer() {
  let outerVar = "I am outer";

  function inner() {
    console.log(outerVar);   // can access the parent's variable
  }

  inner();
}

outer();   // I am outer
```

The reverse is not allowed: the outer function cannot access variables of the inner function.

## Scope Chain

When a variable is used, JavaScript looks for it in this order and stops at the first match:

```
Current scope -> Parent scope -> ... -> Global scope -> ReferenceError
```

```js
let a = "global";

function outer() {
  let b = "outer";

  function inner() {
    let c = "inner";
    console.log(a, b, c);   // global outer inner
  }

  inner();
}

outer();
```

## Variable Shadowing

An inner variable with the same name hides the outer one.

```js
let x = 10;

function test() {
  let x = 20;          // shadows the outer x
  console.log(x);      // 20
}

test();
console.log(x);        // 10
```

## `var` vs `let` vs `const` (Scope Comparison)

| Feature | `var` | `let` | `const` |
|---|---|---|---|
| **Scope** | Function | Block | Block |
| **Re-declare in same scope** | Allowed | Not allowed | Not allowed |
| **Re-assign** | Allowed | Allowed | Not allowed |
| **Hoisting** | Hoisted, initialized as `undefined` | Hoisted, in temporal dead zone | Hoisted, in temporal dead zone |
| **Becomes `window` property (global)** | Yes | No | No |

## Summary Table

| Scope Type | Where declared | Accessible |
|---|---|---|
| **Global** | Outside all functions and blocks | Everywhere |
| **Function** | Inside a function | Only inside that function |
| **Block** | Inside `{ }` with `let` / `const` | Only inside that block |
| **Module** | Top level of an ES module file | Only inside that file (unless exported) |
| **Lexical** | Nested functions | Inner can access outer, not the reverse |




# `var` vs `let` vs `const`

| Feature | `var` | `let` | `const` |
|---|---|---|---|
| **Introduced in** | ES1 (original) | ES6 (2015) | ES6 (2015) |
| **Scope** | Function scope | Block scope | Block scope |
| **Re-declare in same scope** | Allowed | Not allowed | Not allowed |
| **Re-assign value** | Allowed | Allowed | Not allowed |
| **Initialization** | Optional (`var a;`) | Optional (`let a;`) | Required (`const a = 1;`) |
| **Hoisting** | Hoisted, initialized as `undefined` | Hoisted, stays in the temporal dead zone (TDZ) until declared | Hoisted, stays in the temporal dead zone (TDZ) until declared |
| **Access before declaration** | `undefined` | `ReferenceError` | `ReferenceError` |
| **Becomes `window` property (global, classic script)** | Yes | No | No |
| **Use in loops** | Leaks outside the loop | Stays inside the loop | Stays inside the loop (cannot be used for a counter that changes) |
| **Mutating objects/arrays** | Allowed | Allowed | Allowed (only the reference is fixed) |
| **Recommended today** | Avoid | Use when the value changes | Use by default |

## Examples

```js
// Scope
if (true) {
  var a = 1;
  let b = 2;
  const c = 3;
}
console.log(a);   // 1
console.log(b);   // ReferenceError
console.log(c);   // ReferenceError
```

```js
// Re-declare and re-assign
var x = 1;
var x = 2;        // allowed

let y = 1;
// let y = 2;     // SyntaxError
y = 2;            // allowed

const z = 1;
// z = 2;         // TypeError: Assignment to constant variable
```

```js
// Hoisting
console.log(p);   // undefined
var p = 5;

console.log(q);   // ReferenceError (TDZ)
let q = 5;
```

```js
// const with objects: the reference is fixed, the content can change
const user = { name: "Ravi" };
user.name = "Anu";      // allowed
// user = {};           // TypeError
```

## Interview Line

> "`var` is function scoped, hoisted with `undefined`, and can be re-declared. `let` and `const` are block scoped and live in the temporal dead zone before declaration. `let` can be re-assigned, while `const` cannot be re-assigned, though the contents of a `const` object can still be changed."

# What is Hoisting?
Hoisting is JavaScript's behavior of moving declarations to the top of their scope during the creation (memory allocation) phase, before the code is executed. This means you can use some variables and functions before the line where they are declared.

**Important:** only the declarations are hoisted, not the initializations (values).

### Topics Covered

1. How Hoisting Works
2. Variable Hoisting (`var`, `let`, `const`)
3. Temporal Dead Zone (TDZ)
4. Function Hoisting
5. Class Hoisting
6. What is Hoisted and What is Not (Summary)
7. Function vs Variable Priority
8. Interview Questions

## 1. How Hoisting Works

JavaScript runs code in two phases:

1. **Creation phase:** memory is allocated for variables and functions in the scope.
2. **Execution phase:** code runs line by line and values are assigned.

```js
console.log(a);   // undefined
var a = 10;
console.log(a);   // 10
```

JavaScript treats the code above like this:

```js
var a;              // declaration is hoisted
console.log(a);     // undefined
a = 10;             // initialization stays in place
console.log(a);     // 10
```

Nothing is physically moved. The declaration is registered in memory before execution starts.

## 2. Variable Hoisting

### `var`

- Hoisted to the top of its **function scope** (or global scope).
- Automatically initialized with `undefined`.
- Can be read before the declaration without an error.

```js
function test() {
  console.log(x);   // undefined
  var x = 5;
  console.log(x);   // 5
}

test();
```

### `let` and `const`

- Also hoisted, but **not initialized**.
- They stay in the **Temporal Dead Zone (TDZ)** until the declaration line runs.
- Accessing them in the TDZ throws a `ReferenceError`.

```js
console.log(a);   // ReferenceError: Cannot access 'a' before initialization
let a = 10;

console.log(b);   // ReferenceError: Cannot access 'b' before initialization
const b = 20;
```

### Proof that `let` is hoisted

If `let` were not hoisted, the first `console.log` would print the outer value. Instead it throws, because the inner `x` is already registered in the block (in the TDZ).

```js
let x = "outer";

{
  console.log(x);   // ReferenceError (inner x is in the TDZ)
  let x = "inner";
}
```

## 3. Temporal Dead Zone (TDZ)

The TDZ is the time between **entering a scope** and **the line where the variable is declared and initialized**. During this time the variable exists but cannot be accessed.

```js
{
  // TDZ for `name` starts here
  console.log(name);    // ReferenceError
  let name = "Ravi";    // TDZ ends here
  console.log(name);    // Ravi
}
```

**Key points:**

- TDZ applies to `let`, `const`, and `class`.
- TDZ is based on **time (execution order)**, not on the position in the file.
- `typeof` also throws inside the TDZ.

```js
// TDZ is about time, not position
function show() {
  console.log(count);   // works, because it runs after initialization
}

let count = 1;
show();                 // 1
```

```js
// typeof behaves differently for undeclared vs TDZ
console.log(typeof notDeclared);   // "undefined" (no error)

console.log(typeof inTdz);         // ReferenceError
let inTdz = 1;
```

## 4. Function Hoisting

### Function Declaration (fully hoisted)

The whole function (name and body) is hoisted, so you can call it before it is defined.

```js
sayHello();   // Hello

function sayHello() {
  console.log("Hello");
}
```

### Function Expression with `var` (only the variable is hoisted)

The variable is hoisted as `undefined`. The function is assigned later, so calling it early throws a `TypeError`.

```js
sayHi();   // TypeError: sayHi is not a function

var sayHi = function () {
  console.log("Hi");
};
```

### Function Expression with `let` / `const` (TDZ)

```js
sayHey();   // ReferenceError: Cannot access 'sayHey' before initialization

const sayHey = function () {
  console.log("Hey");
};
```

### Arrow Function (same as function expression)

```js
add(2, 3);   // ReferenceError (const is in the TDZ)

const add = (a, b) => a + b;
```

```js
sub(5, 2);   // TypeError: sub is not a function (var is undefined)

var sub = (a, b) => a - b;
```

### Named Function Expression

Only the variable follows normal hoisting rules. The function name is available **only inside the function itself**.

```js
const calc = function factorial(n) {
  return n <= 1 ? 1 : n * factorial(n - 1);   // factorial is visible here
};

console.log(calc(4));         // 24
console.log(typeof factorial); // "undefined" (not visible outside)
```

### Other function types

- `async function name() {}` (declaration): hoisted like a normal declaration.
- `function* name() {}` (generator declaration): hoisted like a normal declaration.
- Async/generator/arrow **expressions** follow the variable rules (`var`, `let`, `const`).

## 5. Class Hoisting

Class declarations are hoisted but stay in the TDZ, just like `let` and `const`.

```js
const p = new Person();   // ReferenceError: Cannot access 'Person' before initialization

class Person {}
```

## 6. What is Hoisted and What is Not

| Declaration | Hoisted? | Initial value after hoisting | Use before declaration |
|---|---|---|---|
| `var` | Yes | `undefined` | Gives `undefined` |
| `let` | Yes (in TDZ) | Uninitialized | `ReferenceError` |
| `const` | Yes (in TDZ) | Uninitialized | `ReferenceError` |
| Function declaration | Yes | The complete function | Works normally |
| Function expression with `var` | Variable only | `undefined` | `TypeError` (not a function) |
| Function expression with `let` / `const` | Variable only (in TDZ) | Uninitialized | `ReferenceError` |
| Arrow function with `var` | Variable only | `undefined` | `TypeError` (not a function) |
| Arrow function with `let` / `const` | Variable only (in TDZ) | Uninitialized | `ReferenceError` |
| Class declaration | Yes (in TDZ) | Uninitialized | `ReferenceError` |
| `import` | Yes | Fully available | Works normally |
| Undeclared assignment (`x = 5`) | No | Not applicable | Creates an accidental global when it runs |

### Quick rule

- **Hoisted and usable:** `var` (as `undefined`), function declarations (fully), `import`.
- **Hoisted but in TDZ (not usable):** `let`, `const`, `class`.
- **Only the variable name is hoisted, not the function:** function expressions and arrow functions.

## 7. Function vs Variable Priority

Function declarations are hoisted **before** `var` variables. If both use the same name, the function wins during the creation phase, until a value is assigned.

```js
console.log(typeof foo);   // "function"

var foo = 5;

function foo() {}

console.log(typeof foo);   // "number" (assignment replaced the function)
```

## 8. Hoisting Inside Scopes

`var` is hoisted to the top of its **function**, not the global scope and not the block.

```js
var a = 1;

function test() {
  console.log(a);   // undefined (inner `a` is hoisted, it shadows the outer one)
  var a = 2;
}

test();
```

```js
function demo() {
  console.log(i);   // undefined (var ignores block scope)

  if (true) {
    var i = 10;
  }
}

demo();
```

## Interview Line

> "Hoisting means declarations are registered in memory during the creation phase, before execution. `var` is hoisted and initialized as `undefined`. `let`, `const`, and `class` are hoisted too, but stay in the temporal dead zone until their declaration line runs. Function declarations are fully hoisted, while function expressions and arrow functions only follow the rules of the variable that holds them."


# What is Global Execution Context ?
The Global Execution Context is the default environment created by the JavaScript engine when a program starts. It is created first, before any code runs, and it is the base of the call stack. There is only one GEC per program.

## Two Phases of the GEC
Phase 1: Creation (Memory Allocation) Phase
   - Creates the global object (window / global)
   - Sets this = global object
   - Scans the code and allocates memory:
        var            -> stored as undefined
        function       -> stored with the full function body
        let / const    -> stored but uninitialized (TDZ)

Phase 2: Execution (Code Execution) Phase
   - Runs line by line
   - Assigns the actual values to variables
   - Creates a new Function Execution Context whenever a function is called

# What is Type Conversion in JavaScript?
Type conversion is changing a value from one data type to another, for example a string to a number or a number to a string.

JavaScript is a dynamically typed language, so values often change type. This can happen **manually** (by the developer) or **automatically** (by the JavaScript engine).

## Types of Type Conversion

1. Explicit Conversion (Type Casting)
2. Implicit Conversion (Type Coercion)

| Type | Also called | Done by |
|---|---|---|
| Explicit | Type Casting | Developer |
| Implicit | Type Coercion | JavaScript engine |

---

## 1. Explicit Conversion (Type Casting)

### Definition
Type casting is when the developer **manually** converts a value from one type to another using built-in functions like `Number()`, `String()`, and `Boolean()`.

**Note:** the original variable is not changed. A new value is returned.

```js
let a = "10";
let b = Number(a);

console.log(a);          // "10" (unchanged)
console.log(b);          // 10
console.log(typeof b);   // "number"
```

### 1.1 Convert to Number

Functions: `Number()`, `parseInt()`, `parseFloat()`, unary `+`

```js
Number("42");        // 42
Number("3.14");      // 3.14
Number("");          // 0
Number("abc");       // NaN
Number(true);        // 1
Number(false);       // 0
Number(null);        // 0
Number(undefined);   // NaN

parseInt("12px");    // 12
parseInt("3.9");     // 3
parseFloat("3.14abc"); // 3.14

+"25";               // 25
```

### 1.2 Convert to String

Functions: `String()`, `toString()`, template literal

```js
String(123);         // "123"
String(true);        // "true"
String(null);        // "null"
String(undefined);   // "undefined"
String([1, 2, 3]);   // "1,2,3"

(123).toString();    // "123"
`${50}`;             // "50"
```

### 1.3 Convert to Boolean

Functions: `Boolean()`, `!!`

```js
Boolean(1);          // true
Boolean("hello");    // true
Boolean("");         // false
Boolean(0);          // false
Boolean(null);       // false
Boolean([]);         // true

!!"text";            // true
```

**Falsy values (only 8):** `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`

Everything else is truthy, including `"0"`, `"false"`, `[]`, and `{}`.

---

## 2. Implicit Conversion (Type Coercion)

### Definition
Type coercion is when JavaScript **automatically** converts a value from one type to another during an operation. The developer does not ask for it.

```js
let result = "5" * 2;
console.log(result);   // 10 (string "5" became number 5)
```

### 2.1 Coercion with `+` operator

If one side is a string, `+` joins them (string concatenation).

```js
"5" + 2;        // "52"
5 + "2";        // "52"
5 + 2;          // 7
1 + 2 + "3";    // "33"
true + 1;       // 2
null + 1;       // 1
undefined + 1;  // NaN
```

### 2.2 Coercion with `-`, `*`, `/`, `%`

These always convert to numbers.

```js
"10" - 5;       // 5
"5" * "2";      // 10
"10" / 2;       // 5
"abc" - 1;      // NaN
true * 5;       // 5
```

### 2.3 Coercion in conditions

Values become `true` or `false` inside `if`, `while`, and `!`.

```js
if ("hello") console.log("runs");   // runs
if (0) console.log("never");        // does not run
if ([]) console.log("runs");        // runs (empty array is truthy)
```

### 2.4 Coercion with `==` (loose equality)

`==` converts types before comparing. `===` does not.

```js
"1" == 1;            // true
0 == false;          // true
null == undefined;   // true
"1" === 1;           // false
```

### 2.5 Coercion with comparison (`<`, `>`)

```js
"10" > 5;       // true (string becomes number)
"10" < "9";     // true (both strings, compared as text)
```

---

## Type Casting vs Type Coercion

| Feature | Type Casting | Type Coercion |
|---|---|---|
| Also called | Explicit conversion | Implicit conversion |
| Done by | Developer | JavaScript engine |
| Control | Full control | No control |
| Example | `Number("5")` | `"5" * 2` |
| Readability | Clear | Can be confusing |

```js
// Type casting (manual)
let x = Number("10") + 5;   // 15

// Type coercion (automatic)
let y = "10" - 5;           // 5
let z = "10" + 5;           // "105"
```

---

## Tricky Examples

| Expression | Result | Reason |
|---|---|---|
| `"5" + 3` | `"53"` | `+` joins with a string |
| `"5" - 3` | `2` | `-` converts to number |
| `true + true` | `2` | `true` becomes 1 |
| `[] + []` | `""` | Both become empty strings |
| `null + 1` | `1` | `null` becomes 0 |
| `undefined + 1` | `NaN` | `undefined` becomes `NaN` |
| `null == 0` | `false` | `null` only equals `undefined` |
| `"b" + "a" + +"a" + "a"` | `"baNaNa"` | `+"a"` is `NaN` |

---

## Best Practices

- Use `===` instead of `==`.
- Convert values manually with `Number()`, `String()`, `Boolean()`.
- Input values from forms are always strings, so convert them before math.
- Use `Number.isNaN()` to check for `NaN`.

```js
const age = "25";              // from an input field
const nextAge = Number(age) + 1;   // 26, not "251"
```

## Interview Line

> "Type conversion is changing a value from one type to another. It is explicit (type casting) when the developer converts using `Number()`, `String()`, or `Boolean()`, and implicit (type coercion) when JavaScript converts automatically, for example with `+`, `-`, or `==`. The `+` operator joins strings if either side is a string, while `-`, `*`, and `/` convert to numbers."


# What is Rest Parameter and Spread Operator in JavaScript?
Both use the same three dots `...` (introduced in ES6), but they do opposite jobs depending on where they are used.

- **Rest parameter** collects many values into **one array**.
- **Spread operator** expands one array, string, or object into **individual values**.

| Feature | Rest | Spread |
|---|---|---|
| Symbol | `...` | `...` |
| Job | Collects (many to one) | Expands (one to many) |
| Used in | Function parameters, destructuring | Function calls, array literals, object literals |
| Result | A real array | Individual values |

---

## 1. Rest Parameter

### Definition
The rest parameter lets a function accept **any number of arguments** and collects them into a real array.

```js
function sum(...numbers) {
  console.log(numbers);   // [1, 2, 3, 4]
  return numbers.reduce((total, n) => total + n, 0);
}

console.log(sum(1, 2, 3, 4));   // 10
console.log(sum());             // 0 (numbers is an empty array)
```

### 1.1 Rest with Other Parameters

Normal parameters get their values first. The rest parameter collects the remaining arguments.

```js
function info(name, age, ...hobbies) {
  console.log(name);      // "Ravi"
  console.log(age);       // 25
  console.log(hobbies);   // ["cricket", "music", "coding"]
}

info("Ravi", 25, "cricket", "music", "coding");
```

### 1.2 Rules

- Only **one** rest parameter is allowed in a function.
- It must be the **last** parameter.
- It is a **real array**, so `map`, `filter`, `reduce`, and so on work directly.
- It is not counted in `function.length`.

```js
function wrong(...a, b) {}      // SyntaxError: rest parameter must be last
function wrong2(...a, ...b) {}  // SyntaxError: only one rest parameter

function test(a, b, ...rest) {}
console.log(test.length);       // 2 (rest is not counted)
```

### 1.3 Rest in Array Destructuring

Collects the remaining items into a new array.

```js
const [first, second, ...others] = [10, 20, 30, 40, 50];

console.log(first);    // 10
console.log(second);   // 20
console.log(others);   // [30, 40, 50]
```

### 1.4 Rest in Object Destructuring

Collects the remaining properties into a new object.

```js
const user = { id: 1, name: "Ravi", age: 25, city: "Bengaluru" };

const { id, ...details } = user;

console.log(id);        // 1
console.log(details);   // { name: "Ravi", age: 25, city: "Bengaluru" }
```

**Note:** in destructuring, the rest element must also be last.

### 1.5 Rest vs `arguments` Object

| Feature | Rest parameter | `arguments` |
|---|---|---|
| Type | Real array | Array-like object |
| Array methods (`map`, `filter`) | Yes | No (convert first) |
| Works in arrow functions | Yes | No |
| Can take only the remaining args | Yes | No (contains all) |
| Recommended today | Yes | Avoid |

```js
function oldWay() {
  console.log(arguments);          // Arguments object (array-like)
  // arguments.map(...)            // TypeError
}

const newWay = (...args) => {
  console.log(args);               // real array
  return args.map(n => n * 2);
};

console.log(newWay(1, 2, 3));      // [2, 4, 6]
```

---

## 2. Spread Operator

### Definition
The spread operator **expands** an iterable (array, string, Set, and so on) or an object into individual elements or properties.

```js
const nums = [1, 2, 3];
console.log(...nums);   // 1 2 3  (same as console.log(1, 2, 3))
```

### 2.1 Spread in Function Calls

Passes array items as separate arguments.

```js
const numbers = [5, 20, 10];

console.log(Math.max(...numbers));   // 20
console.log(Math.min(...numbers));   // 5

function add(a, b, c) {
  return a + b + c;
}

console.log(add(...[1, 2, 3]));      // 6
```

### 2.2 Spread with Arrays

**Copy an array**

```js
const original = [1, 2, 3];
const copy = [...original];

copy.push(4);
console.log(original);   // [1, 2, 3] (unchanged)
console.log(copy);       // [1, 2, 3, 4]
```

**Merge arrays**

```js
const a = [1, 2];
const b = [3, 4];

console.log([...a, ...b]);        // [1, 2, 3, 4]
console.log([0, ...a, 99, ...b]); // [0, 1, 2, 99, 3, 4]
```

**Add items without changing the original**

```js
const fruits = ["apple", "banana"];
const updated = [...fruits, "mango"];

console.log(fruits);    // ["apple", "banana"]
console.log(updated);   // ["apple", "banana", "mango"]
```

**Push many items into an existing array**

```js
const list = [1, 2];
list.push(...[3, 4, 5]);
console.log(list);      // [1, 2, 3, 4, 5]
```

### 2.3 Spread with Strings and Other Iterables

```js
console.log([..."hello"]);              // ["h", "e", "l", "l", "o"]
console.log([...new Set([1, 1, 2, 3])]);  // [1, 2, 3] (remove duplicates)
console.log([...new Map([["a", 1]])]);  // [["a", 1]]
```

### 2.4 Spread with Objects

**Copy an object**

```js
const user = { name: "Ravi", age: 25 };
const copy = { ...user };

copy.age = 30;
console.log(user.age);   // 25 (unchanged)
```

**Merge objects (later values override earlier ones)**

```js
const defaults = { theme: "light", lang: "en" };
const settings = { theme: "dark" };

const final = { ...defaults, ...settings };
console.log(final);   // { theme: "dark", lang: "en" }
```

**Update one property without mutating** (common in React state)

```js
const state = { name: "Ravi", age: 25 };
const newState = { ...state, age: 26 };

console.log(state);      // { name: "Ravi", age: 25 }
console.log(newState);   // { name: "Ravi", age: 26 }
```

**Add a new property**

```js
const person = { name: "Anu" };
console.log({ ...person, city: "Chennai" });   // { name: "Anu", city: "Chennai" }
```

### 2.5 Spread Works Only on Iterables (Arrays) and Objects

| Where | What can be spread |
|---|---|
| Function call `fn(...x)` | Iterables only (array, string, Set, Map) |
| Array literal `[...x]` | Iterables only |
| Object literal `{...x}` | Any object (own enumerable properties) |

```js
const obj = { a: 1 };

console.log({ ...obj });    // { a: 1 }
// console.log([...obj]);   // TypeError: obj is not iterable

console.log({ ...null });        // {} (no error)
console.log({ ...undefined });   // {} (no error)
// console.log([...null]);       // TypeError
```

---

## 3. Shallow Copy Warning

Spread makes a **shallow copy**. Only the first level is copied. Nested objects and arrays are still **shared** by reference.

```js
const user = { name: "Ravi", address: { city: "Bengaluru" } };
const copy = { ...user };

copy.address.city = "Chennai";

console.log(user.address.city);   // "Chennai" (original also changed)
```

For a deep copy, use `structuredClone(user)`.

```js
const deep = structuredClone(user);
deep.address.city = "Delhi";
console.log(user.address.city);   // "Chennai" (unchanged)
```

---

## Rest vs Spread

| Feature | Rest Parameter | Spread Operator |
|---|---|---|
| Purpose | Collects values into an array | Expands values out of an array or object |
| Position | Left side (parameters, destructuring target) | Right side (function call, array or object literal) |
| Example | `function f(...args) {}` | `f(...arr)` |
| Destructuring | `const [a, ...rest] = arr` | Not used |
| Output | Always an array (or object in object destructuring) | Individual values |

**Easy trick:**

- `...` in a **definition** (parameters, destructuring) is **rest**.
- `...` in a **usage** (calling, creating an array or object) is **spread**.

```js
function greet(...names) {            // rest: collects arguments
  console.log(names);
}

const people = ["Ravi", "Anu"];
greet(...people);                     // spread: expands the array
```

---

## Tricky Examples

| Expression | Result | Reason |
|---|---|---|
| `[...[1, 2], ...[3]]` | `[1, 2, 3]` | Spread merges arrays |
| `[..."abc"]` | `["a", "b", "c"]` | Strings are iterable |
| `{ ..."ab" }` | `{ 0: "a", 1: "b" }` | Object spread uses indexes as keys |
| `{ ...[10, 20] }` | `{ 0: 10, 1: 20 }` | Array indexes become keys |
| `{ a: 1, ...{ a: 2 } }` | `{ a: 2 }` | Later value wins |
| `{ ...{ a: 2 }, a: 1 }` | `{ a: 1 }` | Later value wins |
| `[...null]` | `TypeError` | `null` is not iterable |
| `{ ...null }` | `{}` | Ignored in object spread |
| `Math.max(...[])` | `-Infinity` | `Math.max()` with no arguments |

---

## Common Mistakes

- Putting the rest parameter anywhere except last.
- Using more than one rest parameter.
- Thinking spread makes a deep copy. It is only shallow.
- Spreading a plain object into an array: `[...obj]` throws `TypeError`.
- Confusing rest and spread because both use `...`.
- Spreading a huge array into a function call (for example `Math.max(...hugeArray)`), which can cause a `RangeError` because of too many arguments.

---

## Best Practices

- Use rest parameters instead of the `arguments` object.
- Use spread to copy or merge arrays and objects without changing the originals.
- Use `structuredClone()` when you need a deep copy.
- Put default values first in an object merge, and overrides after.

```js
const config = { ...defaults, ...userSettings };   // user settings override defaults
```

## Interview Line

> "Both rest and spread use `...`. The rest parameter collects the remaining arguments or elements into a real array, and it must be the last parameter. The spread operator does the opposite and expands an iterable or object into individual values, which is useful for copying, merging, and passing arguments. Spread makes only a shallow copy, so nested objects are still shared."


# What is Destructuring in JavaScript?
Destructuring (introduced in ES6) is a shorthand syntax that **unpacks** values from arrays or properties from objects into separate variables, in a single line.

Without destructuring:

```js
const user = { name: "Ravi", age: 25 };

const name = user.name;
const age = user.age;
```

With destructuring:

```js
const { name, age } = user;
```

### Types of Destructuring

1. Array Destructuring (uses `[ ]`, based on **position**)
2. Object Destructuring (uses `{ }`, based on **property name**)

| Feature | Array Destructuring | Object Destructuring |
|---|---|---|
| Brackets | `[ ]` | `{ }` |
| Matches by | Position (index) | Property name (key) |
| Order matters | Yes | No |
| Skip items | Yes, using commas | Just leave the property out |
| Rename variable | Any name directly | Use `key: newName` |

---

## 1. Array Destructuring

### Definition
Array destructuring unpacks values from an array (or any iterable) into variables, **based on their position**.

```js
const colors = ["red", "green", "blue"];

const [first, second, third] = colors;

console.log(first);    // "red"
console.log(second);   // "green"
console.log(third);    // "blue"
```

### 1.1 Skip Items

Leave an empty space between commas to skip a value.

```js
const [a, , c] = [10, 20, 30];

console.log(a);   // 10
console.log(c);   // 30
```

### 1.2 Default Values

A default is used only when the value is `undefined`.

```js
const [x = 1, y = 2, z = 3] = [10, 20];

console.log(x);   // 10
console.log(y);   // 20
console.log(z);   // 3 (default used)
```

```js
const [p = 5] = [null];
console.log(p);   // null (default is NOT used for null)
```

### 1.3 Rest in Array Destructuring

Collects the remaining items into a new array. It must be last.

```js
const [first, ...others] = [1, 2, 3, 4, 5];

console.log(first);    // 1
console.log(others);   // [2, 3, 4, 5]
```

### 1.4 Swap Variables

```js
let a = 1;
let b = 2;

[a, b] = [b, a];

console.log(a);   // 2
console.log(b);   // 1
```

### 1.5 Nested Array Destructuring

```js
const [a, [b, c], d] = [1, [2, 3], 4];

console.log(a, b, c, d);   // 1 2 3 4
```

### 1.6 Destructuring Function Return Values

```js
function getRange() {
  return [1, 100];
}

const [min, max] = getRange();

console.log(min);   // 1
console.log(max);   // 100
```

### 1.7 Destructuring Other Iterables

```js
const [h, e] = "hello";
console.log(h, e);   // "h" "e"

const [first] = new Set([7, 8, 9]);
console.log(first);  // 7
```

### 1.8 Fewer or More Values

```js
const [a, b, c] = [1, 2];
console.log(c);      // undefined (no value available)

const [x] = [1, 2, 3];
console.log(x);      // 1 (extra values are ignored)
```

---

## 2. Object Destructuring

### Definition
Object destructuring unpacks properties from an object into variables, **based on the property name**. Order does not matter.

```js
const user = { name: "Ravi", age: 25, city: "Bengaluru" };

const { name, age } = user;

console.log(name);   // "Ravi"
console.log(age);    // 25
```

### 2.1 Rename Variables

Syntax: `{ key: newName }`

```js
const user = { name: "Ravi", age: 25 };

const { name: userName, age: userAge } = user;

console.log(userName);   // "Ravi"
console.log(userAge);    // 25
// console.log(name);    // ReferenceError (name is not a variable)
```

### 2.2 Default Values

Used only when the property is `undefined`.

```js
const user = { name: "Ravi" };

const { name, age = 18, city = "Unknown" } = user;

console.log(age);    // 18
console.log(city);   // "Unknown"
```

### 2.3 Rename and Default Together

```js
const user = { name: "Ravi" };

const { age: userAge = 18 } = user;

console.log(userAge);   // 18
```

### 2.4 Rest in Object Destructuring

Collects the remaining properties into a new object. It must be last.

```js
const user = { id: 1, name: "Ravi", age: 25 };

const { id, ...details } = user;

console.log(id);        // 1
console.log(details);   // { name: "Ravi", age: 25 }
```

### 2.5 Nested Object Destructuring

```js
const user = {
  name: "Ravi",
  address: { city: "Bengaluru", pin: 560001 }
};

const { address: { city, pin } } = user;

console.log(city);      // "Bengaluru"
console.log(pin);       // 560001
// console.log(address); // ReferenceError (address is not a variable)
```

To get both the parent and the child:

```js
const { address, address: { city } } = user;
```

### 2.6 Computed Property Names

```js
const key = "name";
const { [key]: value } = { name: "Ravi" };

console.log(value);   // "Ravi"
```

### 2.7 Assign to Existing Variables

Wrap the statement in parentheses, otherwise `{` is treated as a block.

```js
let name, age;

({ name, age } = { name: "Ravi", age: 25 });

console.log(name, age);   // "Ravi" 25
```

### 2.8 Missing Properties

```js
const { email } = { name: "Ravi" };
console.log(email);   // undefined
```

---

## 3. Destructuring in Function Parameters

Very common with objects. Pass one object instead of many arguments.

```js
function showUser({ name, age = 18 }) {
  console.log(`${name} is ${age}`);
}

showUser({ name: "Ravi", age: 25 });   // Ravi is 25
showUser({ name: "Anu" });             // Anu is 18
```

Give the whole parameter a default to avoid an error when nothing is passed.

```js
function setup({ theme = "light", lang = "en" } = {}) {
  console.log(theme, lang);
}

setup();                    // light en
setup({ theme: "dark" });   // dark en
```

With arrays:

```js
function sum([a, b]) {
  return a + b;
}

console.log(sum([5, 10]));   // 15
```

---

## 4. Destructuring in Loops

```js
const users = [
  { name: "Ravi", age: 25 },
  { name: "Anu", age: 22 }
];

for (const { name, age } of users) {
  console.log(name, age);
}
// Ravi 25
// Anu 22
```

```js
const entries = Object.entries({ a: 1, b: 2 });

for (const [key, value] of entries) {
  console.log(key, value);
}
// a 1
// b 2
```

```js
const map = new Map([["x", 10], ["y", 20]]);

for (const [key, value] of map) {
  console.log(key, value);
}
```

---

## 5. Real-World Use Cases

```js
// React useState (array destructuring)
const [count, setCount] = useState(0);

// Props in a component (object destructuring)
function Card({ title, price }) {}

// Import from a module (similar syntax, but not real destructuring)
import { useState } from "react";

// Extract values from an API response
const { data, status } = await fetchUsers();

// Regex match result
const [, year, month] = "2026-12".match(/(\d+)-(\d+)/);
```

---

## Array vs Object Destructuring

| Feature | Array | Object |
|---|---|---|
| Syntax | `const [a, b] = arr` | `const { a, b } = obj` |
| Based on | Position | Property name |
| Rename | Any variable name | `{ key: newName }` |
| Skip | `[a, , c]` | Just don't list it |
| Default | `[a = 1]` | `{ a = 1 }` |
| Rest | `[a, ...rest]` (array) | `{ a, ...rest }` (object) |
| Works on | Any iterable | Any object (and primitives) |
| Swap variables | Yes | No |

---

## Shallow Copy Warning

Destructuring copies **references** for nested objects, not new copies.

```js
const user = { name: "Ravi", address: { city: "Bengaluru" } };
const { address } = user;

address.city = "Chennai";

console.log(user.address.city);   // "Chennai" (same object)
```

---

## Tricky Examples

| Expression | Result | Reason |
|---|---|---|
| `const [a] = []` | `a` is `undefined` | No value at index 0 |
| `const [a = 5] = [undefined]` | `a` is `5` | Default used for `undefined` |
| `const [a = 5] = [null]` | `a` is `null` | Default not used for `null` |
| `const { a } = {}` | `a` is `undefined` | Property missing |
| `const { a } = null` | `TypeError` | Cannot destructure `null` |
| `const { a } = undefined` | `TypeError` | Cannot destructure `undefined` |
| `const [a] = {}` | `TypeError` | Object is not iterable |
| `const { length } = "hello"` | `5` | Strings have properties |
| `const [a, b] = "hi"` | `"h"`, `"i"` | Strings are iterable |
| `{ a } = obj;` | `SyntaxError` | `{` starts a block, use `({ a } = obj);` |

---

## Common Mistakes

- Using `[ ]` for objects or `{ }` for arrays.
- Expecting order to matter in object destructuring. It does not.
- Forgetting parentheses when assigning to existing variables: `({ a } = obj)`.
- Destructuring `null` or `undefined`, which throws `TypeError`. Use a default: `const { a } = obj ?? {}`.
- Expecting defaults to work for `null`. They work only for `undefined`.
- Thinking nested destructuring creates a variable for the parent (`address`).
- Forgetting a default for the whole parameter: `function f({ a }) {}` throws if called as `f()`.
- Thinking destructuring makes a deep copy. It does not.

---

## Best Practices

- Use object destructuring for function parameters with many options.
- Give default values to avoid `undefined`.
- Use array destructuring for fixed-order values (tuples, `useState`, `Object.entries`).
- Rename variables to avoid name clashes: `{ name: userName }`.
- Do not go too deep with nested destructuring. It hurts readability.
- Use `const` unless you need to reassign the variable.

```js
// Good: clear and short
const { name, email } = user;

// Too deep: hard to read
const { a: { b: { c: { d } } } } = obj;
```

## Interview Line

> "Destructuring is an ES6 syntax that unpacks values from arrays or properties from objects into variables. Array destructuring uses `[ ]` and works by position, so order matters, while object destructuring uses `{ }` and works by property name, so order does not matter. Both support default values, which apply only for `undefined`, and the rest syntax. Objects can also be renamed with `{ key: newName }`. Destructuring `null` or `undefined` throws a `TypeError`, and it copies references, not deep copies."


# What is `this` in JavaScript?
`this` is a special keyword that refers to the **object that is executing the current code**. Its value is **not fixed when the function is written**. It is decided by **how the function is called** (the call site).

The only exception is the **arrow function**, which has no `this` of its own and uses the `this` of the surrounding scope (lexical `this`).

```js
const user = {
  name: "Ravi",
  greet() {
    console.log(this.name);
  }
};

user.greet();   // "Ravi" (called by user, so this = user)
```

### Ways `this` Gets Its Value

1. Global Context
2. Function Call (Default Binding)
3. Method Call (Implicit Binding)
4. `call`, `apply`, `bind` (Explicit Binding)
5. `new` (Constructor Binding)
6. Arrow Functions (Lexical `this`)

| Binding | How it is called | Value of `this` |
|---|---|---|
| Default | `fn()` | `globalThis` (sloppy mode) or `undefined` (strict mode) |
| Implicit | `obj.fn()` | `obj` |
| Explicit | `fn.call(obj)` / `apply` / `bind` | `obj` (the one you pass) |
| New | `new Fn()` | The newly created object |
| Arrow | `() => {}` | `this` of the outer scope |

**Easy trick:** look at the **left side of the dot** at the call site. `obj.fn()` means `this` is `obj`. No dot means default binding.

---

## 1. `this` in Global Context

| Environment | Value of `this` at top level |
|---|---|
| Browser (classic script) | `window` |
| Browser (ES module) | `undefined` |
| Node.js (CommonJS file) | `module.exports` (an empty object `{}`) |

```js
console.log(this === window);   // true in a browser classic script
```

---

## 2. `this` in a Normal Function (Default Binding)

When a function is called on its own, `this` is the global object in sloppy mode and `undefined` in strict mode.

```js
function show() {
  console.log(this);
}

show();   // window (sloppy mode)
```

```js
"use strict";

function show() {
  console.log(this);
}

show();   // undefined (strict mode)
```

**Note:** ES modules and class bodies are always in strict mode.

---

## 3. `this` in a Method (Implicit Binding)

When a function is called as `object.method()`, `this` is that object.

```js
const user = {
  name: "Ravi",
  age: 25,
  info() {
    console.log(this.name, this.age);
  }
};

user.info();   // "Ravi" 25
```

**Nested objects:** `this` is the object **directly before the last dot**.

```js
const company = {
  name: "ABC",
  team: {
    name: "Frontend",
    show() {
      console.log(this.name);
    }
  }
};

company.team.show();   // "Frontend" (this = team, not company)
```

---

## 4. Losing `this`

If you take a method out of its object, `this` is no longer the object.

```js
const user = {
  name: "Ravi",
  greet() {
    console.log(this.name);
  }
};

const fn = user.greet;   // only the function is copied
fn();                    // undefined (this is window or undefined)
```

**Common places where `this` is lost:**

```js
// 1. Passing a method as a callback
setTimeout(user.greet, 1000);        // this is lost

// 2. Assigning a method to a variable
const g = user.greet;
g();                                 // this is lost

// 3. Passing to array methods
[1, 2].forEach(user.greet);          // this is lost

// 4. Event listener references
button.addEventListener("click", user.greet);   // this = button, not user
```

**Fixes:**

```js
// Fix 1: wrap in an arrow function
setTimeout(() => user.greet(), 1000);

// Fix 2: bind
setTimeout(user.greet.bind(user), 1000);

// Fix 3: thisArg (some array methods accept it)
[1, 2].forEach(user.greet, user);
```

---

## 5. Explicit Binding: `call`, `apply`, `bind`

These three let you **choose** the value of `this`.

```js
function intro(city, country) {
  console.log(`${this.name} from ${city}, ${country}`);
}

const user = { name: "Ravi" };
```

### 5.1 `call(thisArg, arg1, arg2, ...)`

Calls the function **immediately**. Arguments are passed one by one.

```js
intro.call(user, "Bengaluru", "India");   // Ravi from Bengaluru, India
```

### 5.2 `apply(thisArg, [args])`

Calls the function **immediately**. Arguments are passed as an **array**.

```js
intro.apply(user, ["Bengaluru", "India"]);   // Ravi from Bengaluru, India
```

### 5.3 `bind(thisArg, arg1, ...)`

Does **not** call the function. It returns a **new function** with `this` fixed.

```js
const bound = intro.bind(user, "Bengaluru");

bound("India");   // Ravi from Bengaluru, India
```

| Feature | `call` | `apply` | `bind` |
|---|---|---|---|
| Runs immediately | Yes | Yes | No (returns a new function) |
| Arguments | Separate values | One array | Separate values (can be partial) |
| Returns | Function result | Function result | A new bound function |
| Use case | Borrow a method | Borrow a method with an array of args | Fix `this` for later (callbacks) |

**Method borrowing:**

```js
const person1 = { name: "Ravi", hello() { return "Hi " + this.name; } };
const person2 = { name: "Anu" };

console.log(person1.hello.call(person2));   // "Hi Anu"
```

**Rules for `bind`:**

- A bound function cannot be re-bound. A second `bind`, `call`, or `apply` will not change its `this`.
- `new` on a bound function still creates a new object and overrides the bound `this`.

```js
function show() { console.log(this.name); }

const a = show.bind({ name: "A" });
const b = a.bind({ name: "B" });

b();   // "A" (first bind wins)
```

---

## 6. `this` with `new` (Constructor Binding)

When a function is called with `new`, JavaScript:

1. Creates a new empty object.
2. Sets `this` to that new object.
3. Runs the function body.
4. Returns `this` automatically (unless the function returns another object).

```js
function Person(name, age) {
  this.name = name;
  this.age = age;
}

const p = new Person("Ravi", 25);

console.log(p.name);   // "Ravi"
console.log(p.age);    // 25
```

Calling a constructor **without** `new` is a common mistake.

```js
const p2 = Person("Anu", 22);   // this = window (sloppy) or undefined (strict)
console.log(p2);                // undefined
```

---

## 7. `this` in Arrow Functions (Lexical `this`)

Arrow functions do **not** have their own `this`. They take `this` from the place where they are **written**. It cannot be changed with `call`, `apply`, or `bind`.

```js
const user = {
  name: "Ravi",
  greet() {
    const inner = () => {
      console.log(this.name);   // this comes from greet()
    };
    inner();
  }
};

user.greet();   // "Ravi"
```

**Fixing a lost `this` inside a callback:**

```js
const timer = {
  seconds: 0,
  start() {
    setInterval(() => {
      this.seconds++;           // this = timer
      console.log(this.seconds);
    }, 1000);
  }
};
```

```js
// With a normal function, this is lost
const timer2 = {
  seconds: 0,
  start() {
    setInterval(function () {
      this.seconds++;           // this is window or undefined, not timer2
    }, 1000);
  }
};
```

### Arrow function as an object method (mistake)

```js
const user = {
  name: "Ravi",
  greet: () => {
    console.log(this.name);   // this is NOT user
  }
};

user.greet();   // undefined (this is the outer scope, not the object)
```

**Do not use arrow functions for:**

- Object methods
- Constructors (`new` on an arrow function throws `TypeError`)
- Prototype methods
- Event handlers when you need `this` to be the element

| Feature | Normal function | Arrow function |
|---|---|---|
| Own `this` | Yes (depends on the call) | No (uses outer `this`) |
| `call` / `apply` / `bind` change `this` | Yes | No |
| Can be used with `new` | Yes | No |
| Own `arguments` object | Yes | No |

---

## 8. `this` in Event Handlers

In a normal function handler, `this` is the element that received the event (same as `event.currentTarget`).

```js
button.addEventListener("click", function () {
  console.log(this);   // the button element
});
```

```js
button.addEventListener("click", () => {
  console.log(this);   // NOT the button, this is the outer scope (window in a script)
});
```

---

## 9. `this` in Classes

Inside class methods, `this` is the instance, if the method is called on it.

```js
class User {
  constructor(name) {
    this.name = name;
  }

  greet() {
    console.log(this.name);
  }
}

const u = new User("Ravi");
u.greet();   // "Ravi"

const fn = u.greet;
fn();        // TypeError: Cannot read properties of undefined (class code is strict)
```

**Fix 1: bind in the constructor**

```js
class User {
  constructor(name) {
    this.name = name;
    this.greet = this.greet.bind(this);
  }

  greet() {
    console.log(this.name);
  }
}
```

**Fix 2: arrow function as a class field**

```js
class User {
  name = "Ravi";

  greet = () => {
    console.log(this.name);   // always the instance
  };
}

const { greet } = new User();
greet();   // "Ravi"
```

---

## 10. Priority of `this` Binding

When more than one rule applies, this is the order (highest first):

1. `new` binding
2. Explicit binding (`call`, `apply`, `bind`)
3. Implicit binding (`obj.method()`)
4. Default binding (global or `undefined`)

Arrow functions ignore all of these and use the outer `this`.

```js
function show() { console.log(this.name); }

const obj1 = { name: "obj1", show };
const obj2 = { name: "obj2" };

obj1.show();            // "obj1" (implicit)
obj1.show.call(obj2);   // "obj2" (explicit beats implicit)
```

---

## `this` Cheat Sheet

| Code | `this` is |
|---|---|
| `console.log(this)` at top level (browser script) | `window` |
| `fn()` | `window` (sloppy) / `undefined` (strict) |
| `obj.fn()` | `obj` |
| `fn.call(obj)` | `obj` |
| `fn.bind(obj)()` | `obj` |
| `new Fn()` | The new object |
| `() => this` | Outer scope's `this` |
| Normal function event handler | The element |
| Class method called on instance | The instance |
| `setTimeout(function () {})` | `window` (sloppy) / `undefined` (strict), in browsers |

---

## Tricky Examples

| Code | Result | Reason |
|---|---|---|
| `const f = obj.method; f()` | `this` lost | No object before the call |
| `(obj.method)()` | `this` is `obj` | Parentheses alone do not change the reference |
| `(0, obj.method)()` | `this` lost | The comma operator returns the plain function |
| `obj.method.call(null)` | Global (sloppy) / `null` (strict) | `null` is used as is in strict mode |
| `new (() => {})` | `TypeError` | Arrow functions are not constructors |
| `bound.call(other)` | Still the bound object | `bind` cannot be overridden |
| `[1, 2].map(function () { return this; })` | Global / `undefined` | No `thisArg` passed |
| `[1, 2].map(function () { return this; }, obj)` | `obj` | `thisArg` is the second argument |
| `[1, 2].map(() => this)` | Outer `this` | Arrow function |

```js
const obj = {
  name: "Ravi",
  method() { return this?.name; }
};

console.log(obj.method());        // "Ravi"
console.log((obj.method)());      // "Ravi"
console.log((0, obj.method)());   // undefined
```

---

## Common Mistakes

- Thinking `this` depends on where a function is **written**. It depends on how it is **called** (except for arrow functions).
- Using an arrow function as an object method and expecting `this` to be the object.
- Passing `obj.method` as a callback and losing `this`.
- Forgetting `new` when calling a constructor function.
- Expecting `this` inside a nested normal function to be the outer object.
- Using `this` inside an arrow function with `call` or `bind` and expecting it to change.
- Assuming `this` is always `window`. It can be `undefined` in strict mode, modules, and classes.

---

## Best Practices

- Use arrow functions for callbacks inside methods (`setTimeout`, `map`, `forEach`).
- Use normal functions or method shorthand for object methods.
- Use `bind` or arrow class fields when passing class methods as callbacks.
- Use `"use strict"` (or ES modules) so a lost `this` fails loudly with `undefined` instead of silently using `window`.
- Avoid relying on `this` in standalone functions. Pass values as parameters instead.

## Interview Line

> "`this` refers to the object that is executing the current code, and its value is decided by how a function is called, not where it is written. With `obj.method()` it is `obj`, with a plain call it is the global object in sloppy mode and `undefined` in strict mode, with `call`, `apply`, or `bind` it is the object I pass, and with `new` it is the newly created object. Arrow functions have no `this` of their own and use the `this` of the enclosing scope, so `call`, `apply`, and `bind` cannot change it. The priority is `new`, then explicit binding, then implicit binding, then default binding."


# What are `call`, `apply`, and `bind` in JavaScript?
`call`, `apply`, and `bind` are built-in methods available on **every function**. They let you **manually set the value of `this`** when running a function. This is called **explicit binding**.

```js
function intro() {
  console.log(this.name);
}

const user = { name: "Ravi" };

intro.call(user);    // "Ravi"
intro.apply(user);   // "Ravi"
intro.bind(user)();  // "Ravi"
```

### Why do we need them?

1. To **borrow a method** from one object and use it on another.
2. To **fix a lost `this`** (callbacks, timers, event handlers).
3. To **pass arguments** in different ways (separately or as an array).
4. To **reuse one function** with many different objects.

| Method | Runs immediately? | Arguments | Returns |
|---|---|---|---|
| `call` | Yes | Separate values | Function result |
| `apply` | Yes | One array | Function result |
| `bind` | No | Separate values (can be partial) | A new function |

**Easy trick:**

- **C**all = **C**omma separated arguments
- **A**pply = **A**rray of arguments
- **B**ind = **B**ack later (returns a function to call later)

---

## 1. `call()`

### Definition
`call` runs the function **immediately** with a chosen `this`. Arguments are passed **one by one**.

**Syntax:** `function.call(thisArg, arg1, arg2, ...)`

```js
function intro(city, country) {
  console.log(`${this.name} from ${city}, ${country}`);
}

const user = { name: "Ravi" };

intro.call(user, "Bengaluru", "India");   // Ravi from Bengaluru, India
```

### 1.1 Method Borrowing

```js
const person1 = {
  name: "Ravi",
  hello() {
    return "Hi " + this.name;
  }
};

const person2 = { name: "Anu" };

console.log(person1.hello.call(person2));   // "Hi Anu"
```

### 1.2 Reuse a Function for Many Objects

```js
function showAge() {
  console.log(`${this.name} is ${this.age}`);
}

showAge.call({ name: "Ravi", age: 25 });   // Ravi is 25
showAge.call({ name: "Anu", age: 22 });    // Anu is 22
```

### 1.3 Constructor Chaining (older style)

```js
function Person(name) {
  this.name = name;
}

function Student(name, grade) {
  Person.call(this, name);   // reuse the Person constructor
  this.grade = grade;
}

const s = new Student("Ravi", 10);
console.log(s.name, s.grade);   // "Ravi" 10
```

### 1.4 Using Array Methods on Array-like Objects

```js
function list() {
  return Array.prototype.map.call(arguments, n => n * 2);
}

console.log(list(1, 2, 3));   // [2, 4, 6]
```

---

## 2. `apply()`

### Definition
`apply` is the same as `call`, but arguments are passed as **one array**.

**Syntax:** `function.apply(thisArg, [arg1, arg2, ...])`

```js
function intro(city, country) {
  console.log(`${this.name} from ${city}, ${country}`);
}

const user = { name: "Ravi" };

intro.apply(user, ["Bengaluru", "India"]);   // Ravi from Bengaluru, India
```

### 2.1 Find Max or Min of an Array

```js
const numbers = [5, 20, 10];

console.log(Math.max.apply(null, numbers));   // 20
console.log(Math.min.apply(null, numbers));   // 5

// Modern way
console.log(Math.max(...numbers));            // 20
```

### 2.2 Merge Arrays

```js
const a = [1, 2];
const b = [3, 4];

a.push.apply(a, b);
console.log(a);   // [1, 2, 3, 4]
```

**Note:** `null` is passed as `thisArg` when the function does not use `this`.

---

## 3. `bind()`

### Definition
`bind` does **not** run the function. It returns a **new function** with `this` (and optionally some arguments) permanently fixed.

**Syntax:** `const newFn = function.bind(thisArg, arg1, arg2, ...)`

```js
function intro(city, country) {
  console.log(`${this.name} from ${city}, ${country}`);
}

const user = { name: "Ravi" };

const bound = intro.bind(user, "Bengaluru");

bound("India");   // Ravi from Bengaluru, India
```

### 3.1 Fix a Lost `this`

```js
const user = {
  name: "Ravi",
  greet() {
    console.log(this.name);
  }
};

setTimeout(user.greet, 1000);               // undefined (this lost)
setTimeout(user.greet.bind(user), 1000);    // "Ravi"
```

### 3.2 Partial Application (preset arguments)

```js
function multiply(a, b) {
  return a * b;
}

const double = multiply.bind(null, 2);
const triple = multiply.bind(null, 3);

console.log(double(5));   // 10
console.log(triple(5));   // 15
```

### 3.3 Event Handlers and Classes

```js
class Counter {
  constructor() {
    this.count = 0;
    this.increment = this.increment.bind(this);
  }

  increment() {
    this.count++;
    console.log(this.count);
  }
}

const c = new Counter();
button.addEventListener("click", c.increment);   // this stays c
```

### 3.4 Rules of `bind`

- A bound function **cannot be re-bound**. The first `bind` wins.
- `call` and `apply` cannot change the `this` of a bound function.
- Bound functions can still be used with `new`, and then `new` overrides the bound `this`.

```js
function show() {
  console.log(this.name);
}

const a = show.bind({ name: "A" });
const b = a.bind({ name: "B" });

b();                         // "A" (first bind wins)
a.call({ name: "C" });       // "A" (call cannot override)
```

---

## `call` vs `apply` vs `bind`

| Feature | `call` | `apply` | `bind` |
|---|---|---|---|
| Runs immediately | Yes | Yes | No |
| Returns | Function result | Function result | New function |
| Arguments | `a, b, c` | `[a, b, c]` | `a, b, c` (partial allowed) |
| Changes original function | No | No | No |
| Best for | One-time call with a chosen `this` | Arguments already in an array | Callbacks, events, reuse later |
| Syntax | `fn.call(obj, 1, 2)` | `fn.apply(obj, [1, 2])` | `fn.bind(obj, 1, 2)` |

```js
function add(a, b) {
  return this.base + a + b;
}

const obj = { base: 10 };

console.log(add.call(obj, 1, 2));      // 13
console.log(add.apply(obj, [1, 2]));   // 13

const fn = add.bind(obj, 1, 2);
console.log(fn());                     // 13
```

---

## What if `thisArg` is `null` or `undefined`?

| Mode | `this` becomes |
|---|---|
| Sloppy mode | `globalThis` (`window` in browsers) |
| Strict mode | `null` or `undefined` (used as is) |

Primitive values passed as `thisArg` are wrapped in sloppy mode (`5` becomes `Number` object) and kept as they are in strict mode.

---

## Arrow Functions Ignore `call`, `apply`, `bind`

Arrow functions have no own `this`, so the `thisArg` is ignored. Only the arguments are used.

```js
const arrow = () => console.log(this);

arrow.call({ name: "Ravi" });   // still the outer this, not { name: "Ravi" }
```

---

## Polyfill of `bind` (Interview Question)

```js
Function.prototype.myBind = function (context, ...args1) {
  const fn = this;

  return function (...args2) {
    return fn.apply(context, [...args1, ...args2]);
  };
};

function greet(greeting, punctuation) {
  console.log(`${greeting}, ${this.name}${punctuation}`);
}

const user = { name: "Ravi" };
const hello = greet.myBind(user, "Hello");

hello("!");   // Hello, Ravi!
```

---

## Tricky Examples

| Code | Result | Reason |
|---|---|---|
| `fn.call()` | `this` is global / `undefined` | No `thisArg` given |
| `fn.apply(obj, 5)` | `TypeError` | Second argument must be an array-like or `undefined` |
| `fn.apply(obj, null)` | Works, no arguments | `null` and `undefined` mean no arguments |
| `fn.bind(obj)()` | Runs with `obj` | `bind` returns a function, so you must call it |
| `fn.bind(obj)` | Nothing runs | Returns a function only |
| `show.bind(a).bind(b)()` | Uses `a` | First bind wins |
| `arrow.call(obj)` | Outer `this` | Arrow functions ignore `thisArg` |
| `boundFn.name` | `"bound fn"` | `bind` adds the prefix `bound ` |

---

## Common Mistakes

- Forgetting that `bind` returns a function and does **not** run it.
- Passing arguments as an array to `call` (use `apply`) or as separate values to `apply`.
- Expecting `call`, `apply`, or `bind` to change `this` in an arrow function.
- Trying to re-bind an already bound function.
- Using `bind` inside a render loop or in every call (creates a new function each time).
- Passing a non-array value as the second argument of `apply`.

---

## Best Practices

- Use `call` when you know the arguments one by one.
- Use spread (`fn.call(obj, ...args)`) instead of `apply` in modern code.
- Use `bind` once (in a constructor or at setup), not repeatedly in hot code.
- Prefer arrow functions for simple callbacks that need the outer `this`.
- Pass `null` as `thisArg` when the function does not use `this`.

## Interview Line

> "`call`, `apply`, and `bind` let me set `this` explicitly for a function. `call` runs the function immediately and takes arguments one by one, `apply` runs it immediately and takes arguments as an array, and `bind` does not run it but returns a new function with `this` permanently fixed, and it can also preset arguments. Arrow functions ignore all three, and a bound function cannot be re-bound."


# What is Prototype in JavaScript?

## Simple Definition
A **prototype** is a **shared object** that other objects can borrow properties and methods from.

Every object in JavaScript has a hidden link to another object. That linked object is its **prototype**. If an object does not have a property you ask for, JavaScript **checks its prototype** automatically.

## Real-Life Example
Think of a **recipe book in a family**.

- Each person (object) has their own notes (own properties).
- Everyone also shares **one common recipe book** (prototype).
- If you don't have a recipe in your notes, you look in the shared book.
- Nobody makes a separate copy of the book. Everyone uses the same one.

```
Your notes  ->  Shared recipe book  ->  (nothing more)
```

## First Example

```js
const arr = [1, 2, 3];

arr.map(n => n * 2);                      // works
console.log(arr.hasOwnProperty("map"));   // false
```

We never wrote `map` inside `arr`, yet it works. Why?

`arr` does not have `map` itself. JavaScript finds it in `Array.prototype`, the shared object for all arrays.

### Topics Covered

1. Why Do We Need Prototypes?
2. `prototype` vs `__proto__`
3. Prototype Chain
4. Constructor Function with Prototype
5. What Happens When We Use `new`
6. Own Property vs Inherited Property
7. Property Shadowing
8. Inheritance Using Prototypes
9. Built-in Prototypes
10. Prototype and Classes

---

## 1. Why Do We Need Prototypes?

### Problem: Every object gets its own copy of the method

```js
function User(name) {
  this.name = name;
  this.greet = function () {
    console.log("Hi " + this.name);
  };
}

const u1 = new User("Ravi");
const u2 = new User("Anu");

console.log(u1.greet === u2.greet);   // false
```

`false` means `u1` and `u2` each have a **different copy** of `greet`.
- 2 users = 2 copies
- 10,000 users = 10,000 copies

This wastes memory.

### Solution: Keep the method in one shared place (prototype)

```js
function User(name) {
  this.name = name;
}

User.prototype.greet = function () {
  console.log("Hi " + this.name);
};

const u1 = new User("Ravi");
const u2 = new User("Anu");

u1.greet();                           // "Hi Ravi"
u2.greet();                           // "Hi Anu"
console.log(u1.greet === u2.greet);   // true
```

Now there is **only one** `greet` function and everyone shares it.

### What prototypes solve

| Problem | Solution |
|---|---|
| Same method copied into every object | One shared copy on the prototype |
| Want to reuse code from another object | Inherit it through the prototype link |
| Need inheritance in JavaScript | Objects are linked in a chain |
| Arrays, strings, and so on need many methods | All stored once on shared prototypes |

---

## 2. `prototype` vs `__proto__`

Beginners often mix these up. Remember this:

| | `prototype` | `__proto__` |
|---|---|---|
| Belongs to | A **function** | An **object** |
| Think of it as | The blueprint (shared recipe book) | The link that points to that book |
| Used for | Storing shared methods | Looking up missing properties |

```js
function User(name) {
  this.name = name;
}

const u = new User("Ravi");

console.log(u.__proto__ === User.prototype);   // true
```

Read it as: *"The link of `u` points to the shared book of `User`."*

**Tip:** `__proto__` is old style. In real code use:

```js
Object.getPrototypeOf(u);   // same result as u.__proto__
```

---

## 3. Prototype Chain

If a property is not found in the object, JavaScript checks its prototype. If it's not there, it checks that prototype's prototype, and so on until it reaches `null`. This path is the **prototype chain**.

```
object  ->  its prototype  ->  Object.prototype  ->  null
```

```js
const grandParent = { a: 1 };

const parent = Object.create(grandParent);   // parent's prototype = grandParent
parent.b = 2;

const child = Object.create(parent);         // child's prototype = parent
child.c = 3;

console.log(child.c);   // 3  (found in child)
console.log(child.b);   // 2  (found in parent)
console.log(child.a);   // 1  (found in grandParent)
console.log(child.x);   // undefined (not found anywhere)
```

**Step by step for `child.a`:**
1. Is `a` in `child`? No.
2. Is `a` in `parent`? No.
3. Is `a` in `grandParent`? Yes, return `1`.

**Chain of an array:**

```
[1, 2, 3]  ->  Array.prototype  ->  Object.prototype  ->  null
```

---

## 4. Constructor Function with Prototype

A **constructor function** is a normal function used with `new` to create many similar objects.

```js
function Person(name, age) {
  this.name = name;     // different for each person
  this.age = age;
}

Person.prototype.sayHi = function () {   // same for everyone
  console.log("Hi, I am " + this.name);
};

const p1 = new Person("Ravi", 25);
const p2 = new Person("Anu", 22);

p1.sayHi();   // "Hi, I am Ravi"
p2.sayHi();   // "Hi, I am Anu"
```

**Easy rule:**
- Data that is **different** for each object goes in the constructor (`this.name`).
- Methods that are **same** for all objects go on the prototype.

---

## 5. What Happens When We Use `new`

```js
const p = new Person("Ravi", 25);
```

JavaScript does these 4 steps:

1. Creates a new empty object `{}`.
2. Links it to `Person.prototype`.
3. Runs `Person` with `this` pointing to the new object.
4. Returns the new object.

---

## 6. Own Property vs Inherited Property

- **Own property:** stored directly inside the object.
- **Inherited property:** comes from the prototype.

```js
function Person(name) {
  this.name = name;
}
Person.prototype.sayHi = function () {};

const p = new Person("Ravi");

console.log(Object.hasOwn(p, "name"));    // true  (own)
console.log(Object.hasOwn(p, "sayHi"));   // false (inherited)
console.log("sayHi" in p);                // true  (own or inherited)
```

| Check | Meaning |
|---|---|
| `Object.hasOwn(obj, "x")` | Is `x` stored directly in this object? |
| `"x" in obj` | Is `x` available anywhere in the chain? |
| `Object.keys(obj)` | Only own properties |

---

## 7. Property Shadowing

If the object has its **own** property with the same name as the prototype's, the object's own one is used.

```js
function Person() {}
Person.prototype.type = "human";

const p = new Person();
console.log(p.type);   // "human" (from prototype)

p.type = "robot";      // creates an own property
console.log(p.type);   // "robot" (own property wins)

delete p.type;
console.log(p.type);   // "human" (back to the prototype value)
```

### Warning: arrays and objects on a prototype are shared

```js
function Team() {}
Team.prototype.members = [];

const t1 = new Team();
const t2 = new Team();

t1.members.push("Ravi");
console.log(t2.members);   // ["Ravi"]  (surprise!)
```

`t1` and `t2` use the **same array**. Keep arrays and objects inside the constructor (`this.members = []`).

---

## 8. Inheritance Using Prototypes

Inheritance means one object gets features from another.

### 8.1 Using `Object.create()`

```js
const animal = {
  eat() {
    console.log(this.name + " is eating");
  }
};

const dog = Object.create(animal);   // dog inherits from animal
dog.name = "Bruno";

dog.eat();   // "Bruno is eating"
```

### 8.2 Using constructor functions

```js
function Animal(name) {
  this.name = name;
}

Animal.prototype.eat = function () {
  console.log(this.name + " is eating");
};

function Dog(name, breed) {
  Animal.call(this, name);   // copy Animal's own properties
  this.breed = breed;
}

Dog.prototype = Object.create(Animal.prototype);   // link the chain
Dog.prototype.constructor = Dog;                   // fix the constructor

Dog.prototype.bark = function () {
  console.log(this.name + " says Woof");
};

const d = new Dog("Bruno", "Labrador");

d.eat();    // "Bruno is eating" (from Animal)
d.bark();   // "Bruno says Woof" (from Dog)
```

**Chain:**

```
d  ->  Dog.prototype  ->  Animal.prototype  ->  Object.prototype  ->  null
```

**Do not write** `Dog.prototype = Animal.prototype`. Both would become the same object, so adding a method to `Dog` would also add it to `Animal`.

---

## 9. Built-in Prototypes

Every built-in type has its own shared prototype.

| Value | Gets methods from |
|---|---|
| `[]` | `Array.prototype` |
| `"text"` | `String.prototype` |
| `42` | `Number.prototype` |
| `function () {}` | `Function.prototype` |
| `{}` | `Object.prototype` |

```js
"hello".toUpperCase();   // from String.prototype
[3, 1, 2].sort();        // from Array.prototype
```

This is why you can call `.map()`, `.toUpperCase()`, `.call()` without defining them.

**Do not add your own methods to built-in prototypes** (like `Array.prototype`). It can break other code and future JavaScript features.

---

## 10. Prototype and Classes

`class` is just a **cleaner way to write the same prototype system**.

```js
class User {
  constructor(name) {
    this.name = name;
  }

  greet() {                       // stored on User.prototype automatically
    console.log("Hi " + this.name);
  }
}

const u = new User("Ravi");

console.log(Object.hasOwn(User.prototype, "greet"));       // true
console.log(Object.getPrototypeOf(u) === User.prototype);  // true
```

| Feature | Constructor function | `class` |
|---|---|---|
| Methods go on | `Fn.prototype` (you write it) | `Class.prototype` (automatic) |
| Inheritance | `Object.create` + `call` | `extends` and `super` |
| Without `new` | Runs (usually a bug) | `TypeError` |
| Syntax | Longer | Cleaner |

---

## Quick Cheat Sheet

| Code | Meaning |
|---|---|
| `Fn.prototype` | Shared object for everything created by `new Fn()` |
| `obj.__proto__` | Link from the object to its prototype (old style) |
| `Object.getPrototypeOf(obj)` | Get the prototype (modern way) |
| `Object.create(proto)` | Create an object that inherits from `proto` |
| `obj instanceof Fn` | Is `Fn.prototype` in obj's chain? |
| `Object.hasOwn(obj, key)` | Is the property own? |
| `key in obj` | Own or inherited? |

---

## Practice Questions (Output Prediction)

```js
function Car() {}
Car.prototype.wheels = 4;

const c = new Car();
console.log(c.wheels);                    // 4
console.log(Object.hasOwn(c, "wheels"));  // false
```

```js
const arr = [];
console.log(Object.getPrototypeOf(arr) === Array.prototype);     // true
console.log(Object.getPrototypeOf(Array.prototype) === Object.prototype);  // true
console.log(Object.getPrototypeOf(Object.prototype));            // null
```

```js
const arrow = () => {};
console.log(arrow.prototype);   // undefined (arrow functions have no prototype)
```

---

## Common Mistakes

- Mixing up `prototype` (on functions) and `__proto__` (on objects).
- Writing methods inside the constructor, which creates a copy for every object.
- Putting arrays or objects on the prototype, so all instances share them.
- Writing `Dog.prototype = Animal.prototype` instead of `Object.create(Animal.prototype)`.
- Using an arrow function as a prototype method, which breaks `this`.
- Using `for...in` and forgetting that it also loops through inherited properties.
- Changing built-in prototypes like `Array.prototype`.

---

## Best Practices

- Keep shared methods on the prototype (or use `class`).
- Keep per-object data inside the constructor.
- Use `Object.getPrototypeOf()` instead of `__proto__`.
- Use `Object.hasOwn()` to check own properties.
- Use `class extends` for inheritance in modern code.

## Interview Line

> "Every JavaScript object has a hidden link to another object called its prototype. If a property is not found on the object, JavaScript looks it up through the prototype chain until it finds it or reaches `null`. Prototypes save memory because shared methods are stored once and used by all objects, and they make inheritance possible. `prototype` is a property on functions, and objects created with `new` get linked to it through `__proto__`. ES6 classes are just cleaner syntax over the same prototype system."


# What is a Constructor Function in JavaScript?

## Simple Definition
A **constructor function** is a normal function that is used with the `new` keyword to **create many similar objects**.

By convention, its name starts with a **capital letter** (`Person`, `User`, `Car`) so that other developers know it should be called with `new`.

## Real-Life Example
Think of a **cookie cutter**.

- The cutter (constructor function) is made once.
- Every time you press it into dough (`new`), you get a new cookie (object).
- All cookies have the same shape, but each can have different toppings (different values).

## First Example

```js
function Person(name, age) {
  this.name = name;
  this.age = age;
}

const p1 = new Person("Ravi", 25);
const p2 = new Person("Anu", 22);

console.log(p1);   // Person { name: "Ravi", age: 25 }
console.log(p2);   // Person { name: "Anu", age: 22 }
```

One function, many objects.

### Topics Covered

1. Why Do We Need Constructor Functions?
2. How to Create and Use One
3. What `new` Does (4 Steps)
4. `this` Inside a Constructor
5. Adding Methods (Inside vs Prototype)
6. Forgetting `new`
7. Return Values in a Constructor
8. `instanceof` and `constructor` Property
9. Built-in Constructors
10. Constructor Function vs Class vs Factory Function

---

## 1. Why Do We Need Constructor Functions?

### Problem: Creating similar objects by hand is repetitive

```js
const user1 = { name: "Ravi", age: 25, city: "Bengaluru" };
const user2 = { name: "Anu", age: 22, city: "Chennai" };
const user3 = { name: "Kiran", age: 28, city: "Delhi" };
// ...and so on for 100 users
```

If you want to add a method or change the structure, you must edit every object.

### Solution: Use a constructor function as a template

```js
function User(name, age, city) {
  this.name = name;
  this.age = age;
  this.city = city;
}

const user1 = new User("Ravi", 25, "Bengaluru");
const user2 = new User("Anu", 22, "Chennai");
```

| Problem | Solution |
|---|---|
| Repeating the same object structure | One template creates all objects |
| Hard to change structure later | Change it in one place |
| Objects have no common type | `instanceof` can check the type |
| Need shared methods | Use `Constructor.prototype` |

---

## 2. How to Create and Use One

**Rules:**

- Write a normal function (not an arrow function).
- Start the name with a capital letter.
- Use `this` to set properties.
- Call it with `new`.

```js
function Car(brand, color) {
  this.brand = brand;
  this.color = color;
}

const car1 = new Car("Toyota", "White");
const car2 = new Car("Honda", "Black");

console.log(car1.brand);   // "Toyota"
console.log(car2.color);   // "Black"
```

**Important:** arrow functions **cannot** be constructors.

```js
const Bike = (brand) => { this.brand = brand; };
new Bike("Hero");   // TypeError: Bike is not a constructor
```

---

## 3. What `new` Does (4 Steps)

```js
const p = new Person("Ravi", 25);
```

1. Creates a new empty object `{}`.
2. Links it to `Person.prototype`.
3. Runs `Person` with `this` pointing to the new object.
4. Returns the new object (automatically).

**Manual version (for understanding):**

```js
function myNew(Constructor, ...args) {
  const obj = Object.create(Constructor.prototype);   // steps 1 and 2
  const result = Constructor.apply(obj, args);        // step 3
  return result instanceof Object ? result : obj;     // step 4
}

const p = myNew(Person, "Ravi", 25);
console.log(p.name);   // "Ravi"
```

---

## 4. `this` Inside a Constructor

Inside a constructor, `this` is the **new object being created**.

```js
function Person(name) {
  this.name = name;
  console.log(this);   // Person {} (the new empty object)
}

const p = new Person("Ravi");
```

Each `new` call creates a **separate** object, so `p1` and `p2` do not affect each other.

```js
const p1 = new Person("Ravi");
const p2 = new Person("Anu");

p1.name = "Changed";
console.log(p2.name);   // "Anu" (unchanged)
```

---

## 5. Adding Methods

### Way 1: Inside the constructor (not recommended)

```js
function User(name) {
  this.name = name;
  this.greet = function () {
    console.log("Hi " + this.name);
  };
}

const u1 = new User("Ravi");
const u2 = new User("Anu");

console.log(u1.greet === u2.greet);   // false (separate copy for each object)
```

Every object gets its **own copy** of `greet`. This wastes memory.

### Way 2: On the prototype (recommended)

```js
function User(name) {
  this.name = name;
}

User.prototype.greet = function () {
  console.log("Hi " + this.name);
};

const u1 = new User("Ravi");
const u2 = new User("Anu");

u1.greet();                           // "Hi Ravi"
console.log(u1.greet === u2.greet);   // true (one shared copy)
```

**Easy rule:**
- Data that is **different** for each object goes inside the constructor.
- Methods that are **same** for all objects go on the prototype.

---

## 6. Forgetting `new`

If you call a constructor without `new`, no new object is created and `this` is wrong.

```js
function Person(name) {
  this.name = name;
}

const p = Person("Ravi");   // forgot new

console.log(p);             // undefined
console.log(window.name);   // "Ravi" (leaked to the global object in sloppy mode)
```

In strict mode, `this` is `undefined`, so you get a `TypeError`.

**Safety check using `new.target`:**

```js
function Person(name) {
  if (!new.target) {
    return new Person(name);   // or throw an error
  }
  this.name = name;
}

console.log(Person("Ravi").name);   // "Ravi" (works even without new)
```

---

## 7. Return Values in a Constructor

| What the constructor returns | Result of `new` |
|---|---|
| Nothing | The new object (`this`) |
| A primitive (number, string, and so on) | The new object (primitive is ignored) |
| An object | That returned object (replaces `this`) |

```js
function A() {
  this.x = 1;
  return 100;          // ignored
}
console.log(new A());  // A { x: 1 }

function B() {
  this.x = 1;
  return { y: 2 };     // replaces the new object
}
console.log(new B());  // { y: 2 }
```

---

## 8. `instanceof` and the `constructor` Property

```js
function Person(name) {
  this.name = name;
}

const p = new Person("Ravi");

console.log(p instanceof Person);        // true
console.log(p.constructor === Person);   // true
console.log(p instanceof Object);        // true
```

- `instanceof` checks if `Person.prototype` is in the object's prototype chain.
- `constructor` points back to the function that created the object.

---

## 9. Built-in Constructors

JavaScript already has constructors for its own types.

| Constructor | Creates |
|---|---|
| `Object()` | Object |
| `Array()` | Array |
| `Date()` | Date |
| `Map()` / `Set()` | Map / Set |
| `Promise()` | Promise |
| `Error()` | Error |
| `RegExp()` | Regular expression |

```js
const now = new Date();
const set = new Set([1, 2, 2, 3]);
const arr = new Array(3);   // [empty × 3]
```

**Avoid** `new String()`, `new Number()`, `new Boolean()`. They create objects, not primitives.

```js
console.log(typeof "hi");               // "string"
console.log(typeof new String("hi"));   // "object"
```

---

## 10. Constructor Function vs Class vs Factory Function

```js
// Constructor function
function User(name) {
  this.name = name;
}
User.prototype.greet = function () {
  console.log("Hi " + this.name);
};

// Class (same system, cleaner syntax)
class UserClass {
  constructor(name) {
    this.name = name;
  }
  greet() {
    console.log("Hi " + this.name);
  }
}

// Factory function (no new, no this)
function createUser(name) {
  return {
    name,
    greet() {
      console.log("Hi " + name);
    }
  };
}
```

| Feature | Constructor function | Class | Factory function |
|---|---|---|---|
| Called with | `new` | `new` | Normal call |
| Uses `this` | Yes | Yes | Not required |
| Shared methods | Manual (`prototype`) | Automatic | Copied per object |
| Without `new` | Runs (bug) | `TypeError` | Works |
| Inheritance | `Object.create` + `call` | `extends` | Composition |
| Syntax | Older | Modern | Simple |

---

## Practice Questions (Output Prediction)

```js
function Dog(name) {
  this.name = name;
}

const d = new Dog("Bruno");
console.log(d.name);              // "Bruno"
console.log(d instanceof Dog);    // true
console.log(typeof Dog);          // "function"
console.log(typeof d);            // "object"
```

```js
function Test() {
  this.a = 1;
  return { b: 2 };
}

console.log(new Test().a);   // undefined
console.log(new Test().b);   // 2
```

```js
function Test() {
  this.a = 1;
  return 5;
}

console.log(new Test().a);   // 1
```

---

## Common Mistakes

- Forgetting `new` when calling a constructor.
- Using an arrow function as a constructor.
- Defining methods inside the constructor, creating a copy for every object.
- Putting arrays or objects on the prototype, so all instances share them.
- Returning an object from a constructor by accident, which replaces `this`.
- Using lowercase names, which makes it unclear that `new` is needed.
- Using `new String()` or `new Number()` instead of primitives.

---

## Best Practices

- Start constructor names with a capital letter.
- Always call them with `new`.
- Put shared methods on the prototype.
- Keep per-object data inside the constructor.
- Prefer `class` in modern code (it is the same system with cleaner syntax).
- Use `new.target` if you want to guard against a missing `new`.

## Interview Line

> "A constructor function is a normal function, usually named with a capital letter, that is called with `new` to create objects with the same structure. When called with `new`, JavaScript creates an empty object, links it to the function's `prototype`, runs the function with `this` set to that object, and returns it. Per-object data goes inside the constructor, and shared methods go on the prototype to save memory. Arrow functions cannot be constructors, and ES6 classes are cleaner syntax over the same mechanism."


# What is a Class in JavaScript?

## Simple Definition
A **class** is a **template (blueprint)** used to create many objects that have the same properties and methods.

The `class` keyword was introduced in **ES6 (ECMAScript 2015)**. It is **not a new system**. It is a cleaner way to write constructor functions and prototypes (called **syntactic sugar**).

## Real-Life Example
Think of a **house plan** drawn by an architect.

- The plan (class) is created once.
- From one plan you can build many houses (objects).
- Every house has the same structure, but each can have a different color or owner (different values).

## First Example

```js
class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }

  greet() {
    console.log("Hi, I am " + this.name);
  }
}

const p1 = new Person("Ravi", 25);
const p2 = new Person("Anu", 22);

p1.greet();   // "Hi, I am Ravi"
p2.greet();   // "Hi, I am Anu"
```

### Topics Covered

1. What is a Class
2. Class Syntax
3. Constructor Method
4. Properties in a Class
5. Methods in a Class
6. Advantages of Class
7. When Was Class Introduced
8. Class vs Constructor Function
9. Class Rules to Remember

---

## 1. Why Do We Need Classes?

Before ES6, we wrote constructor functions and added methods to the prototype by hand.

```js
// Old way
function Person(name, age) {
  this.name = name;
  this.age = age;
}

Person.prototype.greet = function () {
  console.log("Hi, I am " + this.name);
};
```

```js
// New way (class)
class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }

  greet() {
    console.log("Hi, I am " + this.name);
  }
}
```

Both do the same work. The class version keeps everything **in one place** and is easier to read.

---

## 2. Class Syntax

```js
class ClassName {
  constructor(parameters) {
    // set properties here
  }

  methodName() {
    // method code
  }
}

const obj = new ClassName(values);
```

**Rules:**

- Class name starts with a **capital letter** (convention).
- Use the `new` keyword to create an object.
- No commas between members (methods) inside a class.
- No `function` keyword for methods.

```js
class Wrong {
  a() {},    // SyntaxError: no commas allowed
  b() {}
}
```

**Class expression (also possible):**

```js
const Car = class {
  constructor(brand) {
    this.brand = brand;
  }
};

const c = new Car("Toyota");
```

---

## 3. Constructor Method

### Definition
The `constructor` is a **special method** that runs **automatically** when you create an object using `new`. It is used to **set up the initial values (properties)** of the object.

```js
class Car {
  constructor(brand, color) {
    this.brand = brand;    // runs once per new object
    this.color = color;
    console.log("Car created");
  }
}

const c1 = new Car("Toyota", "White");   // "Car created"
const c2 = new Car("Honda", "Black");    // "Car created"
```

### Rules of the constructor

- The name must be exactly `constructor`.
- A class can have **only one** constructor. More than one gives a `SyntaxError`.
- It is **optional**. If you do not write one, JavaScript adds an empty one.
- It is called automatically by `new`. You cannot call it by hand.
- It returns the new object automatically (no `return` needed).
- `this` inside it is the **new object**.

```js
class Empty {}                 // allowed, has a default constructor
const e = new Empty();
```

### Constructor with default values

```js
class User {
  constructor(name = "Guest", role = "viewer") {
    this.name = name;
    this.role = role;
  }
}

console.log(new User());                  // User { name: "Guest", role: "viewer" }
console.log(new User("Ravi", "admin"));   // User { name: "Ravi", role: "admin" }
```

### Constructor with validation

```js
class Account {
  constructor(balance) {
    if (balance < 0) {
      throw new Error("Balance cannot be negative");
    }
    this.balance = balance;
  }
}

new Account(500);    // works
new Account(-10);    // Error: Balance cannot be negative
```

---

## 4. Properties in a Class

A **property** stores data of an object. There are three common ways to define them.

### 4.1 Inside the constructor (classic way)

```js
class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }
}

const p = new Person("Ravi", 25);
console.log(p.name);   // "Ravi"
```

### 4.2 Class fields (modern way, ES2022)

Write the property directly inside the class body, outside the constructor.

```js
class Person {
  species = "Human";        // same default value for every object
  isActive = true;

  constructor(name) {
    this.name = name;       // value passed by the user
  }
}

const p = new Person("Ravi");
console.log(p.species);     // "Human"
console.log(p.name);        // "Ravi"
```

### 4.3 Private fields (using `#`)

A name starting with `#` can be used **only inside the class**.

```js
class BankAccount {
  #balance = 0;             // private

  deposit(amount) {
    this.#balance += amount;
  }

  getBalance() {
    return this.#balance;
  }
}

const acc = new BankAccount();
acc.deposit(500);

console.log(acc.getBalance());   // 500
console.log(acc.#balance);       // SyntaxError (cannot access from outside)
```

### 4.4 Static properties

Belong to the **class itself**, not to the objects.

```js
class Company {
  static name = "ABC Tech";
}

console.log(Company.name);        // "ABC Tech"
console.log(new Company().name);  // undefined
```

| Type | Syntax | Belongs to | Access |
|---|---|---|---|
| Instance property | `this.name = ...` | Each object | `obj.name` |
| Class field | `name = ...` | Each object | `obj.name` |
| Private field | `#name = ...` | Each object | Only inside the class |
| Static property | `static name = ...` | The class | `ClassName.name` |

---

## 5. Methods in a Class

A **method** is a function inside a class that defines what an object can **do**.

### 5.1 Instance methods

Written inside the class without the `function` keyword. They are stored once on `Class.prototype` and **shared** by all objects.

```js
class Calculator {
  add(a, b) {
    return a + b;
  }

  multiply(a, b) {
    return a * b;
  }
}

const calc = new Calculator();
console.log(calc.add(2, 3));        // 5
console.log(calc.multiply(2, 3));   // 6
```

### 5.2 Methods using `this`

`this` gives access to the object's own properties.

```js
class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }

  introduce() {
    return `${this.name} is ${this.age} years old`;
  }

  birthday() {
    this.age++;
  }
}

const p = new Person("Ravi", 25);
p.birthday();
console.log(p.introduce());   // "Ravi is 26 years old"
```

### 5.3 Static methods

Called on the **class**, not on objects. Used for helper or utility functions.

```js
class MathHelper {
  static square(n) {
    return n * n;
  }
}

console.log(MathHelper.square(5));    // 25
// new MathHelper().square(5);        // TypeError
```

### 5.4 Getters and setters

Let you read or write a value like a property, but with extra logic.

```js
class Person {
  constructor(first, last) {
    this.first = first;
    this.last = last;
  }

  get fullName() {
    return this.first + " " + this.last;
  }

  set fullName(value) {
    [this.first, this.last] = value.split(" ");
  }
}

const p = new Person("Ravi", "Kumar");
console.log(p.fullName);     // "Ravi Kumar"  (no parentheses)

p.fullName = "Anu Sharma";
console.log(p.first);        // "Anu"
```

### 5.5 Private methods

```js
class User {
  #hash(password) {
    return "hashed_" + password;
  }

  save(password) {
    console.log(this.#hash(password));
  }
}

new User().save("1234");   // "hashed_1234"
```

### 5.6 Methods calling other methods

```js
class Counter {
  count = 0;

  increment() {
    this.count++;
    this.show();          // use this. to call another method
  }

  show() {
    console.log(this.count);
  }
}

const c = new Counter();
c.increment();   // 1
c.increment();   // 2
```

| Method type | Syntax | Called on | Use for |
|---|---|---|---|
| Instance method | `name() {}` | Object | Behavior of each object |
| Static method | `static name() {}` | Class | Utility or helper functions |
| Getter / setter | `get x() {}` / `set x(v) {}` | Object | Property with extra logic |
| Private method | `#name() {}` | Inside the class only | Hidden internal logic |

---

## 6. Advantages of the `class` Keyword

| Advantage | Explanation |
|---|---|
| **Cleaner syntax** | Everything is in one block, no manual `prototype` code. |
| **Easy to read** | Looks like classes in Java, C#, and Python. Easy for developers from other languages. |
| **Methods shared automatically** | Methods go on the prototype, which saves memory. |
| **Easy inheritance** | `extends` and `super` replace long `Object.create` code. |
| **Safer** | Calling a class without `new` throws a `TypeError`. |
| **Strict mode by default** | Class code always runs in strict mode, so fewer silent bugs. |
| **Built-in privacy** | Private fields and methods using `#`. |
| **Static members** | Easy utility methods and shared data with `static`. |
| **Getters and setters** | Control how properties are read and written. |
| **Industry standard** | Used in React class components, Node.js, Angular, and TypeScript. |

---

## 7. When Was `class` Introduced?

| Year | Version | What was added |
|---|---|---|
| 2015 | **ES6 (ES2015)** | `class`, `constructor`, `extends`, `super`, `static`, getters and setters |
| 2022 | **ES2022** | Class fields, private fields and methods (`#`), static blocks |

Before 2015, JavaScript had **no `class` keyword**. Developers used constructor functions and prototypes.

---

## 8. Class vs Constructor Function

| Feature | Constructor function | `class` |
|---|---|---|
| Introduced | Always existed | ES6 (2015) |
| Methods go on | `Fn.prototype` (written by you) | `Class.prototype` (automatic) |
| Called without `new` | Runs (usually a bug) | `TypeError` |
| Hoisting | Function is hoisted | Not usable before declaration (TDZ) |
| Strict mode | Optional | Always |
| Inheritance | `Object.create` + `call` | `extends` + `super` |
| Methods enumerable | Yes (when added to prototype) | No |
| Private members | Not supported | `#private` |
| Under the hood | Prototype | Same prototype system |

```js
class User {}

console.log(typeof User);   // "function" (a class is a special function)
User();                     // TypeError: Class constructor User cannot be invoked without 'new'
```

---

## 9. Class Rules to Remember

**1. Classes are not hoisted like functions.**

```js
const p = new Person();   // ReferenceError (TDZ)

class Person {}
```

**2. Class body is always in strict mode.**

**3. A class must be called with `new`.**

**4. Only one `constructor` per class.**

**5. Methods are not separated by commas.**

**6. Methods are shared (stored on the prototype).**

```js
class Person {
  greet() {}
}

const a = new Person();
const b = new Person();

console.log(a.greet === b.greet);   // true (one shared copy)
```

**7. Methods lose `this` when passed as callbacks.**

```js
class User {
  constructor(name) {
    this.name = name;
  }
  show() {
    console.log(this.name);
  }
}

const u = new User("Ravi");
const fn = u.show;
fn();   // TypeError (this is undefined)
```

Fix: use an arrow function field or `bind`.

```js
class User {
  name = "Ravi";

  show = () => {
    console.log(this.name);   // this is always the object
  };
}
```

---

## Practice Questions (Output Prediction)

```js
class Dog {
  constructor(name) {
    this.name = name;
  }
  bark() {
    return this.name + " says Woof";
  }
}

const d = new Dog("Bruno");
console.log(d.bark());           // "Bruno says Woof"
console.log(typeof Dog);         // "function"
console.log(d instanceof Dog);   // true
```

```js
class A {
  x = 10;
  static y = 20;
}

console.log(new A().x);   // 10
console.log(new A().y);   // undefined
console.log(A.y);         // 20
```

```js
class B {}
console.log(Object.keys(B.prototype));   // [] (class methods are not enumerable)
```

---

## Common Mistakes

- Forgetting `new` when creating an object.
- Adding commas between methods.
- Writing two `constructor` methods.
- Forgetting `this.` when using properties or calling other methods.
- Using the class before it is declared.
- Passing a method as a callback and losing `this`.
- Trying to access a `#private` field from outside the class.
- Calling a static method on an object instead of the class.

---

## Best Practices

- Name classes with a capital letter.
- Set the initial values in the `constructor`.
- Use class fields for default values.
- Use `#private` for data that should not be changed from outside.
- Use `static` for helper methods that do not need object data.
- Use getters and setters when you need validation.
- Use arrow function fields when a method is used as a callback.

## Interview Line

> "A class is a blueprint for creating objects, introduced in ES6 (2015) as cleaner syntax over constructor functions and prototypes. The `constructor` is a special method that runs automatically with `new` and sets the initial properties. Properties can be defined in the constructor or as class fields, and methods are written inside the class body and stored once on the prototype so all objects share them. Classes must be called with `new`, always run in strict mode, and support `static`, private `#` members, and getters and setters."



# What is OOP (Object-Oriented Programming)?

## Simple Definition
**OOP** is a way of writing programs by organizing code into **objects**. Each object keeps its **data (properties)** and the **actions on that data (methods)** together in one place.

Instead of many separate variables and functions, you create objects that represent real-world things such as a `User`, `Car`, or `BankAccount`.

## Real-Life Example
Think of a **car**.

- It has **data**: brand, color, speed, fuel level (properties).
- It has **actions**: start, accelerate, brake (methods).
- You drive it using the steering wheel and pedals. You do not need to know how the engine works inside.

OOP models code in the same way. Data and actions live together inside one object.

## First Example

```js
class Car {
  constructor(brand) {
    this.brand = brand;
    this.speed = 0;
  }

  accelerate() {
    this.speed += 10;
  }

  show() {
    console.log(`${this.brand} is running at ${this.speed} km/h`);
  }
}

const car = new Car("Toyota");
car.accelerate();
car.show();   // "Toyota is running at 10 km/h"
```

### Topics Covered

1. What is OOP
2. Why Do We Need OOP (the problem)
3. What Problems OOP Solved
4. Core Concepts: Class and Object
5. The 4 Pillars of OOP
6. Procedural vs OOP
7. Advantages of OOP
8. Disadvantages of OOP
9. OOP in JavaScript

---

## 1. Why Do We Need OOP?

### The problem: code without structure becomes messy

In small programs, loose variables and functions are fine. In large programs they quickly become hard to manage.

```js
// Procedural style: data and functions are separate
let user1Name = "Ravi";
let user1Balance = 1000;

let user2Name = "Anu";
let user2Balance = 500;

function deposit(balance, amount) {
  return balance + amount;
}

user1Balance = deposit(user1Balance, 200);
user2Balance = deposit(user2Balance, 100);
```

Problems:

- For 1000 users you need 2000 variables.
- Any function can change any variable, even by mistake.
- The functions are not clearly connected to the data they belong to.
- Changing one part can break another part.
- Hard to reuse and hard to understand.

### The solution: group data and behavior into objects

```js
class Account {
  constructor(name, balance) {
    this.name = name;
    this.balance = balance;
  }

  deposit(amount) {
    this.balance += amount;
  }
}

const user1 = new Account("Ravi", 1000);
const user2 = new Account("Anu", 500);

user1.deposit(200);
user2.deposit(100);
```

Now each account carries its own data and its own actions. Adding 1000 users only needs 1000 `new` calls.

---

## 2. What Problems OOP Solved

| Problem | How OOP solves it |
|---|---|
| Code is scattered and unorganized | Group related data and functions in one object |
| Same code repeated again and again | Reuse through classes and inheritance |
| Data can be changed by any part of the program | Hide data inside objects (encapsulation) |
| Hard to understand large programs | Model real-world things with objects |
| Changing one thing breaks others | Each object manages itself, so changes stay local |
| Hard to extend with new features | Add new classes without rewriting old ones |
| Complex details overwhelm the user of the code | Show only what is needed (abstraction) |
| Different types need the same action in different ways | One method name, many behaviors (polymorphism) |

---

## 3. Core Concepts: Class and Object

| Term | Meaning | Example |
|---|---|---|
| **Class** | Blueprint or template | `class Car {}` |
| **Object** | A real item created from the class (also called an instance) | `const c = new Car()` |
| **Property** | Data stored in the object | `brand`, `speed` |
| **Method** | Function inside the object | `accelerate()` |
| **Constructor** | Special method that sets the initial data | `constructor(brand) {}` |

```js
class Student {
  constructor(name, marks) {
    this.name = name;      // property
    this.marks = marks;
  }

  isPass() {               // method
    return this.marks >= 35;
  }
}

const s1 = new Student("Ravi", 80);   // object
const s2 = new Student("Anu", 30);    // another object

console.log(s1.isPass());   // true
console.log(s2.isPass());   // false
```

---

## 4. The 4 Pillars of OOP

OOP is built on four main ideas.

| Pillar | One-line meaning | Real-life example |
|---|---|---|
| **Encapsulation** | Keep data and methods together, and protect the data | A medicine capsule hides what is inside |
| **Abstraction** | Show only what is needed, hide the complex details | Pressing a button on a TV remote |
| **Inheritance** | A child class reuses the features of a parent class | A child inherits features from parents |
| **Polymorphism** | Same method name, different behavior | `speak()` for a dog and a cat |

### 4.1 Encapsulation (preview)

Bundle data with the methods that use it, and control access to that data.

```js
class Account {
  #balance = 0;              // private, hidden from outside

  deposit(amount) {
    this.#balance += amount;
  }

  getBalance() {
    return this.#balance;
  }
}
```

### 4.2 Abstraction (preview)

Hide complex steps behind a simple method.

```js
class CoffeeMachine {
  makeCoffee() {
    this.#boilWater();
    this.#addCoffee();
    console.log("Coffee ready");
  }

  #boilWater() {}
  #addCoffee() {}
}

new CoffeeMachine().makeCoffee();   // the user just presses one button
```

### 4.3 Inheritance (preview)

A child class gets the properties and methods of a parent class.

```js
class Animal {
  eat() {
    console.log("Eating");
  }
}

class Dog extends Animal {
  bark() {
    console.log("Woof");
  }
}

const d = new Dog();
d.eat();    // inherited from Animal
d.bark();
```

### 4.4 Polymorphism (preview)

Different classes use the same method name with different behavior.

```js
class Dog {
  speak() { console.log("Woof"); }
}

class Cat {
  speak() { console.log("Meow"); }
}

[new Dog(), new Cat()].forEach(pet => pet.speak());   // Woof, Meow
```

Each pillar has its own detailed section next.

---

## 5. Procedural vs OOP

| Feature | Procedural | OOP |
|---|---|---|
| Main building block | Functions | Objects and classes |
| Data and functions | Separate | Together inside objects |
| Data safety | Low (data is usually open) | High (data can be hidden) |
| Code reuse | Copy functions or call them | Inheritance and composition |
| Best for | Small scripts and simple tasks | Large and growing applications |
| Real-world modeling | Hard | Natural |
| Example languages | C, early Pascal | Java, C#, Python, JavaScript |

---

## 6. Advantages of OOP

| Advantage | Explanation |
|---|---|
| **Organized code** | Related data and logic are in one place |
| **Reusability** | Write once, reuse with inheritance |
| **Security** | Private data cannot be changed from outside by mistake |
| **Easy maintenance** | Fix or update one class without touching the rest |
| **Scalability** | Add new features by adding new classes |
| **Real-world modeling** | Code looks like the problem it solves |
| **Team work** | Different people can work on different classes |
| **Easy debugging** | Problems are limited to specific objects |

---

## 7. Disadvantages of OOP

- Takes more time to learn and plan.
- Can be too much for very small programs.
- More code and more files than simple functions.
- Deep inheritance chains can become confusing.
- Objects use more memory than plain functions and data.

---

## 8. OOP in JavaScript

JavaScript supports OOP in a special way.

| Point | Detail |
|---|---|
| Based on | **Prototypes**, not classical classes |
| `class` keyword | Added in ES6 (2015) as cleaner syntax over prototypes |
| Objects | Can be created without classes (`{}`, `Object.create`) |
| Inheritance | Through the prototype chain (`extends` uses it internally) |
| Privacy | `#private` fields (ES2022) |
| Style | Multi-paradigm: supports OOP, functional, and procedural styles |

```js
// Three ways to create objects in JavaScript
const obj = { name: "Ravi" };                // object literal

function Person(name) { this.name = name; }  // constructor function
const p = new Person("Ravi");

class User { constructor(name) { this.name = name; } }  // class
const u = new User("Ravi");
```

---

## Where OOP Is Used in Real Projects

- Banking and payment systems (`Account`, `Transaction`)
- E-commerce (`Product`, `Cart`, `Order`)
- Games (`Player`, `Enemy`, `Weapon`)
- UI frameworks (React class components, Angular components)
- Backend services (`UserService`, `Database`)

---

## Practice Questions (Output Prediction)

```js
class Counter {
  count = 0;

  increment() {
    this.count++;
    return this;
  }
}

const c = new Counter();
c.increment().increment();
console.log(c.count);   // 2
```

```js
class A {
  hello() { return "A"; }
}

class B extends A {}

console.log(new B().hello());   // "A" (inherited)
```

---

## Common Mistakes

- Thinking OOP means only using the `class` keyword.
- Making a class for everything, even simple tasks.
- Making classes too big, with many unrelated jobs.
- Leaving all data public instead of hiding it.
- Building very deep inheritance chains.
- Confusing a class (blueprint) with an object (real item).

---

## Best Practices

- Give each class **one clear responsibility**.
- Name classes with nouns (`User`, `Order`) and methods with verbs (`save`, `calculate`).
- Keep data private unless it must be shared.
- Prefer small, simple classes.
- Use inheritance only for a true "is-a" relationship (`Dog` is an `Animal`).

## Interview Line

> "OOP, or Object-Oriented Programming, is a style of programming that organizes code into objects that combine data and the methods that work on that data. It solves the problems of scattered code, repetition, unprotected data, and hard-to-maintain large programs. It is built on four pillars: encapsulation, abstraction, inheritance, and polymorphism. In JavaScript, OOP is built on prototypes, and the `class` keyword introduced in ES6 gives a cleaner syntax for it."