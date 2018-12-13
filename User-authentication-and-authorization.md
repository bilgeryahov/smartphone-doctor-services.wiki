### Authentication
The user authentication will be completely based on Firebase Auth. Initially the process will start with using _E-mail/Password_ sign-in method of Firebase. Further down the road _external providers such as Facebook/Google_ can be added.


### Authorization
**// TODO:** Add some words on user authorization.


### Register (sign-up)
There will be two type of users: 
* clients
* agents

The registration will go through a custom endpoint, thus it will be handled by a Firebase function. The function will make use of Firebase Admin SDK, so that it can create an account for a user. The custom endpoint will receive a parameter indicating what kind of user is being registered. In case a _Client_ user is being registered, the process will be straight-forward, and the user will be able to use his account immediately. In case an _Agent_ user is being registered, it will be initially disabled (the Admin SDK allows creating users and locking them down initially). So, the user will not be able to use that account right at that point. The idea is that the _Agent_ accounts will be later on enabled by the app owners using the Firebase console. This will help in managing the agents, and keeping track of their accounts.

**// TODO:** Think of using Re-Captcha with the registration process.