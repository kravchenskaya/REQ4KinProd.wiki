## Case 1: Client is connected to internet
### Preconditions:
* User account is created
* User set a password -- User has credentials to log in to the system

### 1. User should be able to log in to the account
 * log in to the account via available credentials
   * Client displays validation error if provided credentials are incorrect
   * Client redirect User to Library tab (default) in case provided credentials are correct   
 * reset password -- Client opens User default browser 
   * User is able to provide email
   * the system send to User the link that allows to set a new password 
 * read instructions in case no credentials (no account) -- Client displays a screen with info text

### 2. User should be able to see the library -- **Library tab**
 * if no video are available Client displays associated info text
 * Client displays downloaded video via the list with:
   * preview video image
   * title
   * size
   * duration
   * icon -- indicates that a video on phone
   * [TBD: sorting]
 * ability to download a video from Cloud to Client
   * Client displays alert message if not enough space is available 
   * Client opens the list of video from Cloud (Cloud list) with ability to download one -- is marked by associated icon
   * Client displays progress of downloading video -- video is downloading even if the Cloud list is closed
   * Client displays only downloaded videos within the library -- is marked by associated icon
 * ability to search for a video -- by title
   * Client allows to hide/show the search
 * ability to delete a video from Client
   * one by one (swipe) or all at once (edit mode) 
 * [TBD: filters]

### 3. User should be able to play selected video via player -- **Library tab**
 * Client opens screen with player when a video is selected
 * the player includes:
   * ability to play/stop selected video
   * ability to play next/previous video (do not close the player)
   * ability to see the progress with the video duration
   * ability to be closed 

### 4. User should be able to create playlists -- **Playlists tab**
 * [TBD: Client indicates that Device is not connected? by text on top?] 
 * Client displays created playlists -- each playlist includes:
   * default image -- indicates that a playlist on phone only 
   * title
   * amount of included files/video
   * total duration
   * menu 
 * Client allows the following actions with a playlist (via menu):
   * [TBD: edit title]
   * [TBD: add video]
   * [TBD: duplicate playlist --  title is the same?]
   * delete playlist
   * close menu
 * Client allows to create a new playlist 
   * allows to enter title of the playlist
   * displays number of added videos
   * displays total duration 
   * allows to save the playlist or cancel 
   * allows to add videos from the library
 * in case adding videos to the playlist, Client opens list of available video where
   * here available video is video from phone 
   * ability to add video -- progress when adding 
   * search within the video list
   * ability to cancel the action and close associated screen
 * when video is added to the playlist, Client displays 
   * menu associated with a video -- delete, duplicate, repeat
   * number of repetition and total duration (if it was added)
 * Client allows to open created playlist with the following options
   * title 
   * number of added videos and total duration 
   * [TBD: bottom controls?]
   * menu for video -- delete, duplicate, repeat
   * number of repetition and total duration (if it was added)
   * ability to add video -- see above about adding video to the playlist
   * ability to edit
   * ability to go back to the playlist
 * in case editing of a playlist, Client allows
   * [TBD: duplicate of menu that associated with each video?]
   * apply changes
   * discard changes -- confirmation message
 * Client allows to play a video via the player within opened playlist -- see above about the player  


### 5. User should be able to see Device status -- Hypervsn tab
 * in this case Device status is not connected 
 * Client displays info text how to connect Device

### 6. User should be able to see available settings -- Settings icon
 * ability to log out
   * confirmation message
 * [TBD: ability to log in to a different account]
   * [TBD: warning message that video content will be deleted]
 * phone memory status
 * ability to read about Client app
 * no ability to read Device info 
 * no ability to see diagnostic screen

## Case 2: Client is connected to Device 
### Preconditions:
* User account is created
* User set a password
* User is logged in to Client
* Device is activated -- see Case 4 for alt flow
* Client opens Hypervsn tab when User is back to the app

