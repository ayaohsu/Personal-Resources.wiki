### Why TDD  
Buggy software results:  
- Slow down the new feature development  
- Low confidence on deploying  
- Unhappy customers due to low quality software and slipped delivery  
- Simply put, it can hurt the business  


Solutions: Multi-layer safety nets:  
- First: a suite of automated unit tests    


### Overview of TDD & Unit Testing  

 Level of testing:  
- Unit Testing - Testing at the function level  
- Component Testing - Testing at the library and complied binary level  
- System Testing - Test external interfaces of a system or sub-systems  
- Performance Testing - To verify timing and resource usages are acceptable  

Unit Testing Specifics  
- Tests individual functions  
- A test should be written for each test case for a function (all positive and negative test cases)  
- Groups of tests can be combined into test suites for better organization  
- Executes in the dev rather than the prod  
- Execution of the tests should be automated  

Common structure of a unit test:  
```
def test_str_length():
  testStr = "a"               # Setup  
  result = str_len(testStr)   # Action
  assert result == 1          # Assert
``` 

Good practice:  
Write a small bit of test, and then the associated production code, and then test, code, etc. Do not write all the tests or production code at once.  

Benefits:  
1. Gives you confidence to change the code.  
2. Gives you immediate feedback.  
3. Documents what the code is doing.  
4. Drives good object oriented design.  

Three phases:  
- RED: Write a failing unit test  
- GREEN: Write just enough production code to make that test pass  
- REFACTOR: Refactor the unit test and the production code to make it clean  
- Repeat the three phases until completed  

### PyTest Overview
PyTest provides the ability to create Tests, Test Modules, and Test Fixtures.  
Tests: Python functions with "test" and the beginning of the function name.  
