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

### 2. User should be able to collect video library -- **Library tab**
 * if no video are available Client displays associated info text

![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/Empty%20list.png)

 * Client displays downloaded video via the list with:
   * preview video image
   * title
   * size
   * duration
   * icon -- indicates that a video on phone
   * [TBD: sorting]

![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/Phone.png)

 * ability to download a video from Cloud to Client

![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/Cloud.png)

* ability to play and download a video from Cloud to Client

![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/PlayerOnCloud.png)

   * Client displays alert message if not enough space is available 
   * Client opens the list of video from Cloud (Cloud list) with ability to download one -- is marked by associated icon
   * Client displays progress of downloading video -- video is downloading even if the Cloud list is closed
   * Client displays only downloaded videos within the library -- is marked by associated icon
 * ability to search for a video -- by title
   * Client allows to hide/show the search
 * ability to delete a video from Client
   * one by one (swipe) or all at once (edit mode) 
 * [TBD: filters]

![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/Edit%20mode.png)


### 3. User should be able to play selected video via player -- **Library tab**

![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/PlayerPhone.png)

 * Client opens player when a video is selected
 * player includes:
   * ability to play/stop selected video
   * ability to play next/previous video (do not close player)
   * ability to see video progress and duration
   * ability to be closed 

### 4. User should be able to work with playlists -- **Playlists tab**
 * if no playlists are available Client displays associated info text
 * Client displays created offline playlists -- each playlist includes:

![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/Main.png)

   * default image -- indicates that a playlist on phone only 
   * title
   * amount of included files/video
   * total duration
   * menu 
 * Client allows the following actions with a playlist (via menu):
   * edit title
   * duplicate playlist
   * delete playlist -- confirmation message
   * close menu
 * Client allows to create a new playlist 

![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/CreatePlaylistPhone.png)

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
 * open playlist includes: 
   * title 
   * number of added videos and total duration 
   * menu for video -- summary, delete, duplicate, repeat

   ![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/FileMenu.png)

   * number of repetition and total duration (if it was added)
   * video that is on phone only is marked 
   * ability to add video -- _see above about adding video to the playlist_
   * ability to edit
   * ability to go back to the playlist
 * in case editing of a playlist, Client allows
   * apply changes
   * discard changes -- confirmation message
 * Client allows to play a video via the player within opened playlist -- _see #3 about the player _ 

### 5. User should be able to see Device status -- Hypervsn tab
 * in this case Device status is not connected 
 * Client displays info text how to connect Device

![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/Default.png)

### 6. User should be able to work with app and Device settings -- Settings icon
 * Client allows to log out
   * confirmation message
 * Client allows to check phone memory status
 * Client allows to read about the app

![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/Info.png)


## Case 2: Client is connected to Device 
### Preconditions:
* User account is created
* User set a password
* User is logged in to Client
* Device is activated -- _see Case 5 for alt flow_
* Client opens Hypervsn tab when User is back to the app

### 1. User should be able to see the library -- Library tab
 * in this case Device status is connected -- serial number of Device is displayed

![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/Hypervsn.png)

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
   * _see #2 from the Case 1_
 * ability to search for a video -- by title
   * Client allows to hide/show the search
 * ability to delete a video from Client
   * one by one (swipe) or all at once (edit mode) 

![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/Edit.png)

   * confirmation message for each status -- allow to select how to delete video depending on video location

![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/ModalBoth%20Copy.png)
![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/ModalBoth.png)

 * [TBD: filters]
 * in case User tries to add video from Cloud, Client warns User that no internet connection to perform the action 


### 2. User should be able to play selected video via player or Device  -- Library tab/player
 * Client opens player for any video status 
 * Client allows via player the following actions:
   * ability to play/stop selected video
   * ability to play next/previous video depending on status (do not close player)
   * ability to see video progress and duration
   * ability to be closed 
   * info text that video is playing on Device for associated case
   * ability to upload selected video on Device for associated case
   * ability to upload and play selected video on Device for associated case
   * ability to chose where to play video -- player or Device
 * if video in status (1) is selected:

![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/PlayerOnPhone.png)

   * player plays the video
   * ability to choose where to play video is disabled -- phone only is indicated 
   * next/previous controls allow to navigate only within video in status (1)&(3)
   * Client allows to upload video on Device
   * Client allows to upload and play on Device -- enable selection and indicate this state
 * if video in status (2) is selected:

