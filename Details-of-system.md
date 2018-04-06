## What is your project all about? What are you trying to achieve?
Our final goal for our project is to build a recipe sharing forum. In this website, each people can create their own recipe and share with others, furthermore, user can have their pantry and search what recipe will suit their pantry better then they don't need to go out and buy more ingredients! Also, sometimes you probably just don't any idea about what should you cook for dinner, this function will solve your troubles by listing other recipe which can make by ingredients in your pantry.

## What technologies are you using? 
We use django as our website's framework and cassandra as our database. The reason that we choose django is because we can use python to develop this website, and most of us are familiar with python. We will also use node.js in the middle to control some event!

## How are you deploying your system? 
First, we deployed our website on pythonanywhere, but since we changed our database from sqlite to cassandra. Pythonanywhere wasn't a proper environment for us anymore, so we migrate our code into aws ec2 service! We create an instance in aws and start to deploy our website there. In aws, we set up the django environment first, then we set up cassandra as well and we connect them together.

## What design decisions have you made? 
The most important decisions we had made so far is what kinds of framework should we use and which database should we choose in this project. For design part, we just decide what should we implement for a recipe sharing forum, and we didn't finish a lot yet, so we almost implement all the things now. However, I believe we'll meet more trade off in the future and we'll need to make a lot of design decisions then.

## What processes are you using to coordinate your team? 
We usually use slack to coordinate our team, because this is more easier than using just pivotal tracker and left all the comment there. But we also use pivotal tracker to record what should we do after discussion and assign task to different person. So far, everyone in our group have done their part really well, we guess we will follow this step to the end.

## How is work distributed across the team? Who is doing what for each iteration?
Generally, Chih-wei and Chi are mainly doing the back-end stuff, like setting up the django or cassandra. On the other hand, Yi-chen and Xion-len are working on front-end part, like design the login page or the home page for our website. However, in each iteration, we will still discuss what should we do again, maybe Chih-wei and Chi will cover front-end a little bit and sometimes Yi-chen and Xion-len will help building the back-end task. Actaully, who is doing what for each iteration really depend on what is the main goal of the project in that iteration.