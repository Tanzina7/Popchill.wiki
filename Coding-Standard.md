In the business of software created the code is the building blocks of the product. If the code is a mess, hard to read, and difficult to maintain, the product is hard to support, costly to adapt and its life span is shorter which in turn increases the total cost of ownership. It also makes it miserable to work on for developers.

# What are coding standards?
Coding standards are a formalized set of rules and practices that developers can adhere to when writing code which ensures that the code is easily readable, maintainable, and extensible and reduces the risk of introducing bugs. there are many coding standards and some of them conflict with each other. In some ways, if a coding standard adds benefit to the code base it doesn’t really matter what it is, as long as the development team is consistent with its application.

Here are some commonly used coding standards that I have seen across the financial industry and in other industry sectors. I list these here as examples of standards. To learn more you should read further reading books on this page. This is a must for developers.


# Naming Conventions:

## Variable Name:

we will follow "snake casing" for the naming of variables. in snakecase, all the letters in lower case. in the case of multiple words for a variable name, each word is separated by an underscore.

### example: 
var preacher_of_sock_changing = 'Lieutenant Dan';

here, "preacher_of_sock_changing" is a variable name in javascript language.


## Constants Name:
In the case of a constant naming, we will follow "snake casing" for the naming of variables. in snakecase,  all the letters in lower case. in the case of multiple words for a constant name, each word is separated by an underscore.

### example:
const CONTENT_LENGTH = end - start + 1;

here, "CONTENT_LENGTH" is a constant name.

## Class & Method/Function Name:

for the naming of any class or method, we will use "Pascal casing". in Pascal casing, the first letter is in upper case and the rest of the letters are in lower case. in the case of multiple words for a name, each word's first letter is in upper case and the rest of the letter is in lower case.

### example:

![image](https://user-images.githubusercontent.com/74105917/104498487-f2026300-5605-11eb-868b-e31de6f13c86.png)

here, "MyClassName" is a class name and "PrintName" is a function name.



# Layout Conventions:
Good layout uses formatting to emphasize the structure of your code and to make the code easier to read.

*  Write only one statement per line.
* Write only one declaration per line.
### * Whitespace:
* Conventional operators (if, for, while, and others) should be surrounded by a space character.
* Commas should be followed by white space.
* Semicolons in for statements should be followed by a space character.
* mathematical operators (+, -, /, * and =) should be surrounded by a space character.
### * Block layout:
Class, Interface, and method blocks should use the block layout like the example bellow -
example:

![image](https://user-images.githubusercontent.com/74105917/104497425-87045c80-5604-11eb-958c-22f5f868f431.png)

* The if-else statements and Use parentheses to make clauses in an expression apparent, as shown in the following code.

![image](https://user-images.githubusercontent.com/74105917/104497681-ee221100-5604-11eb-9df3-657f1a0ccea4.png)