![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/PlayerOnHypervsn.png)

   * Device plays the video
   * ability to choose where to play video is disabled -- Device only is indicated 
   * player allows to control video playing on Device
   * next/previous controls allow to navigate only within video in status (2)&(3)
   * video is played on repeat by default  
 * if video in status (3) is selected:
   * ability to choose where to play video is enabled
   * if Device is indicated, Device plays the video -- _see (2)_
   * if Device is NOT indicated, player plays the video -- _see (1)_
   * next/previous controls allow to navigate within video any status 

### 3. User should be able to work with playlists -- Playlists tab
 * in this case Device status is connected -- serial number of Device is displayed
 * if no playlists are available Client displays associated info text

![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/Empty.png)

 * Client displays the list of created playlists -- each playlist includes:
   * playlists that are on phone only are listed first -- offline playlists
   * default image -- indicates if a playlist is uploaded on Device or not 
   * title
   * amount of included files/video
   * total duration
   * menu
* Client allows to upload offline playlist to Device -- confirmation message is displayed

![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/HypervsnUploadingConfirm.png)
  * uploading progress is displayed
![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/Uploading.png)

  * as soon as a playlist is uploaded it becomes active 
  * upload playlists are stored on Device only
* Client allows the following actions with a playlist in the list (via menu):

![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/Menu.png)

   * edit title

![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/Rename.png)

   * duplicate playlist
   * delete playlist -- confirmation

![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/MenuDeletePlaylist.png)

   * close menu
 * Client allows to play/stop selected playlist by control associated with the playlist -- tap on image
   * Client indicates if the playlist is playing 
 * Client allows to create a new playlist 

![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/CreatePlaylist.png)

   * allows to enter title of the playlist
   * displays number of added videos
   * displays total duration 
   * allows to save the playlist or cancel 
   * allows to add videos from the library
 * in case adding videos to the playlist, Client opens the library list where

![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/CreatePlaylistAddVideos.png)

   * video that are stored on phone only are marked 

![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/CreatePlaylistAddVideosPhoneOnly.png)

   * ability to add video -- progress when adding 
   * search
   * ability to add selected video
   * ability to cancel the action and close associated screen
 * when video is added to the playlist, Client displays 
   * menu associated with a video -- delete, duplicate, repeat
   * the mark in case the video is on phone only
   * number of repetition and total duration (if it was added)
 * in case saving the playlist with a video from phone only, Client displays uploading progress 
 * created playlist includes:
   * title 
   * number of added videos and total duration 
   * menu for video -- summary, delete, duplicate, repeat
  
   ![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/FileMenu.png)  

   * number of repetition and total duration (if it was added)
   * video that is on phone only is marked -- for offline playlist
   * ability to add video -- _see above about adding video to the playlist_
   * ability to edit
   * ability to go back to the playlist
 * for a playlist in edit mode, Client allows
   * change the order of listed video
   * apply changes
   * discard changes -- confirmation message 
* there is no ability to add a video from Device to the offline playlist

### 5. User should be able to see Device status -- Hypervsn tab
 * in this case Device status is connected -- serial number of Device
 * Client allows to read info about Device
 * Client allows to check Device memory status
 * Client allows to set Device
   * Client opens Device diagnostic screen -- Device Admin service in web view

![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/Main.png)
![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/Diagnostic%20screen.png)
![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/Info.png)


### 6. User should be able to work with available settings -- Settings icon
 * Client allows to log out
   * confirmation message
 * Client allows to check phone memory status
 * Client allows to check external memory card if exists
 * Client allows to read about the app

![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/Info.png)


## Additional cases: 
### Case 3: User is logged in but not connected to Device and no internet connection
 * all from Case 1 are true except 
 * in case User tries to add video from Cloud -- warning message that no internet connection

### Case 4: User change the password via Platform
 * in this case if User is logged in to the app, Client should log out User
   * redirect User to the log in

### Case 5: Client is connected to Device (but is not activated)
**Preconditions:**
* User account is created
* User set a password
* User is logged in to Client
* Device is not activated

* see Case 1 -- #2, #3, #4, #5 are true
* for #2:
-- Client informs User that Device should be activated 
-- Client allows User go to Network Setup of Device Admin (web view) and activate Device

![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/Not%20activated.png)

### Case 6:  Client is connected to a device that are not associated with the User account
**Preconditions:**
* User account is created
* User set a password
* User is logged in to Client

* see Case 1 -- #2, #3, #4, #5 are true
* for #2 -- Client informs User that there is no permission to work with this device

![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/No%20permission.png)

### Case 7:  Client is connected to some local network 
**Preconditions:**
* User account is created
* User set a password
* User is logged in to Client

* see Case 1 -- #2, #3, #4, #5 are true
* for #2 -- Client informs User that device is not found

![](https://github.com/kravchenskaya/REQ4KinProd/blob/master/Not%20found.png)