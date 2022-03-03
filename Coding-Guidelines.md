# Coding Guidelines

To make the code in TAPAAL consistent between different development teams all code should following the following guidelines.
All new patches to TAPAAL will be reviewed against these coding guidelines.
Before submitting a patch to TAPPAL please make sure that it corresponds to the current coding guidelines.

## Brackets 
Start brackets are always set on the same line as the expression.

``` java
if (true) {
  //Code
} else {
  //Code
}
```

Brackets are always written, also when the are not needed:

Bad:
``` java
for (int i=0; i<10;i++)
  System.out.println("Hi");
```

Good:
``` java
for (int i=0; i<10;i++){
  System.out.println("Hi");
}
```

## Debug output 
Never use System.out.println or similar for sending debug information to the console.
Always use the logging-framework (dk.aau.cs.debug.Logger)

``` java
Logger.log("This works")
```

## Exceptions

There is a big discussion on if we use checked or unchecked exceptions. See http://www.ibm.com/developerworks/java/library/j-jtp05254.html for arguments. In TAPAAL we adopt a pragmatical approach where the programmer decides whether a exceptions in checked or uncheked, as long as he can argue for his dission.

## Constructors 

Always create a Constructor for a class (also the default constructor). All class should have a main constructor, call by all other constructors. The main constructor must always call super.

## Types 

We always prefer using Double over float, as java internally uses Double to represent floating point numbers. Unless there is a provable performance gain in using float, we always use Double. 

## Comments and TODO

When adding comments you can highlight it using one of the following tags: 

  * XXX: something that is bogus but works
  * FIXME: something that is bogus and broken
  * TODO: A note to the author or teams about missing implementation or stuff that need to be revisited before final merge. TODO tags should never be committed to the main branch. 