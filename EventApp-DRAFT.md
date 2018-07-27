[Story Map](https://www.figma.com/file/WuwR3bt8C50UJ4dtiKTmUYMd/EventApp?node-id=47%3A7)

### LOG IN

_Preconditions:_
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

**Idea**: allow User to enter details of his local network and save it remotly. Connect the wall to the network on the place via the app or connect the box (with devices) via the app.

_Precondition:_
* if no box -- all devices should be in hotspot mode
* if wall connected to the box -- any mode

Activation process via the app should allow User to perform the following actions:
* enter local network details and save it -- ability to edit 
* have access to all devices -- see the list of devices 
* connect to each device one by one
* when a device is connected -- provide the network settings and activate
* see error messages in case invalid connection or activation


### WALL SETUP

**Idea:** user can start wall setup remoutly (add local network details, create draft template), save the progress and add other details (for ex., serial numbers) on the place.

_Precondition:_ devices should be connected to the User local network and activated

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

_______________________________________________________________________________________

* see all previously saved wall templates within User Walls
* select any for edit
* edit name of template
* edit layout by adding/deleting rows/columns 
 *-- the app does not allows to more than 28 devices in the layout -- info text?*
* edit configuration 
* edit serial numbers/add new
* save or discard changes -- confirmation message
 

### PREPARE CONTENT

**Idea:** video is cut for the selected wall template. In case User wants to cut a video in quality that is low for the selected wall, the app should inform User about this. It should be done only under User responsibility.

Prepare content process via the app should allow User to perform the following actions:
* ability to select a video from Cloud
* ability to select wall template for this video
* ability to download this video that is cut for the selected wall template
 -- if video is already cut, download process starts automatically
 -- if not, the app should ask User to wait [TBD] until the download process starts
 -- if selected video is the quality that doesnt fit the selected wall, User should be warn by the app about this
* ability to see download status and occured errors(see below) 
* ability to see downloaded video in the local library -- User Library


_Possible errors:_ [TBD]

* connection is lost
* device does not respond


