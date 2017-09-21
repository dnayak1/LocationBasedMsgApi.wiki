Message Me gives several functionality to users

## 1. Sign up - 
User can signup to create new account by registering his/her first name, last name, password and desired username.
If the username already exists in database, an error message will be sent back to user. However, on successful sign up, user will log into application.

## 2. Login -
User can log in to application using the username and password that he set while signing up. This gives the application a layer of security. All the requests sent after the user logs in is sent via jwt tokens which authorizes the user at server side. 
NOTE: Login is automatically done is case of signing up for the first time.

## 3. Inbox - 
Once user logs into application, he lands up on inbox page where he can see all the messages intended to him. However, the message will not be view able(i.e. the message will be locked) for the user unless he unlocks it by going to region specified in the message.

## 4. Compose - 
User can send messages by selecting a recipient and a region and typing the message on text view on screen. There are no limits for number of message a user can send. 

## 5. Reply -
User can reply to a message once he opens the message. Reply functionality avoids the process of selecting a user and a region. These parameters are pre-loaded from the converation on which user has tapped to reply.

## 6. Delete -
User can delete a message. Deleting a message is only possible when user is able to unlock a message. Deleting is available only through read message screen.

