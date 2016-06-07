## Block Statement

A block statement is used to group statements. The block is delimited by a pair of curly brackets:

```js
{
   statement_1;
   statement_2;
   .
   .
   .
   statement_n;
}
```
**Example**
Block statements are commonly used with control flow statements (e.g. `if`, `for`,`while`).

```js
while (x < 10){
   x++;
}
```
Here, `{ x++; }` is the block statement.

**Important**: JavaScript does not have block scope. Variables introduced within a block are scoped to the containing function or script, and the effects of setting them persist beyond the block itself. In other words, block statements do not introduce a scope. Although "standalone" blocks are valid syntax, you do not want to use standalone blocks in JavaScript, because they don't do what you think they do, if you think they do anything like such blocks in C or Java. For example:
```js
var x = 1;
{
   var x = 2;
}
alert(x); // outputs 2
```
This outputs 2 because the `var x` statement within the block is in the same scope as the `var x` statement before the block. In C or Java, the equivalent code would have outputted 1.

## Conditional Statements

A conditional statement is a set of commands that executes if a specified condition is true. JavaScript supports two conditional statements: `if...else` and `switch`.

### if...else Statement
Use the `if` statement to execute a statement if a logical condition is true. Use the optional `else` clause to execute a statement if the condition is false. An `if` statement looks as follows:

```js
if (condition)
    statement_1

//or

if (condition){
    statement_1
}

//also
if (condition){
    statement_1
}else{
    statement_2
}

//also

if (condition){
    statement_1
}else if(condition 2){
    statement_2
}else{
    statement_3
}
```

The following values will evaluate to false:

- `false`
- `undefined`
- `null`
- `0`
- `NaN`
- `the empty string ("")`


### Switch

```js
switch (fruittype) {
    case "Oranges":
         document.write("Oranges are $0.59 a pound.<br>");
         break;
    case "Apples":
        document.write("Apples are $0.32 a pound.<br>");
        break;
    case "Bananas":
        document.write("Bananas are $0.48 a pound.<br>");
        break;
    case "Cherries":
        document.write("Cherries are $3.00 a pound.<br>");
        break;
    case "Mangoes":
    case "Papayas":
        document.write("Mangoes and papayas are $2.79 a pound.<br>");
        break;
    default:
        document.write("Sorry, we are out of " + fruittype + ".<br>");
}
document.write("Is there anything else you'd like?<br>");
```