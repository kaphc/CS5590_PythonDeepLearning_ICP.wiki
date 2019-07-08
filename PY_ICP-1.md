## PYTHON ICP-1<br>
1. Differences between Python 3.x and Python 2.x<br>
2. Delete two characters and reverse the string<br>
3. Replace a specific string with other<br>

## 1. Differences between Python 3.x and Python 2.x
### 1.1 Division Operator
In Python 3.x the integer numbers involved in division operators are taken as floating value and it is taken as an integer itself in Python 2.x.<br>
```
# Python 3.x
print(5/2)
# OUTPUT: 2.5

# Python 2.x
print 5/2
# OUTPUT: 2
```
### 1.2 XRange
xrange() of Python 2.x is not available in Python 3.x.<br>
```
# Python 3.x
for x in xrange(1,4):
    print(x)
# OUTPUT: NameError: name 'xrange' is not defined

# Python 2.x
for x in xrange(1,4):
    print x
# OUTPUT: 1 2 3 1 2 3
```
### 1.3 Unicode
In Python 3, implicit str type is Unicode and ASCII in Python 2.<br>
```
# Python 3.x
print(type("ICP - 1"))
# OUTPUT: <type 'bytes'>

# Python 2.x
print type("ICP - 1")
# OUTPUT: <type 'str'>
```
### 1.4 Error Handling
Need 'as' keyword in Python 3.x for error handling
```
# Python 3.x
try:
    a = 7/0
except ZeroDivisionError as error:
    print(error)
# OUTPUT: division by zero

# Python 2.x
try:
    a = 7/0
except ZeroDivisionError,error:
    print error
# OUTPUT: division by zero
```
### 1.5 Print Function
In Python 3.x the print message has to be inside paranthesis that is print() and Python 2.x just the message.<br>
```
# Python 3.x
print("Welcome to ICP-1")
# OUTPUT: Welcome to ICP-1

# Python 2.x
print Welcome to ICP-1
# OUTPUT: Welcome to ICP-1
```
## 2. String and Arithmetic operations
### 2.1 String Operation - 1
In this example, we have taken two numbers from the user and deleted a few characters from the first. At last, the string is reversed.<br>
```
userName = input("Enter USER NAME : ")
delCount = int(input("Enter the number of characters to be deleted : "))
print("ORIGINAL USER NAME : " + userName)
# to delete first few characters
userName = userName[delCount:]
print("USER NAME AFTER DELETING CHARACTERS : " + userName)
# to reverse the string
userName = userName[::-1]
print("USER NAME AFTER REVERSING : " + userName)
```
### 2.2 Arithmetic Operations
Here are some example for arithmetic operations.
```
firstNumber = int(input("Enter First Number : "))
secondNumer = int(input("Enter Second Number : "))

print("Addition x + y : " + str(firstNumber + secondNumer))
print("Subtraction x - y : " + str(firstNumber - secondNumer))
print("Multiplication x * y : " + str(firstNumber * secondNumer))
print("Division (float) x / y : " + str(firstNumber / secondNumer))
print("Division (floor) x // y : " + str(firstNumber // secondNumer))
print("Modulus x % y : " + str(firstNumber % secondNumer))
print("Power x ** y : " + str(firstNumber ** secondNumer))
print("Power y ** x : " + str(secondNumer ** firstNumber))
```
## 3. String Operation (part-2)
Used .replace() method to replace the string
```
message = input("Enter a message : ")
print(message.replace('python', 'pythons'))
```
