## What is LTest
LTest (short for LambdaTest) is a C++ 11 test library based on [lambdas](http://en.cppreference.com/w/cpp/language/lambda). 

Because the usage of lambdas, the library was **designed for** compilers supporting the **C++ 11** standard or higher. 
LTest does **not make use of any macro constructs** for the tests. 
Therefore you write **plain C++** test code without any macro magic. 
LTests supports **programmatic access** to the test results, **multiple output formats** (e.g. the xunit xml output for eclipse or jenkins CI servers) and **parallel test execution**.
 
## Simple Example
In the following example you can checkout the syntax of LTest:

```cpp
#include "LTest.h"
#include "LTestAssert.h"

using namespace std;

int numbers[] = {1,2,3,4,5,6,7,8,9,0};

TestSuite myFirstTestsuite = {
    ltest().addTest("test 1: simple boolean", [&](){
        return numbers[0] == 1;
    }),

    ltest().addTest("test 2: assertations", [&](){
        LTAssert::Equal(numbers[0], 1);
        LTAssert::Equal(numbers[1], 2);
        LTAssert::Equal(numbers[2], 3);
        LTAssert::Equal(numbers[3], 4);
    }),

    ltest().addTest("test 3: fixtures", [](int i){
        int numbers[] = {1,2,3,4,5,6,7,8,9,0};
        return numbers[i];
    },[](auto test){
        test.with(0).expect(1);
        test.with(1).expect(2);
        test.with(2).expect(3);
        test.with(3).expect(4);
    })
};

int main()
{
    ltest().run();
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
Finally, in a third function you can call test.with(argument).expect(expectedValue) which will call the function to test with the arguments specified in arguments() and the expected output which is declared by the expect() function. The expect() function can be replaced by the validate() function which validates the result with a lambda. The object which is in this case called "test" is defined by the argument of the second Lambda. In this case we use auto from the C++14 (or C++1y) generic lambda, but you can auso use the ```ParameterTest<>``` template as type. More about TestCase definitions and ParameterTest can be found at the TestCase section.

## TestCase
### Simple Boolean Lambda
As implied before, you can describe a test with a Lambda whose boolean return will be evaluated as the test result. If the lambda has a void return it will be evaluated as boolean true return. Such void lambdas are useful for tests with LTAssert or if you simple want to show that the test case runs without exceptions. If their is a exception (except the LTestMisuse and the FalseAssert exception) thrown within the lambda, the test will be marked as aborted. Following, some valid test cases.
```cpp
ltest().addTest("boolean", [](){
    return true;
});

ltest().addTest("void", [](){});

ltest().addTest("exception", [](){
    throw exception();
});
```
### LTAssert
Sometimes you want to check in a test case more than one boolean or you want to add a message to a failure. For this case we have implemented some assertions for you. They are defined in the LTestAssert.h file under the namespace LTAssert. T1 and T2 are template type parameters and standing for the types of a and b. The message string is a optional parameter.

* ```Equal(T1 a, T2 b, string message)```           // a and b must be equal
* ```Equal(T1 a, T1 b, T1 delta, string message)``` // for floating point equality
* ```NotEqual(T1 a, T2 b, string message)```        // a and b must not be equal
* ```True(T1 a, string message)```                  // a must be true or convertable into a boolean
* ```False(T1 a, string message)```                 // analogoues to True
* ```ExpectException(function<void()> func, string message)``` // used to expect exceptions in a function
* ```ExpectException(string expectedWhat, function<void()> func, string message)```

As you can see, there is a Assertion to expect a exception. These Assertion/Template gets the exception type as template type parameter. If the expected exception has a public "string what()" (or inherits from std::exception) you can also check the exception message (the second ExpectException assertion). If a assertion fails, it throws a FalseAssert exception which will be catched by LTest, so that the test case will be evaluated as failed.
```cpp
ltest().addTest("LTAssert", [](){
    LTAssert::True(false, "my message");
    LTAssert::False(false);
    LTAssert::Equal(1, 1);

    LTAssert::ExpectException<std::exception>([](){
        throw std::exception();
    }, "my message");

    LTAssert::ExpectException<int>([](){
        throw 3;
    });

    LTAssert::ExpectException<std::logic_error>("logic_error message", [](){
        throw std::logic_error("logic_error message");
    });
});
```
### ParameterTest
In some cases you want to try a test with various arguments (for example by branch coverage testing). For this we provide the ParameterTest. We call the first lambda test-function and the second parameter-function. As you can see, the parameter-function has a parameter, which is in this case called _test_. The type of _test_ is a instantiation of the ParameterTest template. The first template parameter represents the return type of the test-function and the other parameters the arguments of the test-function. ParameterTest is a variadic template, so that any number of arguments can be used. For example if the test-function have the signature ```void foo(int, char, bool)``` , the parameter-test function parameter have to be from the type ``` ParameterTest<void, int, char, bool> ```

```cpp
ltest().addTest("paramtest", [](int i){
    int numbers[] = {1,2,3,4,5,6,7,8,9,0};
    return numbers[i];
},[](ParameterTest<int, int> test){
    test.with(0).expect(1);
    test.with(1).expect(2);
    test.with(2).expect(3);
    test.with(3).expect(4);
});
```
If you have access to C++14 features you can replace the complicated ParameterTest type with auto.

over the _test_ parameter you can specify the parameters which should be given to the test-function. This can be done with the with() function. with() expect the same parameters as the test-function. If the test-function is not a void function with() returns a instance of ResultWrapper which allows to check the result over the expect() function or get the result with getResult(). 

With expect() you can either check with a simple parameter ...
```cpp
ltest().addTest("paramtest with generic lambda", [](int i){
    int numbers[] = {1,2,3,4,5,6,7,8,9,0};
    return numbers[i];
},[](auto test){
    test.with(0).expect(1);
    test.with(1).expect(2);
    test.with(2).expect(3);
    test.with(3).expect(4);
});
```
... or with a validating lambda. 
```cpp
ltest().addTest("paramtest with validating expect", [](int i){
    int numbers[] = {1,2,3,4,5,6,7,8,9,0};
    return numbers[i];
},[](auto test){
    test.with(0).expect([](int i){return i%2 != 0;});
    test.with(2).expect([](int i){return i%2 != 0;});
    test.with(4).expect([](int i){return i%2 != 0;});
    test.with(6).expect([](int i){return i%2 != 0;});
});
```
The validation lambda should either return bool or void. The void lambda will ever be evaluated as if it returns true. But you can also use asserts in validation lambdas. 
```cpp
ltest().addTest("validate with void return and assertion", [](int i){
    int numbers[] = {1,2,3,4,5,6,7,8,9,0};
    return numbers[i];
},[](auto test){
    test.with(0).expect([](int i){LTAssert::True(i%2 != 0);});
    test.with(2).expect([](int i){LTAssert::True(i%2 != 0);});
    test.with(4).expect([](int i){LTAssert::True(i%2 != 0);});
    test.with(6).expect([](int i){LTAssert::True(i%2 != 0);});
});
```
Of course you can use the asserts also in the test-function...
```cpp
ltest().addTest("void parametertest with assert", [](int i){
    int numbers[] = {1,2,3,4,5,6,7,8,9,0};
    LTAssert::True(numbers[i]%2 != 0);
},[](auto test){
    test.with(0);
    test.with(2);
    test.with(4);
    test.with(6);
});
```
and in the parameter-function. In the following example we check, that the test-function should fail with the parameter 1.
```cpp
ltest().addTest("expect assert", [](int i){
    int numbers[] = {1,2,3,4,5,6,7,8,9,0};
    LTAssert::True(numbers[i]%2 != 0, "aa");
},[](auto test){
    LTAssert::ExpectException<LTAssert::FalseAssert>("Fixture 1: aa", [&]{
        test.with(1);
    }, "number[1] sould be even");
});
```

What you must consider is that the parameter types and the result type of the test-function should be public copy and constructable!

### ManagedFixture
Often you want to run before or after each test (of a set of tests) a function. Most times you need this to set a shared fixture back to a valid state. In the most frameworks (where the test-cases are wrapt in a class which represents the testsuite) you can simply define a before or after function to do that. They are able to do that because in their frameworks each test-case has exactly one test-suite. But our test-suite approach is an other so that a test case does not have to be in a test-suite or can be in many test-suites (for more details look at the TestSuite chapter). So we can't use the same approach like CppUnit and need another one. Like we said before, the main reason to use a before or after function is to reset a shared fixture, thats where we start. We let the user define the before and after function for the fixture, which will be used by the tests.

In the following example we declare a managedFixture named ints which is a wrapper for a vector of integers. At this wrapper you can declare a before or after behavior by using the before() or after() function. These functions returns the a reference of the wrapper, so after and before can be directly contacted at manageFixture() and other before() or after(). before() and after() expecting a lambda which has a reference of the fixture as parameter, so you can manipulate the value of it. If you want to use the fixture you have to use the wrapper with the () operator, to get a reference of the actual fixture. The before behavior will be called with the first () operator call at the wrapper for each test. The after behavior will be called after each test if the before behavior was used in this test.
In the example we use the before function to reset the integer vector to {1,2,3,4,5,6}

```cpp
auto ints = manageFixture<vector<int>>()
            .before([](vector<int>& intVector){intVector = {1,2,3,4,5,6};});

TestSuite suite = {
    ltest().addTest("manageFixture 1", [](int index){
        return ints().at(index);
    }, [](auto test){
        test.with(0).expect(1);
        test.with(1).expect(2);
        test.with(2).expect(3);
        test.with(3).expect(4);
        test.with(4).expect(5);
        test.with(5).expect(6);
        ints() = {9,8,7};
        test.with(0).expect(9);
        test.with(1).expect(8);
        test.with(2).expect(7);
    }),

    ltest().addTest("manageFixture 2", [](int index){
        return ints().at(index);
    }, [](auto test){
        test.with(0).expect(1);
        test.with(1).expect(2);
        test.with(2).expect(3);
        test.with(3).expect(4);
        test.with(4).expect(5);
        test.with(5).expect(6);
        ints() = {9,8,7};
        test.with(0).expect(9);
        test.with(1).expect(8);
        test.with(2).expect(7);
    }),
};
```

You have seen, that manageFixture can be called without parameter (no initial value for the fixture). But you can also give a initial value.

```cpp
auto ints = manageFixture<vector<int>>({1,2,3,4,5,6})
            .after([](vector<int>& vi){vi = {1,2,3,4,5,6};});
```

Most times you don't need to declare the template parameter of manageFixture(), if you don't need a implicit type conversion.

```cpp
auto counter = manageFixture(0)
    .before([](int& count){
        count++;
    })
    .after([](int& count){
        LTAssert::True(count < 6, "runs to often");
    });
```

But sometimes you do need to explicitly declare the template parameter, even if you don't need a conversion. For example if you want to use a non reference variable as parameter, its type is not public constructible or copyable. So you can handle this variable only as reference although it isn't one. Cout is a nice example for such a variable.   

```cpp
auto out = manageFixture<ostream&>(cout)
    .before([](ostream& outStream){outStream<<"before test"<<endl;})
    .after([](ostream& outStream){outStream<<"after test"<<endl;});
```

### Ignore

Sometimes you don't want to run a test, maybe it would need to much time or the test isnt finished. For this cases you can ignore a test or a set of tests. We implemented two ways to do so. First you can ignore directly before the declaration of the test with ignoreNext(). This function lets the next test be skipped. IgnoreNext can get a integer as parameter, which tells how many of the following tests should be ignored.

```cpp
TestSuite suite = {
    ltest().ignoreNext(),
    ltest().addTest("ignored1", [](){}),

    ltest().ignoreNext(2),
    ltest().addTest("ignored2", [](){}),
    ltest().addTest("ignored3", [](){}),

    ltest().addTest("will be executed", [](){})
};
```   
The second way is to explicitly say by name which test or set of tests should be ignored. You can ignore a single test, a list of tests or a complete suite. Actually the list of test names is also a TestSuite (or better the TestSuite is a list of strings) but more about that in the TestSuite chapter. The technical detail which is for you important is that ignore() and ignoreNext() have to return a string. This string is for all ignores the same. You mustn use this string for any testname. You can get the string with ltest().getIgnoreLabel(). In the current implementation the string is `"___LTEST::IGNORE___"`

```cpp
TestSuite suite1 = {
    ltest().addTest("test1", [](){}),
    ltest().addTest("test2", [](){})
};

TestSuite suite2 = {
    ltest().addTest("test3", [](){}),
    ltest().addTest("test4", [](){})
};

TestSuite suite3 = {
    ltest().addTest("test5", [](){}),
    ltest().addTest("test6", [](){})
};

int main(){
    ltest().ignore("test1");
    ltest().ignore({"test2", "test3"});
    ltest().ignore(suite3);
    ltest().run();
}
```   

### LTestMisuse 
It may happen that you make a mistake by the using of LTest. For example if you use a testname more than once. If that happens we throw a exception of the type LTestMisuse. This class inherits from logic_error. LTestMisuse is the only exception which could okkur within a test and wouldn't be catched by the framework.

## TestSuite
Like said before TestSuites are actually lists of strings or more specific a test suite is a list of test names. Their entries could be given by the result (and first parameter) of ltest().addTest(). The test-suite isn't needed to find executable tests. Our tests could be declared without a testsuite.

```cpp
auto test1 = ltest().addTest("test name 1", [](){});
string test2 = ltest().addTest("test name 2", [](){});

int main(){
    ltest().addTest("test name 3", [](){});
    ltest().run();
    return 0;
}
``` 

For us a suite is a way to simplify the declaration of multiple tests outside of a function and to group tests to work with them. So our test-suites could be created without creating new test-cases.

```cpp
TestSuite suite = {"test1", "test2", "test3"};
```
These suites could be used to ignore or run a group of tests. A test dosnt know about a the test-suites and could be part of many suites.

```cpp
TestSuite suite = {"test1", "test2", "test3"};

int main(){
    ltest().ignore(suite);
    ltest().ignore({"test1", "test2"});
    ltest().run(suite);
    ltest().run({"test1", "test2"});
    return 0;
}
```

## Run Test
To execute your tests you simply have to call ltest().run() or ltest().runTests(). The difference between these two functions is that run() also generates the output and clears the result set, while runTests() only executes the test-cases and collects the results. So you could call runTests() in a loop and print the output later. Both functions returns a instance of TestResultSet (more about this in chapter ResultObject). Like said in previous chapters, you can use these functions for all tests, one specific test or a set of tests. when you run more than one test (test-suite) you can also add force() which says that LTest should force the execution of the tests, which means that ignored tests should also be executed. Optional you can define the stream and the format for the result output in ltest().run(). More about the printing and output in the chapter Result printing. The following code shows the current interface for run() and runTests().

```cpp
TestResultSet run();
TestResultSet run(string test);
TestResultSet run(TestSuite testsuite);
TestResultSet run(initializer_list<string> testsuite);
TestResultSet runTests();
TestResultSet runTest(const string test);
TestResultSet runTests(const TestSuite testsuite);
TestResultSet runTests(const initializer_list<string> testsuite);
```

Optional parameters can added with the following functions:
```cpp
LTest outstream(std::ostream& os);
LTest format(Format f);
LTest force();
LTest threads(unsigned int i);
```

With each option function, you get a new LTest instance with the added option. You can not and should not assign this instance to a variable. The global ltest instance will not be changed so that the options are only setted for the current statement. For example:
```cpp
ltest().threads(4).run(); //parallel with 4 threads
ltest().run(); //seriell

//run test1 and test2 even if ignored
ltest().force().run({"test1", "test2"}); 

//run test1 and test2 in 2 threads, even if they are ignored
ltest().force().threads(2).run({"test1", "test2"}); 

//prints as XML to default outputstream (cout)
ltest().format(Format::Xml).run();

//prints as default format (Text) to file
std::ofstream txtfile("file.txt");
ltest().outstream(txtfile).run();
xmlfile.close();

//prints as xml to file
std::ofstream xmlfile("file.xml");
ltest().outstream(xmlfile).format(Format::Xml).run();
xmlfile.close();
```

### Parallel Execution
You have seen, that you can set a option _threads(unsigned int)_ . With this option you can specify weither or not the tests should be executed parallel. With the parameter you have to say how many threads should be used. If the threads option is seted, the setted **StreamCapturing (setStreamCaptureMode) will be deactivated**.
If your tests use managedFixtures you have not to worry. The ManagedFixture will also manage the mutex.lock() for you.

## Test Output
### TestResultSet
If you call run(), runTests() or getResultSet() you get the current TestResultSet (the result set of LTest can be reseted by calling clearResultSet()). TestResultSet is a other name for ```ResultSet<TestResult>```. The ResultSet template inherits from ```std::list<shared_ptr<ResultType>>``` and can be instantiated for the ResultTypes which are:

* TestResultIgnored
* TestResultOK
* TestResultFailed
* TestResultAborted

and for their base class TestResult. Each result-type represents a possible outcome of a test. More about the result object in the chapter TestResult. Each template instance of ResultSet can be converted to a other template instance of ResultSet. This can happen implicite by the type conversion constructor or by calling one of the following functions:

* getIgnores()
* getOK()
* getFails()
* getAborts()

Each conversion will automatically filter the original list, so that the result list is valid. For example, if you assign a ```ResultSet<TestResult>``` to a ```ResultSet<TestResultIgnored>``` you will get only a list (ResultSet) of TestResultIgnored. Or if you assign a ```ResultSet<TestResultIgnored>``` with 12 entries to a ```ResultSet<TestResultOK>``` you get a list with zero entries, because the conversion will filter entries which are not TestResultOK. But if you assign any ResultSet to ```ResultSet<TestResult>``` (TestResultSet) the whole list will remain because each ResultType is a TestResult. Additional to the conversion filter you can use ```getSubSet(function<bool(shared_ptr<ResultType>)> pred)``` to filter the ResultSet. This function dont change the ResultSet type. So if you call getSubSet() on ```ResultSet<TestResultOK>``` you will get a ```ResultSet<TestResultOK>```. The parameter of the predicate for getSubSet() is a shared pointer of the ResultType which specialize ResultSet. For Example if you call getSubSet() on ```ResultSet<TestResultOK>``` the predicate parameter should be ```shared_ptr<TestResultOK>```.

```cpp
/**
 * Example describing how to programmatically access the test results
 * *** Important note: ***
 * If you try to export your test results into another format instead (e.g. JSON, YAML),
 * have a look at OutputFormat/OutputFormat.h, OutputFormatBase<ResultSetType> or the example XmlOutput.h.
 */
int main() {
    TestResultSet result = ltest().run(); // lets run all our added tests and retrieve the TestResultSet (= Basically a list of TestResult objects)

    // how to filter on test state
    // you can use this type wrapping syntax to filter on Ok/Failed/Aborted/Ingnored tests (see TestResult with it's subtypes for details)
    ResultSet<TestResultFailed> failedTests(result);

    // or you can just use the predefined filter methods doing the same
    auto failedTests2 = result.getFails();
    LTAssert::Equal(failedTests,failedTests2);

    // now lets observe how we can even select further on our TestResultSet

    auto filterSlowTests = [&DELAY](shared_ptr<TestResult> currentTestResult) -> bool {
        double executionTimeInSeconds = currentTestResult -> get_time_taken();
        double executionTimeInMillSec = executionTimeInSeconds * 1000;
        return  executionTimeInMillSec > DELAY;
    };

    TestResultSet slowTests = result.getSubSet(filterSlowTests); // retrieves all tests which took longer than DELAY seconds
    std::cout << slowTests.out() << endl;   // output the slow tests
    return 0;
}
```

You can access the elements of ResultSet in the same way as you can access elements in a ```std::list<>```. The elements are ```shared_ptr<>``` of the result elements. You can dereference them like c-style pointer.

### TestResult
Like said before, you can access the test-results by iterating over a ResultSet.
```cpp
auto resultset = ltest().run();
for(auto ptr : resultset.getAborts()){
    string name = ptr->get_testname();
}
```

To repeat here are the possible result types and their base class

* TestResult
* TestResultIgnored
* TestResultOK
* TestResultFailed
* TestResultAborted

Each result provides the following functions:

| Function           | Result                | Description |
| ------------------ |-----------------------| -------------|
| get_state          | ```TestState```             | returns the state of of the test. Could be one of TestState::OK, TestState::FAILED, TestState::ABORTED, TestState::IGNORED |
| get_time_taken     | ```double```                | returns a double value, representing the test execution time in seconds |
| get_output_mapping | ```map<ostream*, string>``` | returns a map of outputs captured by ltest().setStreamCaptureMode(). more about that in the chapter Muting Streams    |
| get_system_out     | ```std::string```           | returns the value of get_output_mapping() for &cout, or if the map hasn't a &cout as key it returns a empty string    |
| get_system_err     | ```std::string```           | returns the value of get_output_mapping() for &cerr, or if the map hasn't a &cerr as key it returns a empty string    |
| get_testname       | ```std::string```           | returns the name of the test   |


In addition TestResultFailed and TestResultAborted provides string getMessage(). 

### Result printing
Currently we provide two formats for your test result output. First a text table which is a simple human readable format. Second a XML format (xunit) which can be readed by eclipse and jenkins. 

| format parameter | formating class | description | 
| ---------------- | --------------- | ----------- |
|Format::Text      |TextOutput       | prints a human readable text table |
|Format::Xml       |XmlOutput        | prints a xml readable for eclipse and jenkins |

The output itself can created in two ways. 
By using the ltest().run() method to execute your tests. this method will by default print your test-results as with Format::Text to cout. But you can change this default behavior by adding options.

```cpp
ofstream outStream("location/file.xml");
ltest().outstream(outStream).format(Format::Xml).run();
outStream.close();
```

A other way to print your results is by calling the out() function an a ResultSet. Out will return a string which can be printed to any stream.
```cpp
ofstream outStream("location/file.txt");
TestResultSet result = ltest().run();
outStream << result.out(Format::Text);
outStream.close();

//Format::Text is default for out()
cout << result.out();
```

### Muting Streams

Finally, when writing test code, sometimes you may use simple output statements <code>(cout, cerr, clog)</code> to get a first impression of your code's output or as a simple debug technique.
We anticipated that, knowing that sometimes you need capabilities to restrict or even mute the emitted std streams. We also needed to be able to intercept this output and maybe provide it for programmatic access or in different test output forms (e.g. xml). 
So we created the method <code>ltest().setStreamCaptureMode(stream, mode)</code> which lets you decide on which streams should be muted and which not. For instance, if you only want to see the <code>std::cout</code> output from failed tests but all output to <code>std::cerr</code> and nothing from <code>std::clog</code>, you can add the following statements before running your tests:
```cpp
ltest().setStreamCaptureMode(cout, CaptureMode::FAIL);
ltest().setStreamCaptureMode(cerr, CaptureMode::EVERYTHING);
ltest().setStreamCaptureMode(clog, CaptureMode::NONE);
```
As a default, the following mute streams properties are used:

| stream | mute mode | description | 
| ------ | --------- | ----------- |
|cout      |CaptureMode::FAIL       | STDOUT of only failed tests will be printed out |
|cerr      |CaptureMode::FAIL       | STDERR of only failed tests will be printed out |
|clog      |Not muted       | Can be used to print out even for infinite running tests |

The last entry of the table means that clog is not intercepted by default of your framework. You can do this by adding a <code>setStreamCaptureMode(clog, CaptureMode::\<insert-your-verbosity-level-here\>)</code>. But not intercepting it means, that you can use clog to print out things during the test, even if a test will be running in an infinte loop. **Using cout and cerr, you will not get any output in this case** because we intercept the output to provide it automatically. 

Since version 2 of LTest, captured streams will be printed to the same stream to which run() will print(). In version 1 the captured streams print to their originals. You can remove a capturing with the mode CaptureMode::DIRECTOUT.

| mute mode | description | 
| --------- | ----------- |
|CaptureMode::EVERYTHING  | everything will be captured and with testname printed to the run() output |
|CaptureMode::FAIL       | only fails will be captured and with testname printed to the run() output |
|CaptureMode::NONE       | stream input will neither be printed to their original destination nor to the run() output |
|CaptureMode::DIRECTOUT  | stream input will be printed to their original destination |

Note: the printing to the run() output stream is actually a task of the output format so we provide only captured information for the Format class. So the Format class cann only print informations if we have captured these with CaptureMode::EVERYTHING or CaptureMode::FAIL.

Note: in parallel execution the capturing is deactivated.