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
