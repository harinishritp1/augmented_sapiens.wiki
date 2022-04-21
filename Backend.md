The backend is a **Flask Application** having two nodes: rest and worker deployed on Heroku. These nodes communicate via **CloudAMQP** messaging queue. The data is made persistent using **PostgreSQL**.

## Flask application

<img width="900" alt="image" src="https://user-images.githubusercontent.com/56473694/164569370-25494923-f90b-47df-9ef4-f5d6e2f99a3d.png">

## Messaging: CloudAMQP

<img width="900" alt="image" src="https://user-images.githubusercontent.com/56473694/164569462-76ad69de-51db-4529-9908-54cf33020f04.png">

## Data persistence: Heroku Postgres 

<img width="900" alt="image" src="https://user-images.githubusercontent.com/56473694/164569476-66c7a3c5-029f-466a-8417-d102fdedbe0c.png">
