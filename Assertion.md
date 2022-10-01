# Assertion

Assertions are primarily used to validate the behavior of a design. An assertion is a check embedded in design or bound to a design unit during the simulation. Warnings or errors are generated on the failure of a specific condition or sequence of events.  

![assertion](https://user-images.githubusercontent.com/110443214/193401940-f563aec9-ae86-466c-acbb-dc86883b86f0.png)



**Advantages of using Assertions**

* Checks design specifications and reports errors or warnings in case of failure.   
* It improves debugging time. For example, a bug due to an illegal state transition can propagate to the output. Writing an assertion helps out to improve debugging time.   
* Can be used in formal verification.  


**There are two kinds of assertions:**

* Immediate Assertions
* Concurrent Assertions