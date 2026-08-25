Welcome to the JavascriptProject wiki!
The primary difference is that var is function-scoped, meaning it is available throughout the entire function it is declared in, while let is block-scoped, meaning it is only available inside the immediate curly braces {} surrounding it.
## 1. Scope (Where the variable exists)

```
if (true) {
    var varVariable = "I am var";
    let letVariable = "I am let";
}

console.log(varVariable); // Logs: "I am var"
console.log(letVariable); // Throws ReferenceError: letVariable is not defined
```

## 2. Redeclaration (Creating the same variable twice)

```
var user = "Alice";
var user = "Bob"; // Perfectly fine, overwrites "Alice"

let age = 25;
let age = 30; // SyntaxError: Identifier 'age' has already been declared

```

##3. Hoisting & The Temporal Dead Zone

```
console.log(a); // Logs: undefined
var a = 10;

console.log(b); // Throws ReferenceError: Cannot access 'b' before initialization
let b = 20;

```
In modern JavaScript (ES6+), avoid using var entirely. Use const by default for variables that shouldn't change, and resort to let only when you know a variable's value needs to be reassigned later (like counters in a loop)


## [Data structures and types]
# JavaScript Reference Guide: Variables & Data Types

## 📌 Part 1: var vs let vs const

### Quick Comparison
* **Scope:** `var` is function/global scoped. `let` and `const` are block `{}` scoped.
* **Redeclaration:** `var` allows it. `let` and `const` throw a SyntaxError.
* **Hoisting:** `var` initializes as `undefined`. `let` and `const` stay uninitialized (Temporal Dead Zone).
* **Global Property:** `var` creates a property on `window`. `let` and `const` do not.

### Best Practice
* Use `const` by default.
* Use `let` if reassignment is needed.
* Avoid `var` completely.

---

## 📌 Part 2: JavaScript Data Types

### 🟢 Primitives (Immutable)
* **Boolean:** Logical `true` / `false`
* **null:** Intentional empty value
* **undefined:** Unassigned variable default
* **Number:** Integers and decimals (`42`, `3.14`)
* **BigInt:** Large integers with `n` suffix (`9007199254740992n`)
* **String:** Textual data (`"Howdy"`)
* **Symbol:** Unique, immutable identifiers

### 🔵 Complex (Mutable)
* **Object:** Key-value pairs, arrays, and functions

### ⚠️ Quick Rules
* **Case:** Use lowercase `null` (`Null` or `NULL` are invalid syntax).
* **Bug:** `typeof null` outputs `"object"` due to a legacy design flaw.
* **State:** Primitives are immutable; objects are mutable.

In expressions involving numeric and string values with the + operator, JavaScript converts numeric values to strings. For example, consider the following statements:
```
x = "The answer is " + 42; // "The answer is 42"
y = 42 + " is the answer"; // "42 is the answer"
z = "37" + 7; // "377"
```

With all other operators, JavaScript does not convert numeric values to strings. For example:
```
"37" - 7; // 30
"37" * 7; // 259
```
[Converting strings to numbers](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types#converting_strings_to_numbers)
In the case that a value representing a number is in memory as a string, there are methods for conversion.

[parseInt()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/parseInt)
[parseFloat()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/parseFloat)
[Number()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)

### Arrays:
const coffees = ["French Roast", "Colombian", "Kona"];

```
if (condition) {
  // Statements for when condition is true
  // …
} else {
  // Statements for when condition is false
  // …
}
```

```
switch (expression) {
  case label1:
    statements1;
    break;
  case label2:
    statements2;
    break;
  // …
  default:
    statementsDefault;
}
```

## [Exception handling statements]
You can throw exceptions using the throw statement and handle them using the try...catch statements.

[throw statement
[try...catch statement]
Use the throw statement to throw an exception. A throw statement specifies the value to be thrown:

throw "Error2"; // String type
throw 42; // Number type
throw true; // Boolean type
throw {
  toString() {
    return "I'm an object!";
  },
};

```
openMyFile();
try {
  writeMyFile(theData); // This may throw an error
} catch (e) {
  handleError(e); // If an error occurred, handle it
} finally {
  closeMyFile(); // Always close the resource
}
```

## Loops

```
for (let step = 0; step < 5; step++) {
  // Runs 5 times, with values of step 0 through 4.
  console.log("Walking east one step");
}
let i = 0;
do {
  i += 1;
  console.log(i);
} while (i < 5);

let n = 0;
let x = 0;
while (n < 3) {
  n++;
  x += n;
}

let x = 0;
let z = 0;
labelCancelLoops: while (true) {
  console.log("Outer loops:", x);
  x += 1;
  z = 1;
  while (true) {
    console.log("Inner loops:", z);
    z += 1;
    if (z === 10 && x === 10) {
      break labelCancelLoops;
    } else if (z === 10) {
      break;
    }
  }
}

```

## for in, for of

```
const arr = [3, 5, 7];
arr.foo = "hello";

for (const i in arr) {
  console.log(i);
}
// "0" "1" "2" "foo"

for (const i of arr) {
  console.log(i);
}
// Logs: 3 5 7
```