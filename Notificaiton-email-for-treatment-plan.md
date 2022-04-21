# Overview
The system will send notifications to all the users with treatment plans from noreply@virtualwellness.system

# Deployment
To use the Laravel scheduler, you need to add a single cron configuration to the server to run task every minutes
`* * * * * cd /path-to-your-project && php artisan schedule:run >> /dev/null 2>&1`


# Test the email
