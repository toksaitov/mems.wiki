User Stories
============

## Roles

* Administrator
* User

## User Role Stories

As a user of the system, I want to see the header and message list when I access the main page. The header should have a logo, registration, and login buttons. For every message, I should be able to see the author's login, message, and creation date.

As a new user of the system, I would like to be able to register on the site. To do this, I want to click on the registration button in the header. After that, the registration page should appear. Since I do not want to spend much time on registration, the registration form should contain a minimum set of fields. It should provide the login, mail, password, and repeat-password controls. After I click on the registration button, the site should automatically log in and allow me to continue working as an authorized person. If the login is not unique or passwords are not the same in the system, the registration page should show the corresponding friendly error message to me.

As a registered and authorized user of the site, I would like to be able to create new messages. To do this, after registering and logging into the system, a new message input form should appear on the home page with a button to create a new message. If I click on the button, a new message is added to the system. If the message is empty, I should receive a friendly error message about it. I want to be able to delete my messages from the site. To allow me that, the system should include a delete button for all my messages on the main page. To edit the our own message, every message (!) that we have created should include the Edit button. After clicking the Edit button, the message turns into an input field. After editing the message and pressing Enter, the message is updated on the server. To log out, I would like to have a button to log out of my account in the header of the site. When I click on this button, aside from exiting from the website, the system will redirect me to the main page.

As a registered but not authorized user, I would like to be able to login to my account. To do this, the site must have a log in button in the header. When you click on this button, I want to see the login form. The login form must contain the login and password fields. If the login is successful, the site should redirect me to the main page. If there is an error, the website should tell me about the error without going into details for security reasons.

## Administrator Role Stories

As an administrator of the system, I would like to be able to delete and edit all the messages on the site. To allow me that, the system should include a delete and edit buttons for all the messages of all users. After clicking on any of the delete or edit buttons, the system should delete or edit the associated message in the system.