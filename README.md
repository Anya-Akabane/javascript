# javascript
JavaScript Tutorial

# youtube video: https://www.youtube.com/watch?v=EerdGm-ehJQ

# what is javascript?
- A technology that we use to create websites
- 3 technologies
    + HTML: creates contents
    + CSS: changes the appearence
    + Javascript: makes it interactive

# setup
Install web browser (gg chrome)

# javascript
- giving instructions to a computer (code)
- the computer follows our instructions (running the code)

# programming languages
- similar to human languages (but for code)
- javascript, python, java

# syntax
- rules that we have to follow exactly when using a programming language 

# numbers and math
- calculations with floats are somtimes inaccurate
- when working with money
    1. do the calculation in cents
    2. convert back to dollars

# round a number 2.2 -> 2
> Math.round(2.2)
<. 2

> Math.round(2.8)
<. 3

# round a number down 2.8 -> 2
> Math.floor(2.8)
<. 2

# round a number up 2.2 -> 3
> Math.ceil(2.2)
<. 3

# Convert temperatures from Celsius(C) to Fahrenheit(F)
> Fahrenheit = (Celsius * 9 / 5) + 32

> Celsius = (Falrenheit - 32) * 5 /9

# string
- concatenation: combine strings together

- type of value

> typeof 2
<. number

> typeof 'hello'
<. string

- type coercion: automatic type conversion
> 'hello' + 3
-> 'hello' + '3'
<. 'hello3'

# 3 ways to create a string
1. ' '
2. " "
recommend use ' ' by default: eaier to read and type
use " " when using ' ' inside 

- escapse character: \'
character = 1 letter(a,b,c)/number(1,2,3)/symbor(!,@,#)

ex: 'hello' has 5 characters: 1.h 2.e 3.l 4.l 5.o

- \" = double quote that is just text

- \n = newline character

3. ` `: template string
- interpolation: insert value directly into a string

- ${}: insert value directly into string

- multi-line string
> `some
   text`
<. 'some\ntext'

>>> 1. use '...' by default
>>> 2. if need interpolation, multi-line strings, use `...` 
