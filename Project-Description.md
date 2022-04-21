# Project Description

## What is your project all about?
We are developing an Augmented Reality maintenance application where users can raise service tickets on their phones by tagging objects (using virtual markers), clicking its picture and submitting a request. The admin team can view all the active maintenance requests and update their status accordingly. The requests are prioritized based on semantic analysis using a custom-built analyzer.

## What are you trying to achieve?
We aim to simplify and quicken the process of fixing maintenance issues. Many times, in large offices or warehouses, it gets difficult to identify which item is faulty and where it is located. Our app assists the maintenance team to identify the exact location of the faulty item and helps them order replacement parts beforehand through virtual anchors placed using Augmented Reality.

## What technologies are you using?
The frontend uses the Unity game engine to develop a mobile application while employing the ARFoundation SDK (a Unity abstraction for the android-based ARCore). The backend is a Flask Application having two nodes: rest and worker deployed on Heroku. These nodes communicate via CloudAMQP messaging queue. The data is made persistent using PostgreSQL.

## How are you deploying your system?
Our system is deployed on Heroku using a combination of Heroku for automated Continuous Deployment and Github actions for Continuous Integration of build/test runs. New Relic APM is used for production monitoring.

## What design decisions have you made?
- Use case for a Data Collector: We collect the description of the service request, a picture illustrating the issue (marked by a virtual anchor), and the user's location as coordinates captured by our app via their device's GPS. <br>
- Use case for Data Storage: The collected data is made persistent using PostgreSQL. <br>
- Use case for the Data Analyzer: The requests are prioritized based on semantic analysis using a custom-built analyzer. The analyzer uses the marker color and description provided by the user to sort the requests and fetch the ones needing immediate action on priority.
