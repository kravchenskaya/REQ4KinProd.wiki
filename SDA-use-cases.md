## Preconditions:
* Hypervsn account is created
* User set a password -- User has credetials to log in to the system

### Case 1: client is connected to internet
1. User should be able to log in to the account
* log in to the account via available credentials
  * the client displays validation error if provided credentials are incorrect
  *the client redirect User to Library tab (default) in case provided credentials are correct   
* reset password -- the system resend to User's email the link that allows to set a new password 
* read instructions in case no credentials (no account) -- the client displays info text 

2. User should be able to see the library 
* ability to read info text that no video are available 
* ability to view the list of downloaded video
* ability to download video from cloud to client
  * the client displays alert message if not enough space is available on client 
* [TBD: ability to search for a video]
* ability to delete video from the client 
3. User shoud be able to see the device status
4. User should be able to see availabe settings 
### Case 2: client is connected to device
 


