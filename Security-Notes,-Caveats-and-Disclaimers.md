# Feedback Email
* For the release of Just Budget we removed the send email from the Feedback page due to security reasons, if you were to deploy Just Budget the email feature will _**NOT**_ work.
* The feedback email is a proof of concept on how we could maintain the project and response to future threats.
* If you want to deploy Just Budget and use your own email for the feedback email feature you will have to:
  * Insert your email URL in \just-budget\app\imports\startup\server\Mail.js under the ```process.env.MAIL_URL=``` section
    * For security reasons you might want to use [App Password](https://support.google.com/accounts/answer/185833?hl=en) if you are using Gmail.