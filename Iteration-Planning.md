## Iteration Planning
Iteration  | Sprint period    | Velocity(predicted)   | Velocity(actual)
------------- | ------------- | ----------------------| ---------------|
1  | 3/24 - 3/30 | 10 | 12  
2  | 3/31 - 4/6 | 12 | 12 | 
3  | 4/7 - 4/13 | 12 | 12 |
4  | 4/14 - 4/20 | 12 | In progress |

## Iteration 1 
Users can click a picture and raise a service request. Api endpoint should be able to store the maintenance request in the database and should be able to fetch all maintenance requests from the database. Also, Api endpoint should be able to insert a request in rabbitMQ as soon as a new maintenance request is raised. <br><br>
Velocity -12 Points <br>
User Story Links : <br>
https://www.pivotaltracker.com/story/show/181603229 <br>
https://www.pivotaltracker.com/story/show/181603232 <br>
https://www.pivotaltracker.com/story/show/181603220 <br>
https://www.pivotaltracker.com/story/show/181603237 <br>
Burndown chart : https://www.pivotaltracker.com/charts/v2/projects/2558990/burnup

## Iteration 2 
We setup PostgreSQL database. On the frontend side, Users should be able to view the user and admin login on the mobile app. In the backend, the Api endpoint should be able to process the request received from rabbitMQ. It should be able to analyze the priority of the maintenance request based on the request category and description. <br><br>
Velocity -12 Points <br>
User Story Links :  <br>
https://www.pivotaltracker.com/story/show/181684917 <br>
https://www.pivotaltracker.com/story/show/181603239 <br>
https://www.pivotaltracker.com/story/show/181603247 <br>
https://www.pivotaltracker.com/story/show/181684935 <br>

## Iteration 3 : 
In this iteration, we would set up Unity environment and import necessary packages. In the frontend, Users should be able to confirm their location before raising a service request. In the backend, Api endpoint should be able to update the priority of the maintenance request in the database. It should be able to update the status of the maintenance request in the database.
We have also worked on creating test cases for the application. <br>
Unit testing - We have written 2 unit tests to test our main function which is the analyze_priority function. The first function checks if for given input values, the function returns a non-null character. This test passed. The second unit test checks if the function is performing the logic correctly. It checks if, for a given input, the actual output is the same as expected. This test case also passed.<br>
Mock testing - We have written a test case which mocks the expected value for the analyze priority function and runs the test. This test passed. <br>
Integration testing - We have written two test cases to test communication between the Rest API, Messaging Queue, and Worker API. The first test mocks components of Rest's "createticket" method to verify that messages are being passed to the Messaging Queue when tickets are created. The second test verifies that when the Messaging Queue recieves new data, the Worker API updates the database with a priority data. This test currently fails due to a trivial problem with passing in a mocked object. It should be fixed soon. <br><br>
Velocity -12 Points <br>
User Story Links : <br>
https://www.pivotaltracker.com/story/show/181684939 <br>
https://www.pivotaltracker.com/story/show/181603244 <br>
https://www.pivotaltracker.com/story/show/181603242 <br>
https://www.pivotaltracker.com/story/show/181603227 <br> 

## Iteration 4 :
In our last iteration, we would be doing 4 stories as the previous ones. Admins should be able to view all active service requests. They should be able to update the status of the maintenance request from Open to In progress or Closed. Users should be able to change the color of the markers indicating the category of the problem while raising the service request. They should be able to describe the problem while raising the service request. <br><br>
Velocity -12 Points <br>
User Story Links :  <br>
https://www.pivotaltracker.com/story/show/181684922 <br>
https://www.pivotaltracker.com/story/show/181684923 <br>
https://www.pivotaltracker.com/story/show/181603225 <br>
https://www.pivotaltracker.com/story/show/181603222 <br><br>

[![Screenshot-2022-03-31-at-6-18-05-PM.png](https://i.postimg.cc/SxhqRjGj/Screenshot-2022-03-31-at-6-18-05-PM.png)](https://postimg.cc/GHq6SLV1)

## Project Expectations
Currently, we are done with three iterations and will require one more to complete our current backlog. Our first iteration had a velocity of 10 points, but we actually ended up working with velocity of 12 points. We plan to continue this velocity through the future iterations. We are done major components of frontend and backend and currently need to complete integration testing and automating tests using GitHub actions and monitoring the endpoints.