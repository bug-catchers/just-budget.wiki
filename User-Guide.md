# Using Just Budget
1. After connect to Just Budget you will be greeted with the Welcome page.
![Screenshot 2022-04-30 122638](https://user-images.githubusercontent.com/56109593/166130907-e2d23315-8356-460e-9ca1-2770607295cd.png)
Here the user can choose to log in or sign up for Just Budget.
2. For a first time user you will want to sign up to access Just Budget, you can do so by clicking the "Login" button and choose "Sign Up"
![Screenshot 2022-04-30 172900](https://user-images.githubusercontent.com/56109593/166130968-0b79fef8-26ef-4b9a-bcfd-772cc6f56322.png)
You will then be prompted with a page that asks you to enter your email and password.
![Screenshot 2022-04-30 173158](https://user-images.githubusercontent.com/56109593/166131017-91cf339e-9edf-4aba-8e65-2f591222a084.png)
3. For returning user clicking the "Login" button and choose "Sign In"
You will then be prompted with a page that asks you to enter you log in information.
![Screenshot 2022-04-30 173703](https://user-images.githubusercontent.com/56109593/166131143-cf272dea-5232-4714-8382-afbc2cc37c0e.png)
4. After sign up/log in, you will be redirected to the home page.
![Screenshot 2022-04-30 173429](https://user-images.githubusercontent.com/56109593/166131148-ad5f49c0-04d1-4170-acba-6eb53da7f9dc.png)
5. User can now access the create the Create Planner page by clicking the "Create Planner" button on the top menu bar.
To create a new budget planner user will have to enter the year, month and initial balance, these information will help the user keep track of their budget.
![image](https://user-images.githubusercontent.com/56109593/166135126-fda02b9e-6a28-4642-aca7-f7a189e3ca42.png)
Hit the "Create" button to create the planner for that year and month, a message should pop up and show you that the planner has been created successfully.
6. Now the user can access the planners by clicking the "Budget Planner" button on the top menu bar.
![image](https://user-images.githubusercontent.com/56109593/166134947-62901afc-6747-47ae-bb35-0e583275fcbe.png)
The page should display the budget planner the user has already created.
7. User can add expenses/incomes to a budget planner by clicking the "Add Spending/Income" button on the corresponding budget planner.
![image](https://user-images.githubusercontent.com/56109593/166134958-41278367-14b5-449f-b586-02511028bd05.png)
* the Name section is for the user indicate what the expenses/income is for.
* enter a positive value for income, negative value for expenses.
![image](https://user-images.githubusercontent.com/56109593/166134984-b5e1b60c-8a3c-47f8-97c9-c34e737518cc.png)
![image](https://user-images.githubusercontent.com/56109593/166135008-ef4337f0-b4a6-45e7-851f-63ca0654cf8a.png)
8. User can now view their monthly beginning balance, spending/income, and ending balance from their Budget Planners page.
![image](https://user-images.githubusercontent.com/56109593/166135011-eab26da0-0741-4051-9262-583b2848cf71.png)
User can also delete their entries of income/spending by clicking on the trash icon on the right of the item.
Clicking on the delete button on the planner will remove the planner from user's account

# Requesting support, bug reports, requesting account/data removal and other miscellaneous requests
1. To request support, submit bug reports or other miscellaneous requests via the Feedback page, users can click on the "Send us your feedback" link on the footer of Just Budget(highlighted in the picture below).
![Screenshot 2022-04-30 182104](https://user-images.githubusercontent.com/56109593/166132101-cbe11a15-0ae4-4141-a6eb-d4b6cd14ec0d.png)
2. From there the user can select the appropriate option describing their report(Bug report, Requesting Support, Requesting Account/Data Removal and Others).
![image](https://user-images.githubusercontent.com/56109593/166132237-30a8aae2-9c70-46cc-8b4e-ad02e56c10ea.png)
We will receive the feedback/request/report in the form of a email, and we will choose an appropriate action as a response.

# Security Notes, Caveats and Disclaimers

## Feedback Email
* For the release of Just Budget we removed the send email from the Feedback page due to security reasons, if you were to deploy Just Budget the email feature will _**NOT**_ work.
* The feedback email is a proof of concept on how we could maintain the project and response to future threats.
* If you want to deploy Just Budget and use your own email for the feedback email feature you will have to:
  * Insert your email URL in \just-budget\app\imports\startup\server\Mail.js under the ```process.env.MAIL_URL=``` section
    * For security reasons you might want to use [App Password](https://support.google.com/accounts/answer/185833?hl=en) if you are using Gmail.




