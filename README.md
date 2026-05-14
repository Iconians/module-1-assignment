# Module 1 Assignment

Build and submit the following project.

---

## Simple Calculator (Terminal)

Build a simple calculator that runs in Node.js using `readline`.

Your program should:

- ask the user for two numbers
- calculate a result
- display the result in the terminal

This assignment practices:

- variables
- numbers
- strings
- terminal input with `readline`
- JavaScript execution with Node.js

---

## Project Requirements

Your calculator must:

- Use `readline` for user input
- Ask the user for:
  - first number
  - second number
- Perform at least ONE operation:
  - addition
  - subtraction
  - multiplication
  - division
- Display the result using `console.log()`

---

## Example

```txt
Enter first number: 5
Enter second number: 10

Result: 15
```

---

## Example Starter Structure

```javascript
const readline = require('readline');

const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});
```

You should continue the program from there.

---

## Allowed Concepts

Only use concepts from Module 1:

- variables
- strings
- numbers
- `Number()`
- `console.log()`
- `readline`
- basic arithmetic

You are NOT required to use:

- loops
- conditionals
- functions
- arrays
- DOM manipulation
- browser tools

---

## File Requirements

Submit:

```txt
repo link
```

Your project should run with:

```bash
node calculator.js
```

---

## Grading Criteria

| Criterion | Weight |
|---|---|
| Correct math result | 40% |
| Proper use of `readline` and variables | 30% |
| Program runs correctly | 20% |
| Code readability | 10% |

---

## Submission

Submit your `calculator.js` file.

Your calculator should:

- run without errors
- correctly calculate the result
- follow the assignment requirements above
