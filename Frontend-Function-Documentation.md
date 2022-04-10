# Frontend Function Documentation

This page will contain the specifications of all the functions in the frontend ranging from utility functions to API calls. Each function should include the parameters and what they are expecting in return.

## Sign-in Post

Form submitted by user to sign in and allow them to access user information. It will contain an username and password and when signed in the user will be routed to their profile page.   

### Change User Information Post

Sent to backend when user needs to update their personal information on their profile. This will contain all of the fields in their user information, other than password, with any changes they have made to it.

## Change Password Post

Used to change the password used to log into the aid portal. The call will include their username and current password along with their new password. 

## Sign Up Post

Used to create a new account with our aid portal. The expectation is that they already have given their information to Brown Hope. The request will include their full name, username, password and email. 

## Reset password 

Used when a user cannot remember their password. This call will include their username or email and will prompt the backend to send an email or text to them with a link to reset their password. 

