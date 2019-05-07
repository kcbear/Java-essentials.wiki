If you don't override the hashCode() method, such implementation is inherited from the root class Object in Java:

public native int hashCode(); 

It means:
1. it depends on the JVM
2. keep in mind most classes will override hashCode(), such value may not be the memory address
3. This integer need not remain consistent from one execution of an application to another execution of the same application (from https://docs.oracle.com/javase/6/docs/api/java/lang/Object.html#hashCode())

If you are troubled by the hashCode, take a look on Apache HashCodeBuilder, It follows the rules laid out in the book Effective Java by Joshua Bloch.

https://commons.apache.org/proper/commons-lang/apidocs/org/apache/commons/lang3/builder/HashCodeBuilder.html
In general, any field used in the equals method must be used in the hashCode method.


A side line:
1. If two objects are equal according to the equals(Object) method, then calling the hashCode method on each of the two objects must produce the same integer result.
2. It is not required that if two objects are unequal according to the equals(java.lang.Object) method, then calling the hashCode method on each of the two objects must produce distinct integer results. 



