## Case 1: Client is connected to internet
### Preconditions:
* User account is created
* User set a password -- User has credentials to log in to the system

### 1. User should be able to log in to the account
 * log in to the account via available credentials
   * Client displays validation error if provided credentials are incorrect
   * Client redirect User to Library tab (default) in case provided credentials are correct   
 * reset password -- the system resend to User's email the link that allows to set a new password 
 * read instructions in case no credentials (no account) -- Client displays info text 

### 2. User should be able to see the library 
 * if no video are available Client displays associated info text
 * Client displays downloaded video via the list with:
   * preview video image
   * title
   * size
   * duration
 * ability to download video from Cloud to Client
   * the client displays alert message if not enough space is available 
   * the client opens the list of video from Cloud (Cloud list) with ability to download one
   * the client displays progress of downloading video -- video is downloading even if the Cloud list is closed
   * the client displays only downloaded video within the library
 * ability to search for a video -- by title
 * ability to delete video from Client
   * [TBD: one by one or all at once] 

### 3. User should be able to play selected video via player
 * Client opens screen with player when a video is selected
   * video is playing
 * the player includes:
   * ability to play/stop selected video
   * ability to play next/previous video (do not close the player)
   * ability to see the progress with the video duration
   * ability to be closed 

### 4. User should be able to work with Device 
 * in this case Device status is not connected 
 * Client displays info text how to connect Device

### 5. User should be able to see available settings
 * Device status -- is not connected
 * ability to log out
   * confirmation message
 * ability to log in to a different account
   * [TBD: warning message that video content will be deleted]
 * phone memory status
 * ability to read about information
 * [TBD: ability to read the device info]
 * [TBD: ability to see diagnostic screen]

## Case 2: Client is connected to Device
### Preconditions:
* User account is created
* User set a password
* User is logged in to Client

### 1. User should be able to see the library 
 * if no video are available Client displays associated info text
 * Client displays the following video:
   * downloaded to Client only (1)
   * stored on Device only (2)
   * both (3)
 * Client displays available video via the list with:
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
   * [TBD: one by one or all at once] 

### 2. User should be able to play selected video via player
 * if video in status (2) is selected, Device plays the video
   * [TBD: what Client is display?] 
   * [TBD: stop?]
   * no next video is playing in case the video is finished to play by Device
 * if video in status (1)/(3) is selected, Client opens screen with player
   * video is playing
 * if video in status (3) is selected , Client allows to play it in two ways:
   * via the player only 
   * [TBD: via the player and via Device -- how works arrows and stop btn in this case?]  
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
 * Client allows to view the selected playlist
 * Client allows the following actions for the selected playlist
 * Client allows to play all playlists from the list -- the top one is played by default
 * Client allows to play next/previous playlist in case one is playing
 * Client allows to create a new playlist

### 4. User should be able to see available settings
 * Device status -- is not connected
 * ability to log out
   * confirmation message
 * ability to log in to a different account
   * [TBD: warning message that video content will be deleted]
 * phone memory status
 * ability to read about information
 * [TBD: ability to read the device info]
 * [TBD: ability to see diagnostic screen]  
