==Basic Arithmetic Operators==
operators of higher precedence are always processed before operators of lower precedence.  The chart below
shows the order with which they are evaluated.  If two operators are of equal precedence then evaluated it from left to right

{|
|-
|operator symbol and name
|types accepted
|what they do
|precedence order
|-
| * multiplication
| numeric
| result is the the value of two numbers multiplied together.
|rowspan = "3"| 1
|-
| / division
| numeric
| result is the value of first operand divided by second operand
|-
| % modulus
| integer types only
| result is the remainder of dividing first operand by second operand
|-
| + addition
| numeric types
| result is the sum of the two operands
|rowspan = "2" | 2
|-
| - subtraction
| numeric types
| result is the value of subtracting second operand from first
|}

===Data types of results===
Most operators behave as you would expect.  But data types are important and depending on the data type, the value could be other than expected.

General rule.  If one operand or more operands is a floating point the result is a floating point.  If both operands are integers, the result is an integer.

For most operators the impact is simply knowing what the result of an operator is. However for division, it works a bit differently.  Suppose you had the expression:

7/8

now... if you punch this into a calculator you would get 1.75

Under normal math rules, the nearest integer is 2 (rounding up).  However with integer math the results of division are always truncated.  In other words 7/8 is 1 not 2

===Exercise===

Given the following variables:<br>
int a = 10;<br>
double pi = 3.14159;<br>

Fill in the following table to show the results of each expression.  The first 2 rows have been filled in as examples

{|
|-
|expression
|result
|data type of result
|-
| 4 + 3 * 6
| 22
| int
|-
| a + 3 * 6.0
| 28.0
| floating point
|-
| 10 / 3
| 
| 
|-
| 14 / 5
| 
| 
|-
| 21 % 7
| 
| 
|-
| 25 % 7
| 
| 
|-
| 2 - 3 + 4 / 3 % 2
| 
| 
|-
| pi * 15 * 15
| 
| 
|-
| 4 / 3 * (pi * a * a * a)
| 
| 
|-
| 4.0 / 3 * (pi * a * a * a)
| 
| 
|-
| (5 + 3) /  (5%3) + 1 
| 
| 
|}

==Useful mathematical approaches==

This section contains a set of useful tools that make use of mathematical operators.  They are useful because they can simplify program logic.  Understanding how these technique works will make your program more efficient.

===Mapping===

Sometimes we need to map value ranges down to a single value.  Usually this is for categorization purposes.  For example, if you had some data that had a value for years and you wanted to group them so that each 10 years is in a different category.  This would be mapping.  Note that this solution uses integer division so both operands must be an int.  If you wish to use floating point, you will need to take the floor of the result (truncate result)

The most basic mapping involves a set range size and a list of values that start from 0 and mapping into unique category numbers and can be done by simply taking a value and dividing by the range size:

value / rangeSize

The above will produce categories numbered from 0.  If you want the categories to start at 1, add 1 to the result:

(value/rangeSize) + 1

This can be generalized so that if you want categories to start from any number, you can simply add to the result.  Thus, if the categories started from 10, then you can simply add 10 to the result:

(value/rangeSize) + 10

If the number ranges do not start from zero, start by subtracting the the minimum possible value from the value before dividing:

((value-minValue)/rangeSize)

to find the range size take any range, find the difference and add 1.

thus, 0 to 15 has a range size of 16.  (16 values when you count every number between 0 and 15 inclusive)

====Excercise====
Complete this table.  Fill in the last column with the appropriate expression to map the value a value down to the appropriate category.  The first row has been filled out as an example.
{|
|-
|range and mapping result<br>
(range --> category)<br>
|expression
|-
|
0 to 19  --> 0<br>
20 to 39 --> 1<br>
40 to 59 --> 2<br>
60 to 79 --> 3<br>
...
| category = value/20   
|-
|
0 to 14  --> 0<br>
15 to 29 --> 1<br>
30 to 34 --> 2<br>
45 to 59 --> 3<br>
...
|
|-
|
0 to 16  --> 0<br>
17 to 33 --> 1<br>
34 to 50 --> 2<br>
51 to 67 --> 3<br>
...
|
|-
|
0 to 99  --> 1<br>
100 to 199 --> 2<br>
200 to 299 --> 3<br>
300 to 399 --> 4<br>
...
|
|-
|
0 to 49  --> 1<br>
50 to 99 --> 2<br>
100 to 149 --> 3<br>
150 to 199 --> 4<br>
...
|
|-
|
0 to 29  --> 15<br>
30 to 59 --> 16<br>
60 to 89 --> 17<br>
90 to 119 --> 18<br>
...
|
|-
|
50 to 99 --> 0<br>
100 to 149 --> 1<br>
150 to 199 --> 2<br>
200 to 249 --> 3<br>
...
|
|-
|
1915 to 1924 --> 0<br>
1925 to 1934 --> 1<br>
1935 to 1944 --> 2<br>
1945 to 1954 --> 3<br>
...
|
|-
|
1915 to 1924 --> 1<br>
1925 to 1934 --> 2<br>
1935 to 1944 --> 3<br>
1945 to 1954 --> 4<br>
...
|


|}

