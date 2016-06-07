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

## Loop Statements

### For Statement
### do...while Statement
### while Statement
### break Statement
### continue Statement

## Object Manipulation Statements

### for...in Statement

The `for...in` statement iterates a specified variable over all the properties of an object. For each distinct property, JavaScript executes the specified statements. A `for...in` statement looks as follows:

```js
for (variable in object) {
    statements
}
```

**Example**
The following function takes as its argument an object and the object's name. It then iterates over all the object's properties and returns a string that lists the property names and their values.

```js
function dump_props(obj, obj_name) {
    var result = "";
    for (var i in obj) {
        result += obj_name + "." + i + " = " + obj[i] + "<br>";
    }
    result += "<hr>";
    return result;
}
```

For an object `car` with properties `make` and `model`, `result` would be:

```js
car.make = Ford
car.model = Mustang
```

**Arrays**
Although it may be tempting to use this as a way to iterate over `Array` elements, because the for...in statement iterates over user-defined properties in addition to the array elements, if you modify the Array object, such as adding custom properties or methods, the for...in statement will return the name of your user-defined properties in addition to the numeric indexes. Thus it is better to use a traditional `for` loop with a numeric index when iterating over arrays.

### for each...in Statement

`for each...in` is a loop statement introduced in JavaScript 1.6. It is similar to `for...in`, but iterates over the values of object's properties, not their names.

```js
var sum = 0;
var obj = {prop1: 5, prop2: 13, prop3: 8};
for each (var item in obj) {
    sum += item;
}
print(sum); // prints "26", which is 5+13+8
```

## Comments
Comments are author notations that explain what a script does. Comments are ignored by the interpreter. JavaScript supports Java and C++-style comments:

- Comments on a single line are preceded by a double-slash (//).
- Comments that span multiple lines are preceded by /* and followed by */:

Example
The following example shows two comments:

```js
// This is a single-line comment.

/* This is a multiple-line comment. It can be of any length, and
you can put whatever you want here. */
```