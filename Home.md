## What is LTest
LTest (short for LambdaTest) is a C++ 11 test library based on lambdas.

## Simple Example

```cpp
#include "LTest.h"
#include "LTestAssert.h"

using namespace std;

TestSuite suite = {
    LTest::addTest("simple boolean", [](){
        int numbers[] = {1,2,3,4,5,6,7,8,9,0};
        return numbers[0] == 1;
    }),

    LTest::addTest("assert", [](){
        int numbers[] = {1,2,3,4,5,6,7,8,9,0};
        LTAssert::Equal(numbers[0], 1);
        LTAssert::Equal(numbers[1], 2);
        LTAssert::Equal(numbers[2], 3);
        LTAssert::Equal(numbers[3], 4);
    }),

    LTest::addTest("fixture", [](int i){
        int numbers[] = {1,2,3,4,5,6,7,8,9,0};
        return numbers[i];
    },[](){
        LTest::fixture(1,0);
        LTest::fixture(2,1);
        LTest::fixture(3,2);
        LTest::fixture(4,3);
    })
};

int main()
{
    LTest::run();
    return 0;
}
```

## TestCase
### Simple Boolean Lambda
### LTAssert
### fixture

## TestSuite

## Run Test

## Test Output
### ResultObject
### Result printing
### Muting Streams


