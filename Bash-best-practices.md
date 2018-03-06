# Here are some best practices to write a bash script...

### These practices include:
1. **Indentation**
1. **Comments**
1. **Variable naming**


## **Indentation:**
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