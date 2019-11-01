# Heroku Deployment
## Introduction
Heroku is a free platform where we can deploy our web application and generate a puplic URL. This URL can be used as a normal web URL so that we can use it to show our project to other people.

## Task
In this assignment we have to deploy the Assignment 9 to heroku platform.

## Procedure
In order to perform this task we have to first download the heroku CLI. Use the following link to download the heroku CLI. Sign up on Heroku and create a new app.

![](https://github.com/srkhvx/ASE/blob/ICP-10/Heroku.JPG)
Enter your application name and details:
![](https://user-images.githubusercontent.com/44099157/68005103-275da380-fc42-11e9-9211-b0f7e79950e4.JPG)
Now application is created at Heroku.
![](https://github.com/srkhvx/ASE/blob/ICP-10/Heroku.JPG)

Now lets download the Heroku CLI:
![](https://user-images.githubusercontent.com/44099157/68005104-275da380-fc42-11e9-928f-f47d1af0cd2e.JPG)

Now lets start with our project:
Run the following command to make the empty local git repository in the folder.
_**git init**_

![](https://github.com/srkhvx/ASE/blob/ICP-10/init.JPG)

After running this command run the following command to push all the files in the repository.

_**git add .**_

![](https://github.com/srkhvx/ASE/blob/ICP-10/add..JPG)

You have to login the heroku through cmd. For this run the following command
_**heroku login --interactive (ask the user login credentials inside the command prompt)**_

![](https://github.com/srkhvx/ASE/blob/ICP-10/herokuLogin.JPG)

To run the app on heroku we have to add one more file in the project by the name of _**"Procfile"**_.
Write the following line in the Procfile.

_**web: node app.js**_

![](https://user-images.githubusercontent.com/44099157/68005111-27f63a00-fc42-11e9-9414-bd622839d94d.JPG)

Also make some changes in the .js file so that heroku can easily pick up the port to run the application.

![](https://user-images.githubusercontent.com/44099157/68005110-275da380-fc42-11e9-8ba1-12242f6e7fbc.JPG)

After making these changes go back to the command prompt and run the following command.

_**heroku git:remote -a app-name**_

![](https://github.com/srkhvx/ASE/blob/ICP-10/manzareh.JPG)

After this it will generate a link.


After this line run the final command.

_**git push heroku master**_

![](https://github.com/srkhvx/ASE/blob/ICP-10/master.JPG)

Once the process is completed go to the heroku dashboard and click on the app to run it.

My application runs on the following link.

_**https://manzareh.herokuapp.com/**_
