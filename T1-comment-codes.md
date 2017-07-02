The following are comment codes for T1 (programming questions (Q6 and Q8).  You will find the corresponding letter with a deduction on your test paper.  This page gives you deeper feedback.

### Q6

* A - works but inefficient.  You have to do the if/else check every iteration.  Better to init average to 0 outside loop and not treat first element with any difference (or start loop at 1 - No marks deducted
* B - average is sum of all numbers/total amount of numbers (same as size of array) -1
* C - indexing error.  Code will access out of range element (ie an element that isn't part of array) -1
* D - logical error - sequencing.  You cannot divide before the sum is completed -1
* E - summing is not correctly done -1
* F - if you use an int to sum the values, you must cast to double before you divide or divide by a double (ie 1000.0 and not 1000 for example) -1
* G - initialize variable used for summing to 0 before adding to it -1

### Q8

* A - number of leftover points depends on how many free coffees the user wants.  Can't just use % operator.  Correct formula is ```leftover points = total points - (number of free coffees * 8)``` -1
* B - error calculating number of free coffees.  Correct formula: ```number of free coffees = number of points /8 ``` -1
* C - logical error - sequencing is wrong (order with which you do various tasks) -1 each
* D - logical error - Need a loop structure (while or do-while) to error check as more than one input can be wrong. -1
* E - Expression error - expression used to check for error is wrong.  Invalid values are ```values < 0  || values > number of free coffees```  -1/2 to -2 depending on how far off it is
* F - Need to do another scanf() after showing error message -1
* G - Error checking needs to be structured in one single expression not spread into separate if/else statements.  General structure: -1
```
print a prompt
read a number
while (number is not valid){
  print error, and prompt
  read a number
}
```
* H - must either prompt for coffee before error checking for first time or after
* I - variables must generally be declared locally within a function.  Global variables are to be avoided. -2
* J - the word **free** is a keyword in C and thus cannot be used for a variable name - No marks deducted
* K - Cannot hardcode program with sample data... must write to spec and calculate values -1
* L - putting a ; at the end of a control structure ends the control structure:  -1
```
while (some expression);{
   //anything here is not in loop because of the ; at the following the ) in line above
}
```
* M - Creating an infinite loop and then using break to get out inside a selection is NOT good practice.   While this works, its a terrible way to write your loop. -2 

