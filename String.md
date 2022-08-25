# String

A string type is a variable-length ordered collection of characters. The length of a string is the number of characters in the collection.

****Syntax**** :`string variable_name [= initial_value];`

****Example****: `string str = Manipal`

* The memory space for strings is dynamically allocated.
* The indices of string variables shall be numbered from 0 to N–1 (where N is the length of the string) so that index 0 is the first (leftmost) character of the string and index N–1 is the last (rightmost) character of the string.
* An un-initialized or empty string is represented with the special value “”. An empty string has 0 length. 

---

****String operators**** 

 Operation   | **Operator**         | **Description**                                                                   | 
|:---|:------------------------------------------ | :-------------------------------------------------------------------------------------|
Equality|str1==str2 | Returns 1 if the two strings are equal and 0 if they are not  |       
Inequality|str1!=str2     |Returns 1 if the two strings are not equal and 0 if they are| 
Comparison|Str1 < Str2, Str1 <= Str2, Str1 > Str2, Str1 >= Str2 |Returns 1 if the corresponding condition is true and 0 if false|
Concatenation|{Str1, Str2, ..., StrN}  | All strings will be concatenated into one resultant string                                        
Replication | {multiplier{Str}} | Replicates the string N number of times, where N is specified by the multiplier|
Indexing | Str[index] | Returns a byte, the ASCII code at the given index. If given index is out of range, it returns 0|

                                          Tabular column.1.string operators

****Example:****

Consider 2 strings, str1 as Manipal and str2 as Udupi,
  
* Equality operator (str1 == str2), here the string 1 each letter ASCII value will be compared with string 2's of each letter sequentially, if it is equal then it will return 1 or else 0, here instead of 1 and 0 we're using statements. In this example, strings are not equal, because the ascii value of U is 85 and M is 77. Here the first letters ascii value are not same so it will display as strings are not equal.

* Inequality operator (str1 != str2) , here the string 1 each letter ASCII value will be compared with string 2's of each letter sequentially, if it is not equal then it will return 1 or else 0, here instead of 1 and 0 we're using statements. In this example, strings are not equal, because the ascii value of U is 85 and M is 77. Here the first letters ascii value are not same so it will display as strings are not equal.

* Comparison operator (>, => ,<, =<), here the string 1 each letter ASCII value will be compared with string 2's of each letter sequentially, here it will check for >, => ,<, =< condition, if any of these becomes true, it will return 1. Here as we discussed in the above points, U as large ascii value, so here string1 < string2 and string1 =< string2.

* Concatenation operator ({str1,str2}), here 2 strings are concatenated and resultant is single string. So output will be ManipalUdupi.

* Replication operator ({2{str1}}), here it replicates the string N number of times, where N is specified by the multiplier. Here we're considering N as 2, so string1 will be replicated 2 times, and the output is ManipalManipal.

* Displaying index letter (str1[i]), here we'll get the ascii character at mentioned index number. In this case, we've included for loop to display all the ascii characters of a string, so we get the output as   
M  
a  
n  
i  
p  
a  
l  


The below figure.1 illustrates the output for string operators


![string_operators](https://user-images.githubusercontent.com/110443214/186611184-bf118615-9572-4b40-9ec5-98cdc7df252d.png)

                                   Figure.1. Output of string operators


---


****String Methods**** 

Function | Description
-- | --
str.len() | Returns length of string.
str.putc() | Used to assign one character of string.
str.getc() | Returns a character.
str.toupper() | Returns the uppercase of string.
str.tolower() | Returns the lowercase of string.
str.compare(s) | Returns the string compare result .
str.icompare(s) | Returns caseless string compare result
str.substr(i,j) | Returns the sub string of main string.

                 Tabular column.2. string methods

****Example:****

Consider a string Manipal,









![string_me1](https://user-images.githubusercontent.com/110443214/186593154-352ce852-f258-4058-bd7f-9942e0374ea7.png)