===Dvisibility Test===
To test whether a number is divisible (divides evenly with no remainder) by another value by checking if the result of the modulus is 0.

number%value == 0  only if number is divisible by value.

===Finding the nth digit===
Suppose you had a whole number and wanted to find the value of a particular digit.  This can be done using just mathematical operators and using how integer division works.

Suppose you had the number:

1234567

The last digit in this case is 7.  If you were given an arbitrary value, you can find the value of the last digit by the following expression:

lastdigit = value % 10.

if you want to find the value of the second last digit, it is simply taking that same idea a little further.  To find the value of the second last digit, first start by chopping off the last digit (thus making the second last digit the last digit) and then calculate the last digit from that:

secondlastdigit = (value/10) % 10

To get the third last digit, we can do pretty much the same thing... except we need to chop off the 2 last digits:

thirdlastdigit = (value / 100) % 10  (or thirdlastdigit= ((value/10)/10) % 10

A general algorithm can be found by doing the following:

Count the digit position starting from the right most digit.  Thus, the digit in the 1's column is digit 0, 10's column is digit 1, 100's column is digit 2 etc.

For example:  123456

digit 0 is 6 <br>
digit 1 is 5 <br>
digit 2 is 4 <br>
digit 3 is 3 <br>
digit 4 is 2 <br>
digit 5 is 1 <br>

To find the nth digit repeat this n times:

value = value / 10

after doing that division calculate:

nthdigit=value % 10


==Assignment Operator==

In C, = is the assignment operator.  The assignment operator assigns the value on right to variable on left.  Note that the left operand must be an Lvalue.  This is a value that can be assigned to (like a variable or something the evaluates to a variable). The assignment operator is evaluated from right to left.  Thus, if you have an expression like:

x = y = 5

y=5 is done first.

the result of an assignment is the assigned value.


==Arithmetic assignment operators==

<pre>
+=, -=, *=, /=, %=
</pre>
These operators can be used to shorthand self assignment in an arithmetic operation.  The left hand side operand must be a variable (an lvalue).  The right hand side operand can be any numeric variable/value (except %= which must work with integer types).  These operators perform the operation indicated by the first symbol of the operator on the operands and assigns result to left hand side operand.

Thus
<pre>
x += 5
is the same as
x = x + 5

y /= 3
is the same as
y = y + 3

</pre>

== increment and decrement operators ==

The increment and decrement operators are unary operators.  That is they only have 1 operand.  These operators only work with variables (lvalues).  There are 4 operators that make up the increment and decrement operators.  They are:

<pre>
preorder (pretfix) ++, --
postorder (postfix) ++, --
</pre>

the words pre and post refer to the placement of the operator with respect to the operand.  So pre means before, thus the operator  must be placed before the operand(the variable).  Post means after and thus the operator is placed after the operand:
<pre>
x++;   //postfix ++
++y; //prefix ++
</pre>

These operators are a bit tricky to understand.  The operators all do the same things to the operand.  That is increment operators (both prefix and postfix) increase the value stored by one.  Similarly the decrement operators reduce the value stored in the operand by 1.  The difference between these operators is NOT in what they do to the operand but rather what they evaluate to.  The postfix version of the ++/-- operators evaluate to the old value of the operators.  The prefix versions of the ++ and -- operators evaluate to the new values of the operators.

Example:
<pre>
int x = 5;
int a;
a = x++;    //x becomes 6 but a gets 5

int y = 5;
int b;
b = ++y;   //y becomes 6, b gets 6
</pre>


