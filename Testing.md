It is imperative that we can easily test the functionality of an HTMLRenderer application,
and run a set of tests with one click.

The Abacus test framework is a single function [RunTests](https://github.com/the-carlisle-group/Abacus/blob/master/APLSource/Main/RunTests.aplf) 
that operates on a namespace containing one or more test functions. Each test function must begin with an uppercase "T" (e.g.: TestClickProcess).
The left argument to RunTests is the HTMLRender instance, the right argumnent is the namespace containing the
test functions.

Each test generally involves firing one or more events in the HTMLRenderer under with
the [FireEventAndWait](https://github.com/the-carlisle-group/Abacus/blob/master/APLSource/Main/FireEventAndWait.aplf) function, 
letting APL handle the response, and then verifying that some state has changed as expected.
 
Each test function must return the integer 0, 1, 3, or 4 indicating Passed, Failed, Not Applicable, or Disabled respectively.
The value 2 is reserved for broken tests, and supplied automatically by the test framework.

> NB. Currently there is a threading issue with the HTMLRenderer that requires that the test framework function 
runs in a thread. It will not work in the main thread (0). This prevents us from easily running the test suite under program control
and taking some automated action upon completion of the tests. Hopefully Dyalog will resolve this issue soon. Note further
that there is no need to explicitly thread the test framework function, it is handled internally.
This threading issue also prevents the test function itself from starting up the HTMLRenderer itself,
which is why it must be passed as the left argument to the RunTest function.  










