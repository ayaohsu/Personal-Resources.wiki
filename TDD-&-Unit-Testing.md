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

Practice:  
Write a small bit of test, and then the associated production code, and then test, code, etc. Do not write all the tests or production code at once.  