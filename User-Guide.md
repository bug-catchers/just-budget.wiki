# Installing & Deploying The Web Application Locally

1. To run this application on your own computer, you will first need to install [Meteor](https://www.meteor.com/developers/install).
2. Once Meteor is installed, download the Just Budget project from GitHub as a ZIP file.
![Screenshot 2022-04-30 124243](https://user-images.githubusercontent.com/56109593/166124992-a9a77cd1-c479-42b1-9078-36a21708c556.png)
3. Extract the content of the ZIP file, from there open command prompt and run these commands:
```
cd app
```
```
meteor npm install
```
4. Once the program has finished installing the necessary packages, you can run this command to deploy the application:
```
meteor npm run start
```
Which should produce the following output:
```
PS C:\Users\chakh\Documents\GitHub\just-budget\app> meteor npm run start

> meteor-application-template-react@ start C:\Users\chakh\Documents\GitHub\just-budget\app
> meteor --no-release-check --exclude-archs web.browser.legacy,web.cordova --settings ../config/settings.development.json

[[[[[ C:\Users\chakh\Documents\GitHub\just-budget\app ]]]]]

=> Started proxy.
=> Started MongoDB.
I20220430-17:01:02.571(-10)? Monti APM: completed instrumenting the app
=> Started your app.

=> App running at: http://localhost:3000/
   Type Control-C twice to stop.
```
*Note that if you are running the application for the first time, it might take a few minutes for the application to load.

5. You can now connect to http://localhost:3000/ to access the application.
