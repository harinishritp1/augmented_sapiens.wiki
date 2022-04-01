## Iteration Planning
Iteration  | Sprint period    | Velocity(predicted)   | Velocity(actual)
------------- | ------------- | ----------------------| ---------------|
1  | 3/24 - 3/30 | 10 | 12  
2  | 3/31 - 4/6 | 12 | In progress | 
3  | 4/7 - 4/13 | 12 | Yet to start |
4  | 4/14 - 4/20 | 12 | Yet to start |

## Iteration 1 
Users can click a picture and raise a service request. Api endpoint will fetch all the maintenance requests from the database and inserts a request in rabbitMQ as soon as a new maintenance request is raised. It will then store the maintenance request in the database. <br><br>
Velocity -12 Points <br>
User Story Link : <br>
https://www.pivotaltracker.com/story/show/181603229 <br>
https://www.pivotaltracker.com/story/show/181603232 <br>
https://www.pivotaltracker.com/story/show/181603220 <br>
https://www.pivotaltracker.com/story/show/181603237 <br>
Burndown chart : https://www.pivotaltracker.com/charts/v2/projects/2558990/burnup
## Iteration 2 
We setup PostgreSQL database. Api endpoint should be able to process the request received from rabbitMQ.Api endpoint should be able to analyze the priority of the maintenance request based on the request category and description. On the frontend side , Users should be able to view the user and admin login on the mobile app
Set up  <br><br>
Velocity -12 Points <br>
User Story Link :  <br>
https://www.pivotaltracker.com/story/show/181684917 <br>
https://www.pivotaltracker.com/story/show/181603239 <br>
https://www.pivotaltracker.com/story/show/181603247 <br>
https://www.pivotaltracker.com/story/show/181684935 <br>
## Iteration 3 : 
In this iteration , we would set up Unity environment and import necessary packages. API endpoint should be able to update the status of the maintenance request in the database.Api endpoint should be able to update the priority of the maintenance request in the database.Users should be able to confirm their location before raising a service request.
. <br><br>
Velocity -12 Points <br>
User Story Link : <br>
https://www.pivotaltracker.com/story/show/181684939 <br>
https://www.pivotaltracker.com/story/show/181603244 <br>
https://www.pivotaltracker.com/story/show/181603242 <br>
https://www.pivotaltracker.com/story/show/181603227 <br> 
## Iteration 4 :
In our last iteration , we would be doing 4 stories as the previous ones.
Admins should be able to update the status of the maintenance request from Open to In progress or Closed.Admins should be able to view all active service requests.Users should be able to describe the problem while raising the service request.Users should be able to change the color of the markers indicating the category of the problem while raising the service request
. <br><br>
Velocity -12 Points <br>
User Story Link :  <br>
https://www.pivotaltracker.com/story/show/181684922 <br>
https://www.pivotaltracker.com/story/show/181684923 <br>
https://www.pivotaltracker.com/story/show/181603225 <br>
https://www.pivotaltracker.com/story/show/181603222 <br>
[![Screenshot-2022-03-31-at-6-18-05-PM.png](https://i.postimg.cc/SxhqRjGj/Screenshot-2022-03-31-at-6-18-05-PM.png)](https://postimg.cc/GHq6SLV1)