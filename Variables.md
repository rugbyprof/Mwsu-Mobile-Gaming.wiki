You use variables as symbolic names for values in your application. The names of variables, called identifiers, conform to certain rules.

A JavaScript identifier must start with:
- letter (A-Z a-z)
- underscore (_)
- dollar sign ($)

A javascript identifier can contain:
- letters (A-Z a-z)
- digits (0-9)
- underscores (_)

> Starting with JavaScript 1.5, you can use ISO 8859-1 or Unicode letters such as å and ü in identifiers. You can also use the `\uXXXX` Unicode escape sequences as characters in identifiers.

Some examples of legal names are: `Number_hits`, `temp99`, and `_name`.

### Declaring variables
You can declare a variable in two ways:

1. With the keyword `var`. For example: `var x = 42`. This syntax can be used to declare both local and global variables.
2. By simply assigning it a value. For example: `x = 42`. This always declares a ***global variable*** and generates a strict JavaScript warning. You shouldn't use this variant.

### Evaluating variables
A variable declared using the var statement with no initial value specified has the value `undefined`.

An attempt to access an undeclared variable will result in a ReferenceError exception being thrown:

```javascript
var a;
console.log("The value of a is " + a); // logs "The value of a is undefined"
console.log("The value of b is " + b); // throws ReferenceError exception
```

You can use `undefined` to determine whether a variable has a value. In the following code, the variable `input` is not assigned a value, and the `if` statement evaluates to `true`.

```javascript
var input;
if(input === undefined){
   doThis();
} else {
   doThat();
}
```

### Undefined

The `undefined` value behaves as `false` when used in a boolean context. 

For example, the following code executes the function myFunction because the myArray element is not defined:

```javascript
var myArray = new Array();
if (!myArray[0]) 
   myFunction();
```
The `undefined` value converts to `NaN` (not a number) when used in numeric context.

```javascript
var a;
console.log(a + 2)  // Prints: NaN
```

When you evaluate a `null` variable, the `null` value behaves as `0` in numeric contexts and as `false` in boolean contexts. For example:
```javascript
var n = null;
console.log(n * 32); // logs 0
```

### Variable scope
When you declare a variable outside of any function, it is called a `global variable`, because it is available to any other code in the current document. When you declare a variable within a function, it is called a `local variable`, because it is available only within that function.

JavaScript does not have block statement scope; rather, it will be local to the code that the block resides within. For example the following code will log 5, because the scope of x is the function (or global context) within which x is declared, not the block, which in this case is an if statement.

```javascript
if (true) {
   var x = 5;
}
console.log(x);
```

Another unusual thing about variables in JavaScript is that you can refer to a variable declared later, without getting an exception. This concept is known as hoisting; variables in JavaScript are in a sense "hoisted" or lifted to the top of the function or statement. However, variables that aren't initialized yet will return a value of undefined.

```javascript
/**
* Example 1
*/
console.log(x === undefined); // logs "true"
var x = 3;

/**
* Example 2
*/
// will return a value of undefined
var myvar = "my value";

(function() {
   console.log(myvar); // undefined
   var myvar = "local value";
})();
```
The above examples will be interpreted the same as:

```javascript
/**
* Example 1
*/
var x;
console.log(x === undefined); // logs "true"
x = 3;

/**
* Example 2
*/
var myvar = "my value";

(function() {
   var myvar;
   console.log(myvar); // undefined
   myvar = "local value";
})();
```

Because of hoisting, all `var` statements in a function should be placed as near to the top of the function as possible. This best practice increases the clarity of the code.

### Global variables

Scoping in javascript is not always straight forward when you start to get into things like callback functions or closures. But the examples below show what we typically think of as a global variable:

```javascript
// Not global
// code here can not use carName

function myFunction() {
    var carName = "Volvo";

    // code here can use carName

}

//Global
var carName = " Volvo";

// code here can use carName

function myFunction() {

    // code here can use	carName 

}
```

<sub>Source: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference</sub>