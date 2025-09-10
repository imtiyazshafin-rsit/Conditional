📌 Contents

Conditional Statements

if Statement

if...else Statement

else if Statement

Logical Operators (&&, ||, !)

Advanced Conditionals

Truthy and Falsy Values

Ternary Operator

switch Statement

Falling Through in Switch

🔹 1. Conditional Statements

Conditionals are used to make decisions in programs. They allow code to run only when certain conditions are met.

🔹 2. if Statement

Executes a block of code only if the condition is true.

if (x > 10) {
  console.log("x is greater than 10");
}

🔹 3. if...else Statement

Adds an alternative block if the condition is false.

if (x > 10) {
  console.log("Greater");
} else {
  console.log("Not greater");
}

🔹 4. else if Statement

Checks multiple conditions one after another.

if (x > 10) {
  console.log("Greater");
} else if (x === 10) {
  console.log("Equal");
} else {
  console.log("Smaller");
}

🔹 5. Logical Operators

&& → AND (both true)

|| → OR (at least one true)

! → NOT (negates)

if (age > 18 && hasID) console.log("Allowed");
if (isStudent || isMember) console.log("Discount");
if (!isBanned) console.log("Welcome");

🔹 6. Advanced Conditionals

Combining complex logic:

if ((age > 18 && hasID) || isVIP) {
  console.log("Access granted");
}

🔹 7. Truthy & Falsy

Falsy values → 0, "", null, undefined, NaN, false

Truthy values → Everything else ("hello", 1, [], {})

if ("") console.log("Falsy");    // won’t run
if ("Hello") console.log("True"); // runs

🔹 8. Ternary Operator

Shortcut for simple if...else.

let result = age > 18 ? "Adult" : "Minor";

🔹 9. switch Statement

Alternative to many else if.

switch (day) {
  case "Mon": console.log("Start"); break;
  case "Fri": console.log("Weekend soon"); break;
  default: console.log("Normal day");
}

🔹 10. Falling Through in Switch

If no break is used, execution continues to the next case.

switch (x) {
  case 1:
  case 2:
    console.log("One or Two");
    break;
}

📖 Summary

if, else if, else → basic decisions

Logical operators → combine conditions

Truthy & Falsy → hidden behavior in JS

Ternary → short syntax

switch + falling through → cleaner alternatives
