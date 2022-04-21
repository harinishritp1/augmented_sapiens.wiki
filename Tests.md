We have used pytest to run our test cases.
```bat
pytest \test_files\test_unittest.py
pytest \test_files\test_usingmock.py
pytest \test_files\test_integration.py
```
## Unit Tests
**test_unittest.py** - We have written four unit tests for checking the functionality of our inbuilt method which analyzes the priority of the maintenance request. The first test checks if the expected result is a not null value. The rest tests check if for a given input the output is same as the expected value. All test cases pass.

## Mock Tests
**test_usingmock.py** - We have written a mock test using python mock patch to test the functionality of analyze priority. All test cases pass.

## Integration Tests  
**test_integration.py** - We have written two test cases to test communication between the Rest API, Messaging Queue, and the Worker API. The first test mocks components of Rest's "createticket" method to verify that messages are being passed to the Messaging Queue when tickets are initially created. The second test verifies that when the Messaging Queue receives new data, the Worker API updates the database with the priority of the ticket based on the output from the inbuilt analyzer.

## Acceptance Tests 
User: <br>
|  Description| User Acceptance |
| --- | --- |
|[Users should be able to click a picture and raise a service request](https://www.pivotaltracker.com/story/show/181603220) | :heavy_check_mark: | <br>
|[Users should be able to view the user and admin login on the mobile app](https://www.pivotaltracker.com/story/show/181684917)  | :heavy_check_mark: | <br>
|[Users should be able to change the color of the markers indicating the category of the problem while raising the service request](https://www.pivotaltracker.com/story/show/181603222)| :heavy_check_mark: |<br>
|[Users should be able to describe the problem while raising the service request.](https://www.pivotaltracker.com/story/show/181603225)|:heavy_check_mark:|