### Creating a new template

**1- Go to _Admin Panel_ > _Template Engine_ > _Templates_**

Click on the "_+ Add new_". Create new template by filling the fields, for example:

_Name:_ Organization reply timeout notification template

_Template Type:_ Reminder

leave out versions and sector empty and save the template. In the list of templates page remember or write down somewhere the **id** of the template you just created.

**2- Go to _Admin Panel_ > _Template Engine_ > _Template Versions_**

Click on the "__+ Add new__". Create new template version by filling the fields, for example:

Version: _Organization reply timeout notification version 1.0_

Template: Choose "Organization reply timeout notification template"

Content: For the text of notification you can use [Liquid template language](http://shopify.github.io/liquid/)

Active: true

Language: :en You should use symbolized version of languages for example: :nl, :fr, ...

Click on the Save button.

**3- Go to _Admin Panel_ > _Actions_**

Click on the "__+ Add new__". Create new code action by filling the fields:

Name: Send Timeout Notification

Description: Sends organization time out notification to user

Class name: NotificationActionsHelper

Method name: send_notification_with_template

Internal data: {"title": "Access Request notification", "template_id": "5"}. Title will appear as title of notification and body of template referenced here appears as the body of notification. Template Id is the id you wrote down in step 1.

**4- Create/Edit transition and assign the action to it. Go to _Admin Panel_ > _Workflow definitions_ > _Transitions_**

In the edit/create page just find the action you just created and assign it to transition.



