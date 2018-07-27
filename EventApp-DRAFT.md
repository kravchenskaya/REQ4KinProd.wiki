### LOG IN

**Preconditions:**
* User account is created
* User set a password -- User has credentials to log in to the system

User should be able to:
* log in to the account via available credentials
* see validation errors in case invalid credentials
* have abilityt to reset password
 -- ability to enter email associated with account
 -- ability to receive the link to reset password by email
 -- ability to set a new password

If User does not have account -- the app should display associted instructions.


### ACTIVATION
**Precondition:**
* if no box -- all devices should be in hotspot mode
* if wall connected to the box -- any mode

Activation process via the app should allow User to perform the following actions:
* enter local network details and save it -- ability to edit 
* have access to all devices -- see the list of devices 
* connect to each device one by one
* when a device is connected -- provide the network settings and activate
* see error messages in case invalid connection or activation


### WALL SETUP

_Idea:_ user can start wall setup remoutly (add local network details, create draft template), save the progress and add other details (for ex., serial numbers) on the place.

**Precondition:** devices should be connected to the User local network and activated

Wall setup(wall template creation) process via the app should allow User to perform the following actions:

* see all default wall layouts that are available within the app
* select a wall layout to start wall setup
* add a particular configuration to the selected layout 
 -- enter the following parameters: height (H), length (L), offset (+/-X)
* see serial numbers of installed devices -- on the real wall
 -- if the wall is connected to the box, devices could be in any mode 
 -- the box allows to manage devices -- call to display serial #, calibrate
* add serial numbers of installed devices to match the real wall with the configuration
* calibrate device in the wall
* save created wall tempate -- User Walls

* see all previously saved wall templates within User Walls
* select any for edit
* edit name of template
* edit layout by adding/deleting rows/columns 
 *-- the app does not allows to more than 28 devices in the layout -- info text?*
* edit configuration 
* edit serial numbers/add new
* save or discard changes -- confirmation message
 

### PREPARE CONTENT

_Idea:_ video is cut for the selected wall template. In case User wants to cut a video in quality that is low for the selected wall, the app should inform User about this. It should be done only under User responsibility.

Wall setup(wall template creation) process via the app should allow User to perform the following actions:
