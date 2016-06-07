### Assignment operators
An assignment operator assigns a value to its left operand based on the value of its right operand. The basic assignment operator is equal (=), which assigns the value of its right operand to its left operand. That is, x = y assigns the value of y to x.

The other assignment operators are shorthand for the operations listed in the following table:


|Shorthand operator|	Meaning|
|------------------|-----------|
|x += y	|x = x + y
|x -= y	|x = x - y
|x *= y	|x = x * y
|x /= y	|x = x / y
|x %= y	|x = x % y
|x <<= y	|x = x << y
|x >>= y|	x = x >> y
|x >>>= y|	x = x >>> y
|x &= y	 | x = x & y
|x ^= y	 | x = x ^ y
|x \|= y | x = x \| y

### Comparison operators

This seems to me kind of poorly explained, mostly the difference betwen `==` and `===`... A comparison operator compares its operands and returns a logical value based on whether the comparison is true. The operands can be numerical, string, logical, or object values. Strings are compared based on standard lexicographical ordering, using Unicode values. In most cases, if the two operands are not of the same type, JavaScript attempts to convert them to an appropriate type for the comparison. This behavior generally results in comparing the operands numerically. The sole exceptions to type conversion within comparisons involve the === and !== operators, which perform strict equality and inequality comparisons. These operators do not attempt to convert the operands to compatible types before checking equality. The following table describes the comparison operators in terms of this sample code:

```js
var var1 = 3, var2 = 4;
```


|Op Name |Operator      |	Description	|                        Examples returning true|
|--------|:------------:|-----------------------|:-----------------------------------------------:|
|Equal   | `==`    |	Returns true if the operands are equal. | `3 == var1`<br>`"3" == var1`<br>`3 == '3'`|
|Not equal | `!=`	|Returns true if the operands are not equal.	|`var1 != 4`<br>`var2 != "3"`|
|Strict equal | `===`|	Returns true if the operands are equal and of the same type. See also Object.is.|`3 === var1` |
|Strict not equal | `!==`| Returns true if the operands are not equal and/or not of the same type. |	`var1 !== "3"`<br>`3 !== '3'`|
|Greater than | `>`|	Returns true if the left operand is greater than the right operand.	|`var2 > var1`<br>`"12" > 2`|
|Greater than or equal | `>=`|	Returns true if the left operand is greater than or equal to the right operand.	|`var2 >= var1`<br>`var1 >= 3` |
|Less than | `<`	|Returns true if the left operand is less than the right operand.|	`var1 < var2`<br> `"12" < "2"` |
|Less than or equal | `<=` |	Returns true if the left operand is less than or equal to the right operand.	| `var1 <= var2`<br> `var2 <= 5` |

### Arithmetic operators
Arithmetic operators take numerical values (either literals or variables) as their operands and return a single numerical value. The standard arithmetic operators are addition (+), subtraction (-), multiplication (*), and division (/). These operators work as they do in most other programming languages when used with floating point numbers (in particular, note that division by zero produces `Infinity`). For example:

```js
console.log(1 / 2); /* prints 0.5 */
console.log(1 / 2 == 1.0 / 2.0); /* also this is true */
```

In addition, JavaScript provides the arithmetic operators listed in the following table.


|Op Name    |Operator	|Description	|Example |
|-----------|--------------|---------------|--------|
|Modulus  |`%` 	|   Binary operator. Returns the integer remainder of dividing the two operands.|	12 % 5 returns 2.|
|Increment|`++`|Unary operator. Adds one to its operand. If used as a prefix operator (`++x`), returns the value of its operand after adding one; | if used as a postfix operator (x++), returns the value of its operand before adding one.	If x is 3, then ++x sets x to 4 and returns 4, whereas x++ returns 3 and, only then, sets x to 4. |
| Decrement| `--`|Unary operator. Subtracts one from its operand. The return value is analogous to that for the increment operator.|	If `x` is `3`, then `--x` sets `x` to `2` and returns `2`, whereas `x--` returns `3` and, only then, sets `x` to `2`.|
|Unary negation | `-`	|Unary operator. Returns the negation of its operand.	|If `x` is `3`, then `-x` returns `-3`.|

### Logical operators
Logical operators are typically used with Boolean (logical) values; when they are, they return a Boolean value. However, the `&&` and `||` operators actually return the value of one of the specified operands, so if these operators are used with non-Boolean values, they may return a non-Boolean value. The logical operators are described in the following table.


