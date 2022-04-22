# Overview
The system will generate an email and add the task to send notifications to all the users with treatment plans from noreply@virtualwellness.system.
The system uses a task queue to queue all tasks to avoid affecting other components. The frequency of the notification mail can be modified at `Console/Kernel`

# Deployment
The user name and password should be added to the env file and the email should have SMTP enabled.

To use the Laravel scheduler, you need to add a single cron configuration to the server to run the task every minute \
`* * * * * cd /path-to-your-project && php artisan schedule:run >> /dev/null 2>&1`
If you do not know how to add cron entries to your server, consider using a service such as Laravel Forge which can manage the cron entries for you

# Test the email
`/send-mail` will lead to the test page to send a test email to all users based on the treatment plan in database

# Modifify the email
The content of the email can be modified at NotificationMail.php and the blade file
