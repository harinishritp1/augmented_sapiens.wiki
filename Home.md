# Project name: Augmented Sapiens 
## Project Description: 
An Augmented Reality maintenance system where users can raise service requests by tagging objects (using virtual markers) and clicking its picture for the admin team to analyze and fix.

### Developers: 
- Rajshekar G S - rajshekar.gudasubhash@colorado.edu
- Saumya Bansal - saba6167@colorado.edu
- Harini Thorali - hath3708@colorado.edu
- Aidan Bolton - aibo2813@colorado.edu

### Pivotal Tracker: 
URL: https://www.pivotaltracker.com/n/projects/2558990 

### Heroku: 
URL: https://dashboard.heroku.com/pipelines/2f38c4f0-ec70-4766-b7f9-a8f9b510dd48

Staging: https://augmentedsapiens-staging.herokuapp.com/ 

Prod: https://augmentedsapiens-prod.herokuapp.com/

### Homework 7 progress 
We are done with the major part of our work on both the frontend and backend sides covering the categories mentioned in the rubric.
The wiki pages have more information about our work in every iteration. As part of Homework 7, we have expanded our work on including tests. <br>
As part of Homework 7: <br>
We have worked on the following: <br>
Unit testing - We have written 2 unit tests to test our main function which is the analyze_priority function. The first function checks if for given input values, the function returns a non-null character. This test passed. The second unit test checks if the function is performing the logic correctly. It checks if, for a given input, the actual output is the same as expected. This test case also passed. <br>
Mock testing - We have written a test case that mocks the expected value for the analyze priority function and runs the test. This test passed. <br>
Integration testing - We have written two test cases to test communication between the Rest API, Messaging Queue, and Worker API. The first test mocks components of Rest's "createticket" method to verify that messages are being passed to the Messaging Queue when tickets are created. The second test verifies that when the Messaging Queue receives new data, the Worker API updates the database with priority data. This test currently fails due to a trivial problem with passing in a mocked object. It should be fixed soon. <br>
Here's a summary of what we have done according to the rubric: <br>
[DONE] Web application, basic form, reporting <br>
[DONE] Data collection <br>
[DONE] Data analyzer <br>
[DONE] Unit tests <br>
[DONE] Data persistence of any datastore <br>
[DONE] Rest collaboration internal or API endpoint <br>
[DONE] Product environment <br>
[IN PROGRESS] Integration tests <br>
[DONE] Using mock objects or any test doubles <br>
[IN PROGRESS] Continuous integration <br>
[IN PROGRESS] Production monitoring + instrumenting <br>
[NOT STARTED] Acceptance tests <br>
[DONE] Event collaboration messaging <br>
[DONE] Continuous delivery <br>