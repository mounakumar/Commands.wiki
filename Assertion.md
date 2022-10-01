# Assertion

Assertions are primarily used to validate the behavior of a design. An assertion is a check embedded in design or bound to a design unit during the simulation. Warnings or errors are generated on the failure of a specific condition or sequence of events.  

![assertion](https://user-images.githubusercontent.com/110443214/193401940-f563aec9-ae86-466c-acbb-dc86883b86f0.png)

                                     Figure.1.Types of assertion

**Advantages of using Assertions**

* Checks design specifications and reports errors or warnings in case of failure.   
* It improves debugging time. For example, a bug due to an illegal state transition can propagate to the output. Writing an assertion helps out to improve debugging time.   
* Can be used in formal verification.  


**There are two kinds of assertions:**

* Immediate Assertions
* Concurrent Assertions

## Immediate Assertion

The immediate assertion statement is a test of an expression performed when the statement is executed in the procedural code. If the expression evaluates to X, Z or 0, then it is interpreted as being false and the assertion is said to fail. Otherwise, the expression is interpreted as being true and the assertion is said to pass.  

**Syntax:**``label: assert(expression) action_block; ``   
 
* The `action block` is executed immediately after the evaluation of the assert expression.  
* The `action_block` specifies what actions are taken upon success or failure of the assertion.   

`action_block`  

* The pass statement is executed if the expression evaluates to true.  
* The statement associated with else is called a fail statement and is executed if the expression evaluates to false.  
* Both pass and fail statements are optional.  





