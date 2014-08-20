## What is LTest
LTest (short for LambdaTest) is a C++ 11 test library based on [lambdas](http://en.cppreference.com/w/cpp/language/lambda). 

Because the usage of lambdas, the library was **designed for** compilers supporting the **C++ 11** standard or higher. 
LTest does **not make use of any macro constructs** for the tests. 
Therefore you write **plain C++** test code without any macro magic. 
LTests supports **programmatic access** to the test results and **many output formats** (e.g. the xunit xml output for eclipse or jenkins CI servers).
 
## Simple Example
In the following example you can checkout the syntax of LTest:

```cpp
#include "LTest.h"
#include "LTestAssert.h"

using namespace std;

int numbers[] = {1,2,3,4,5,6,7,8,9,0};

TestSuite myFirstTestsuite = {
    LTest::addTest("test 1: simple boolean", [&](){
        return numbers[0] == 1;
    }),

    LTest::addTest("test 2: assertations", [&](){
        LTAssert::Equal(numbers[0], 1);
        LTAssert::Equal(numbers[1], 2);
        LTAssert::Equal(numbers[2], 3);
        LTAssert::Equal(numbers[3], 4);
    }),

    LTest::addTest("test 3: fixtures", [](int i){
        int numbers[] = {1,2,3,4,5,6,7,8,9,0};
        return numbers[i];
    },[](){
        LTest::arguments(0).expect(1);
        LTest::arguments(1).expect(2);
        LTest::arguments(2).expect(3);
        LTest::arguments(3).expect(4);
    })
};

int main()
{
    LTest::run();
    return 0;
}
```

In this example we created a TestSuite "suite", which consists of 3 different tests. 
Tests can be added to LTest using the static method "addTest". 
This method got at least two arguments:
Firstly, A test case has to have an name to uniquely identify it. 
Secondly, you need to add a test body. Therefore, we can use an C++ 11 lambda function (you can also use a function pointer, but still only with C++ 11!). 
If the function has an boolean return type, it is assumed that a return value of true stands for an successful test and vice versa. 

Lets have an closer look on the test functions.
In "test 1" we can see an classic boolean function test, which will be successful, when the return value of the lambda function is true.
In the "test 2" there is a void function test which makes use of assertions, which you may already familiar with by using other test frameworks.
The syntax of "test 3" is a bit more different. You can add a function to test (with totally different return values then void or boolean) also with parameters.
Finally, in a third function you can call LTest::arguments(argument).expect(expectedValue) which will call the function to test with the arguments specified in arguments() and the expected output which is declared by the expect() function. The expect() function can be replaced by the validate() function which validates the result with a lambda. More about TestCase definitions can be found at the TestCase section.

## TestCase
### Simple Boolean Lambda
As implied before, you can describe a test with a Lambda whose boolean return will be evaluated as the test result. If the lambda has a void return it will be evaluated as boolean true return. Such void lambdas are useful for tests with LTAssert or if you simple want to show that the test case runs without exceptions. If their is a exception (except the LTestMisuse and the FalseAssert exception) thrown within the lambda, the test will be marked as Aborted. following, some valid test cases.
```cpp
LTest::addTest("boolean", [](){
    return true;
});

LTest::addTest("void", [](){});

LTest::addTest("exception", [](){
    throw exception();
});
```
### LTAssert
### Arguments
### ManagedFixture
### Ignore
### LTestMisuse 

## TestSuite

## Run Test

## Test Output
### ResultObject
### Result printing
### Muting Streams