### 1. User should be able to see the library -- Library tab
 * if no video are available Client displays associated info text
 * Client displays the following videos:
   * downloaded to phone only (1)
   * stored on Device only (2)
   * both (3)
 * Client displays available videos via the list with:
   * preview video image
   * title
   * size
   * duration
   * status -- associated with (1), (2), (3)
 * ability to upload video in status (1) to Device
   * [TBD: Client displays alert in case Device storage space is full]
   * Client displays progress of video uploading 
 * ability to download video from Cloud to Client
   * in this case Client displays alert message  -- no internet connection
   * see #2 from the Case 1
 * ability to search for a video -- by title
 * ability to delete video from Client
   * one by one or all at once

### 2. User should be able to play selected video via player
 * if video in status (2) is selected, Device plays the video 
   * plays until video end/other video is started
   * no next video is playing in case the video is finished to play by Device
 * if video in status (1)/(3) is selected, Client opens screen with player
   * video is playing
 * if video in status (3) is selected , Client allows to play it in two ways:
   * via the player only 
   * [TBD: via the player and via Device -- are how works arrows and stop btn in this case?]  
 * the player includes:
   * ability to play/stop selected video
   * ability to play next/previous video (do not close the player)
   * [TBD: from the list?]
   * ability to see the progress with the video duration
   * ability to be closed 
   * ability to choose where the video should be played -- player only, player and Device

### 3. User should be able to work with Device 
 * in this case Device status is connected -- name of Device is displayed
 * Client displays created playlists -- each playlist includes:
   * default image  
   * title
   * amount of included files/video
   * total duration
   * menu
 * Client allows the following actions with a playlist (via menu):
   * [TBD: edit title]
   * [TBD: add video]
   * [TBD: duplicate playlist --  title is the same?]
   * delete playlist
   * close menu
 * Client allows to play all playlists one by one via special controls at the list bottom
   * the top one is played by default
 * Client allows to play next/previous playlist in case one is playing via the controls
 * Client allows to play selected playlist by control associated with the playlist -- tap om image
   * [TBD: stop?]
   * Client marks the playlist as playing 
 * Client allows to create a new playlist 
   * allows to enter title of the playlist
   * displays number of added videos
   * displays total duration 
   * allows to save the playlist or cancel 
   * allows to add videos from the library
 * in case adding videos to the playlist, Client opens the library list where
   * video that are stored on phone only are marked 
   * ability to add video -- progress when adding 
   * search
   * ability to add selected video
   * ability to cancel the action and close associated screen
 * when video is added to the playlist, Client displays 
   * menu associated with a video -- delete, duplicate, repeat
   * the mark in case the video is on phone only
   * number of repetition and total duration (if it was added)
 * in case saving the playlist with a video from phone only, Client displays uploading progress
 * Client allows to open created playlist with the following options
   * title 
   * number of added videos and total duration 
   * [TBD: bottom controls?]
   * menu for video -- delete, duplicate, repeat
   * number of repetition and total duration (if it was added)
   * ability to add video -- see above about adding video to the playlist
   * ability to edit
   * ability to go back to the playlist
 * in case editing of a playlist, Client allows
   * [TBD: duplicate of menu that associated with each video?]
   * apply changes
   * discard changes -- confirmation message 

### 4. User should be able to see available settings
 * Device status -- is not connected
 * ability to log out
   * confirmation message
 * ability to log in to a different account
   * [TBD: warning message that video content will be deleted]
 * phone memory status
 * [TBD: ability to read information about ???]
 * [TBD: ability to read Device info]
 * [TBD: ability to see diagnostic screen]  


## Additional cases: 
### Case 3: User change the password via Platform
 * in this case if User is logged in to the app, Client should log out User
   * redirect User to the log in

### Case 4: Client is connected to Device (but is not activated)
**Preconditions:**
* User account is created
* User set a password
* User is logged in to Client
* Device is not activated

* see Case 1 -- #2, #3, #4, #5 are true
* for #2 -- Client informs User that Device should be activated 
  * [TBD: guide?]  

### Case 5:  Client is connected to a device that are not associated with the User account
**Preconditions:**
* User account is created
* User set a password
* User is logged in to Client

* see Case 1 -- #2, #3, #4, #5 are true
* for #2 -- Client informs User that there is no permission to work with this device

 