|Operator	|Usage	|Description|
|---------------|-------|-----------|
| `&&`	| `expr1 && expr2`	|(Logical AND) Returns expr1 if it can be converted to false; otherwise, returns `expr2`. Thus, when used with Boolean values, && returns true if both operands are true; otherwise, returns false.
| `||`	|`expr1 || expr2`	|(Logical OR) Returns `expr1` if it can be converted to true; otherwise, returns `expr2`. Thus, when used with Boolean values, `||` returns true if either operand is true; if both are false, returns false.|
|!	|`!expr`	|(Logical NOT) Returns false if its single operand can be converted to true; otherwise, returns true.|


### Special operators
JavaScript provides the following special operators:

- Conditional operator
- Comma operator
- `delete`
- `in`
- `instanceof`
- `new`
- `this`
- `typeof`

### Conditional Operator
The conditional operator is the only JavaScript operator that takes three operands. The operator can have one of two values based on a condition. The syntax is:

```js
condition ? val1 : val2
```

If `condition` is true, the operator has the value of `val1`. Otherwise it has the value of `val2`. You can use the conditional operator anywhere you would use a standard operator.

For example,

```js
var status = (age >= 18) ? "adult" : "minor";
```

This statement assigns the value "adult" to the variable `status` if `age` is eighteen or more. Otherwise, it assigns the value "minor" to `status`.

### Comma operator
The comma operator (,) simply evaluates both of its operands and returns the value of the second operand. This operator is primarily used inside a for loop, to allow multiple variables to be updated each time through the loop.

For example, if a is a 2-dimensional array with 10 elements on a side, the following code uses the comma operator to increment two variables at once. The code prints the values of the diagonal elements in the array:

```js
for (var i = 0, j = 9; i <= 9; i++, j--){
    document.writeln("a[" + i + "][" + j + "]= " + a[i][j]);
}
```

### Delete

The delete operator deletes an object, an object's property, or an element at a specified index in an array. The syntax is:

```js
delete objectName;
delete objectName.property;
delete objectName[index];
delete property; // legal only within a with statement
```

### In

The in operator returns true if the specified property is in the specified object. The syntax is:
```js
propNameOrNumber in objectName
```

### instanceof

The `instanceof` operator returns true if the specified object is of the specified object type. The syntax is:

```js
objectName instanceof objectType
```

where `objectName` is the name of the object to compare to `objectType`, and `objectType` is an object type, such as `Date` or `Array`.

Use `instanceof` when you need to confirm the type of an object at runtime. For example, when catching exceptions, you can branch to different exception-handling code depending on the type of exception thrown.

For example, the following code uses `instanceof` to determine whether `theDay` is a `Date` object. Because `theDay` is a `Date` object, the statements in the if statement execute.

```js
var theDay = new Date(1995, 12, 17);
if (theDay instanceof Date) {
    // statements to execute
}
```

### new

You can use the `new` operator to create an instance of a user-defined object type or of one of the predefined object types `Array`, `Boolean`, `Date`, `Function`, `Image`, `Number`, `Object`, `Option`, `RegExp`, or `String`. On the server, you can also use it with `DbPool`, `Lock`, `File`, or `SendMail`. Use `new` as follows:

```js
var objectName = new objectType([param1, param2, ..., paramN]);
```

### this
Use the `this` keyword to refer to the current object. In general, `this` refers to the calling object in a method. Use this as follows:

```js
this["propertyName"]
//or
this.propertyName
```

### typeof
The typeof operator is used in either of the following ways:

```js
typeof operand
//or
typeof (operand)
```

The `typeof` operator returns a string indicating the type of the unevaluated `operand`. operand is the string, variable, keyword, or object for which the type is to be returned. The parentheses are optional.

### Operator precedence
The precedence of operators determines the order they are applied when evaluating an expression. You can override operator precedence by using parentheses.

The following table describes the precedence of operators, from highest to lowest.


|Operator type	|Individual operators|
|---------------|--------------------|
|member	`. []` |
|call / create instance |	`() new` |
|negation/increment|	`! ~ - + ++ -- typeof void delete` |
|multiply/divide|	`* / %` |
|addition/subtraction|	`+ -` |
|bitwise shift|	`<< >> >>>` |
|relational	|`< <= > >= in instanceof` |
|equality	|`== != === !==` |
|bitwise-and|	`&` |
|bitwise-xor	|`^` |
|bitwise-or	|`|` |
|logical-and|	`&&` |
|logical-or	|`||` |
|conditional|	`?:` |
|assignment	|`= += -= *= /= %= <<= >>= >>>= &= ^= |=` |
|comma	|`,`|
