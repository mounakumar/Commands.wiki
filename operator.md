****Relational operator****

These operators compare operands and results in a 1-bit scalar Boolean value.  
* 0 if the relation is false   
* 1 if the relation is true   
* x if any of the operands has unknown x bits   

**Relation operator cheat sheet**

Operator | Description
-- | --
a < b | a less than b
a > b | a greater than b
a <= b | a less than or equal to b
a >= b | a greater than or equal to b

****Example:****  
Consider, a = 111     
          b = 101

*  **a < b** :Here a is greater than b, the relation is false, so the result is 0.


* **a > b** :Here a is greater than b,  the relation is true, so the result is 1.

*  **a <= b** :Here a is greater than b, the relation is false, so the result is 0.


*  **a >= b** :Here a is greater than b,  the relation is true, so the result is 1.

---
Equality operator:


Operator | Description
-- | --
a === b | a equal to b, including x and z (Case equality)
a !== b | a not equal to b, including x and z (Case inequality)
a == b | a equal to b, result may be unknown (logical equality)
a != b | a not equal to b, result may be unknown (logical equality)




