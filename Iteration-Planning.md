## Iteration Planning
Iteration  | Sprint period    | Velocity(predicted)   | Velocity(actual)
------------- | ------------- | ----------------------| ---------------|
1  | 3/24 - 3/30 | 10 | 12  
2  | 3/31 - 4/6 | 12 | In progress | 
3  | 4/7 - 4/13 | 12 | Yet to start |
4  | 4/14 - 4/20 | 12 | Yet to start |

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
In this iteration, we would set up Unity environment and import necessary packages. In the frontend, Users should be able to confirm their location before raising a service request. In the backend, Api endpoint should be able to update the priority of the maintenance request in the database. It should be able to update the status of the maintenance request in the database. <br><br>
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
Currently, we are done with one iteration and will require three more to complete our current backlog. Our first iteration had a velocity of 10 points, but we actually ended up working with velocity of 12 points. We plan to continue this velocity through the future iterations. We are done major components of frontend and backend and currently need to host the API's on Heroku and start with testing and monitoring the endpoints.