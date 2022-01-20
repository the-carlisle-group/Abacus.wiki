It is imperative that we can easily test the functionality of an HTMLRenderer instance.
This generally involves firing an event in the HTMLRenderer under program control,
letting APL handle the response, and then verifying that some state has changed as expected.

The Abacus test framework is a single function `RunTests` that operates on a namespace containing one
or more test functions. Each test function must begin with an uppercase "T" (e.g.: TestClickProcess).
The left argument to RunTests is the HTMLRender instance, the right argumnent is the namespace containing the
test functions.

Each test function must return the integer 0, 1, 3, or 4 indicating Passed, Failed, Not Applicable, or Disabled respectively.
The value 2 is reserved for broken tests, and supplied automatically by the test framework.

> NB. Currently there is a threading issue with the HTMLRenderer that requires that the test framework function 
runs in a thread. It will not work in the main thread (0). This prevents us from easily running the test under program control
and taking some automated action upon completion of the tests. Hopefully Dyalog will resolve this issue soon. Note further
that there is no need to explicitly thread the test framework function, it is handled internally.  









A



HTMLRenderer forms may be tested 

Each test function should take an HTMLRenderer instance as its right argument.
The test will

