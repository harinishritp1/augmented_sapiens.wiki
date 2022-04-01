# Project Information

## What is your project all about?
We are building an Augmented Reality maintenance system where users can raise service requests on their phones by tagging objects (using virtual markers), clicking its picture and raising a maintenance request for the admin team to fix. The admin team can view all the active maintenance requests and update their status. The requests are prioritized for immediate action using an inbuilt analyzer.

## What are you trying to achieve?
We want to simplify the process of raising and fixing maintenance issues. Many times, in large offices or warehouses, it gets difficult to identify which item is faulty and where it is located. Our app will help the maintenance team to identify the exact location of faulty item and help them order replacement parts beforehand by capturing pictures using Augmented Reality.

## What technologies are you using?
The frontend uses Unity to develop mobile application while the backend is a Flask Application deployed on Heroku. The data is made persistent using PostgreSQL.

## How are you deploying your system?
Our system is deployed on Heroku using a combination of Heroku for automated Continuous Deployment and Github actions for Continuous Integration of build/test runs.

## What design decisions have you made?
Use case for a Data Collector: We collect the description of the service request, a picture illustrating the issue (marked by a virtual anchor), and the user's location as coordinates captured via the GPS on the Unity app on their smartphone. <br>
Use case for Data Storage:
Use case for the Data Analyzer: 