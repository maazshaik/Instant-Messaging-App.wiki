### What is your project all about? What are you trying to achieve?

In this project we are building a chat application that will be hosted on cloud. Users can login to the chat application to send and receive messages.

### What technologies are you using?

In this project we plan to use the below tech stack
Frontend: React, HTML, CSS,
Backend: Python, Node.js, Javascript
Database: Redis key-value, Postgres SQL

### How are you deploying your system?
Currently we have deployed the system on Heroku. If GCP credits are available then we plan on creating a docker image of the application and deploying it on a GKE cluster.

### What design decisions have you made?
To achieve the basic features of the chat application we plan on using a pub/sub model combined with web-sockets that facilitate the communication between the client and server. To store the chat data we have plan to use the Redis key-value store.

### What processes are you using to coordinate your team?
Our team meets weekly to discuss the tasks for the week. These tasks are then translated to user stories in the pivotal app. The progress of these user stories are then tracked using the pivotal app. After completing the user story, the author requests for a peer review of the user story before moving it to Finish state. 

### How is work distributed across the team? Who is doing what for each iteration?
We have put all the user stories in Icebox. When the team member finishes one of the assigned user-stories, they can pick up user stories from the Icebox. This is discussed during the weekly meeting and tasks are distributed among the team members. For this current iteration below tasks are done by each team member.

* Abhinav: Creating a user chat homepage
* Dhrumil: Establishing two way communication 
* Maaz: Analyzing existing system design for chat applications 
* Sana: Building Login Authentication Module
* Shaily: Setting up and establishing database connections
* Nikitha: User Stories Management and Iteration Planning