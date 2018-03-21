# Here are some best practices to write a bash script...

### These practices include:
1. **Indentation**
1. **Comments**
1. **Variable naming**


## **Indentation**
There is no standard indentation in shell scripts. However, it is recommended to use indentation for easy read in the future when the user reviews their script. It is important for the user to know what belongs to what.

### Example of _bad_ indentation and spacing:
> !#/bin/bash
> #While loop
> VARIABLE=@@@@@@@

> While @@@

> do @@@@

> echo @@@@

> read @@@@

> if @@@@

> then

> echo @@@@

> else

> echo @@@@

> fi

> done

### Example of _good_ indentation and spacing:

> !#/bin/bash

> #While loop

> VARIABLE=@@@@@@@

>   While @@@
>     
>    do @@@@
>       
>      echo @@@@
>   
>   read @@@@
>     
>     if @@@@
>      
>      then
>      
>      echo @@@@
>   
>   else
>      
>      echo @@@@
>     
>     fi
>   
>   done

Don't be afraid to use as many spaces as you want. Bash is not restrictive about spacing and indentation. The important part is to make it understandable and easy to read and be able to interpret where everything goes and what's related to what.

## **Comments**
Comments are some stuff to write in your bash script to help understand what each portion of code belongs to and what it does. In a short summary, a comment can make it easy to help understand what a portion of code is.

For example:
A comment is written after placing '#' before your intended summary.

#Writing an if statement to do @@@ stuff

if @@@@
 
 then

  @@@@
 
 else
  
  @@@@

fi

## **Variable Naming**
Variable naming is created to give a variable (A) a string or and integer to be able to use it in the script.

For example:

A=$(date +%m-%d-%Y)
 
  echo A

This allows us to put an argument into the variable (A) and display the variable to the screen using 'echo'. The variable (A) will display the current day's date. This is just an easy example of how a variable could be used. The variable's arguments could also include commands done in a regular unix terminal. A user can create a variable to display a long list of a directory '_ls_ command' 'B=ls' 'echo B' this will allow the script to run whatever the argument is for the variable '_B_'

These were just 3 easy practices to get you started on a bash script. To learn more about Linux Bash scripting these are some good sources;

- https://ryanstutorials.net/bash-scripting-tutorial/bash-script.php
- https://linuxconfig.org/bash-scripting-tutorial-for-beginners


bleh blah bloop
