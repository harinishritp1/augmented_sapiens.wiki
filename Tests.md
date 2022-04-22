We have used pytest to run our test cases. The test suite can be executed using [Github Actions Workflow](https://github.com/harinishritp1/augmented_sapiens/actions/workflows/test.yml):

```bat
pytest \test_files\test_unittest.py
pytest \test_files\test_usingmock.py
pytest \test_files\test_integration.py
```
<img width="900" alt="image" src="https://user-images.githubusercontent.com/56473694/164569701-609d0737-7400-4b5f-9dd0-9ad30732340b.png">

## Unit Tests
[test_unittest.py](https://github.com/harinishritp1/augmented_sapiens/blob/main/test_files/test_unittests.py) - We have written four unit tests for checking the functionality of our custom-built method which analyzes the priority of the maintenance request. The first test checks if the expected result is a not null value. Rest of the tests check if for a given input the output is same as the expected value. All test cases pass.

## Mock Tests
[test_usingmock.py](https://github.com/harinishritp1/augmented_sapiens/blob/main/test_files/test_usingmock.py) - We have written a mock test using python mock patch to test the functionality of analyze priority method. All test cases pass.

<img width="900" alt="image" src="https://user-images.githubusercontent.com/56473694/164569737-e6ce1eb9-c260-4680-be36-0858e1cf56e5.png">

## Integration Tests  
[test_integration.py](https://github.com/harinishritp1/augmented_sapiens/blob/main/test_files/test_integration.py) - We have written two test cases to test communication between the Rest API, Messaging Queue, and the Worker API. The first test mocks components of Rest's "createticket" method to verify that messages are being passed to the Messaging Queue when the tickets are initially created. The second test verifies that after the Messaging Queue receives new data, the Worker API successfully updates the priority of the ticket in the the database based on the output from the custom-built analyzer. All test cases pass.

<img width="900" alt="image" src="https://user-images.githubusercontent.com/56473694/164569767-a87ca2c7-c1fb-4bd6-90f9-ae64b361ad11.png">

## Acceptance Tests 
User: Anshuman Krishnakumar (Software Engineer, Cisco) <br>
|  Description| User Acceptance |
| --- | --- |
|[Users should be able to view the user and admin login on the mobile app](https://www.pivotaltracker.com/story/show/181684917)| :heavy_check_mark:| <br>
|[Users should be able to click a picture and raise a service request](https://www.pivotaltracker.com/story/show/181603220)| :heavy_check_mark:| <br>
|[Users should be able to change the color of the markers indicating the category of the problem while raising the service request](https://www.pivotaltracker.com/story/show/181603222)|:heavy_check_mark:|<br>
|[Users should be able to describe the problem while raising the service request.](https://www.pivotaltracker.com/story/show/181603225)|:heavy_check_mark:|
|[Users should be able to confirm their location before raising a service request.](https://www.pivotaltracker.com/n/projects/2558990/stories/181603227)|:heavy_check_mark:| <br>
|[Admins should be able to view all active service requests](https://www.pivotaltracker.com/n/projects/2558990/stories/181684923)|:heavy_check_mark:| <br>
|[Admins should be able to update the status of the maintenance request from Open to In progress or Closed](https://www.pivotaltracker.com/n/projects/2558990/stories/181684922)|:heavy_check_mark:|




