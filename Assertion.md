# Assertion

Assertions are primarily used to validate the behavior of a design. An assertion is a check embedded in design or bound to a design unit during the simulation. Warnings or errors are generated on the failure of a specific condition or sequence of events.  

![assertion](https://user-images.githubusercontent.com/110443214/193401840-5efcd764-0082-4a40-ad54-5c61a0fe9c85.png)


**Advantages of using Assertions**

* Checks design specifications and reports errors or warnings in case of failure.   
* It improves debugging time. For example, a bug due to an illegal state transition can propagate to the output. Writing an assertion helps out to improve debugging time.   
* Can be used in formal verification.  


**There are two kinds of assertions:**

* Immediate Assertions
* Concurrent Assertions