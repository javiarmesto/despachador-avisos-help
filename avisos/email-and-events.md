---
title: Email and external business event
---
# Email and external business event

## Email
When **Send email** is on, the app emails each recipient about the new task through the standard Business Central email module. The app adds its own email scenario, so an administrator can choose which email account sends these messages in **Email Scenarios**.

## External business event
Each time a task is assigned, the app raises the external business event **UserTaskAssigned**. Power Automate and other tools can subscribe to it, for example to post a message in Teams.
