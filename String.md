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


![string_op1](https://user-images.githubusercontent.com/110443214/186592316-3eee66de-582c-472b-97d9-967a0ed232dc.png)



---


****String Methods**** 

Function | Description
-- | --
len() | Returns length of string.
putc() | Used to assign one character of string.
getc() | Returns a character.
toupper() | Returns the uppercase of string.
tolower() | Returns the lowercase of string.
compare() | Returns the string compare result .
icompare() | Returns caseless string compare result
substr() | Returns the sub string of main string.


![string_me1](https://user-images.githubusercontent.com/110443214/186593154-352ce852-f258-4058-bd7f-9942e0374ea7.png)












