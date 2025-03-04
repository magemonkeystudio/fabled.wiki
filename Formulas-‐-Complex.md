# Available Constants

`pi` - The value of pi (3.14159265)
`e` - Euler's number (2.71828)

# Available Operators

| Operator | Description |
| :---: | :---: |
| - | Subtraction (or to make a value negative, ie `-{key}`) |
| + | Addition |
| * | Multiplication |
| / | Division |
| ^ | Exponents |
| % | Modulus (ie `11 % 2` would be `1`) |

# Available Functions

| Function | Description |
| :---: | :---: |
| abs(x) | Absolute value  |
| ceil(x) | Rounds up  |
| floor(x) | Rounds down |
| round(x) | Rounds the number |
| sqrt(x) | Square root  |
| sq(x) | Square (x * x) |
| sign(x) | 1 if positive, -1 if negative, 0 if 0 |
| sin(x) | Sine using radians  |
| cos(x)| Cosine using radians  |
| tan(x) | Tangent using radians  |
| asin(x) | Arc-sine using radians  |
| acos(x)| Arc-cosine using radians  |
| atan(x) | Arc-tangent using radians  |
| sinh(x) | Hyperbolic sine of a number |
| cosh(x) | Hyperbolic cosine of a number |
| tanh(x) | Hyperbolic tangent of a number |
| min(x, y, ...) | The min of numbers |
| max(x, y, ...) | The max of numbers |
| sum(x, y, ...) | The sum of numbers |
| avg(x, y, ...) | The average of numbers |
| ln(x) | The natural logarithm of a number |
| log(x) | The logarithm of a number (base 10) |
| random() | Returns a psuedo-random number, 0-1 |

*Note that there is no `square` or `sq` function here. To do squares (or cubes), use the exponent operator `^`.

When used within the Value Math Mechanic (or potentially other mechanics with support this format), you can add in any number of other values by using the `{key}` format. For instance, I could set my formula to `(max({someValue}, {someOtherValue}) + {baseValue}) / 2` to perform mathematical operations on the values.

# Example Formulas
The example I'm using would give the strength ability score modifier from DnD core mechanics.

![](https://i.imgur.com/a8Lw9V1.png)  
  
It would look like this:  
<pre>
-Trigger (cast)
--Value Attribute "Key: strAttribute" "Attribute: Strength"
--Value Math: "Key: strAttribute" "Amount: floor(({strAttribute} - 10) * .5)" "Save: True"
--Message: "Message: StrModifier: {strAttribute}"
</pre>