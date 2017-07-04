The following are the model answers for T1.  Only one version is included in most cases (mostly different versions had different values but similar in task involved)

### Q1

Cohesion describes the focus of a function while coupling describes the dependency between functions.  A function should be highly cohesive because all parts of a single function should go towards accomplishing one single task.  Functions should be loosely coupled because two functions should be able to function in as independent a manner as possible.  

### Q2

| Expression | Result| Comments (not part of solution but explanation) | 
|---|---|---|
|6 < 4 | 0 | expression is false, which is 0.  if you had false without 0, you got 1/2 mark|
|6.0 + 2 | 8.0 |  has to be 8.0 that is a double, 8 is an int |
| 7%3 | 1 | remainder after dividing 7 by 3, 7/3 == 2 with 1 left over|
|6/4 | 1 | result truncates decimals as int/int |
|7.0/4 | 1.75 | result must include decimals as float/int results in a float|


### Q3 
```
Question
Define a C struct named Fraction.  A Fraction has consists of a numerator (a whole number) and a denominator (a whole number).  Use meaningful names for the data members
```

```c
struct Fraction{
    int numerator;
    int denominator;   
};
```

### Q4
```
Question:
Suppose you are given the following definition:

#define CAPACITY 1000
declare an array of whole numbers named numbers of size CAPACITY and initialize every element to 0.
```

int numbers[CAPACITY]={0};

### Q5
```
Question:
Suppose a program has a variable named value.   value is considered to be valid if it is between 10 and 25 inclusive.  Write an expression that evaluates to true if value is NOT valid.
```
An expression is a set of operands and operators.  It DOES NOT include loops, if/else statements or any other kind of control structure.

```
solution 1:   (value < 10 || value > 25)   //either less than 10 or more than 25 is not valid

solution 2:  !(value >= 10 && value <=25)  // not between 10 and 25  
                                           //(greater than equal to 10 and less than equal to 25)
```

### Q6

Complete the following program.  This program will print out the average (mean) of the array named numbers
#include <stdio.h>
```c
int main(void){
    int numbers[2000] = {4, 3, 1, 8, 9, 10, -7, , ...};
    double average;

    average = 0;   // must initialize to 0.  Can use a second variable but if its an int, you need 
                  //to be careful when you do division to cast first
    for(int i=0;i<2000;i++){   //use < whatever size array is
        average=average + numbers[i];   //or average += numbers[i];        
    }
    average = average /2000;   //use whatever size array is here too.    
```

### Q7
Solution to all 4 versions below look for the name of the variable in output to match to yours

v1:
```
lilac: 2
rose: 3.2
lilac: 1
rose: 5.8
final lilac: 1
final rose: 5.8
```
v2:
```
pear: 2.4
pear: 3.0
pear: 6.1
apple: 2
final apple: 2
final pear: 6.1
```

v3:
```
lily: 3
lily: 2
orchid: 5.0
lily: 1
final lily: 1
final orchid: 5.0
```

v4:
```
peach: 2.4
cherry: 2
peach: 3.0
peach: 5.2
final cherry: 2
final peach: 5.2
```

### Q8


```c

#include <stdio.h>
int main(void){
    int points;
    int entitled;
    int coffeesWanted;
    int pointsLeft;

    //prompt and read number of pointers
    printf("Please enter how many points you have: ");
    scanf("%d",&points);

    //calculate how many free coffees they can get
    entitled = points/8;

    //print that info out
    printf("You are entitled to %d free coffees.\n",entitled);

    //ask how many free coffees and read it in
    printf("Enter number of free coffees would you like: ");
    scanf("%d",&coffeesWanted);
    
    //check to see if it is valid 
    //can't want a negative number of coffees or more than entitled
    while(coffeesWanted < 0 || coffeesWanted > entitled){
        printf("Invalid number, please re-enter: ");
        scanf("%d",&coffeesWanted);
    }
   
   //can't use points%8 here... because we don't know they will get as many
   //as they can.  it would only work if they coffeesWanted == entitled
   pointsLeft = points - (coffeesWanted*8);
 
   printf("Thank you.  You have %d points left.\n",pointsLeft);
   return 0;
}
```
