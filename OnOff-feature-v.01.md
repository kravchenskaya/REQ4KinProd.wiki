**Description:** 
On/Off feature allows User to switch on/off selected devices. Additionally User should be able to set a schedule for this action.

**Important condition:** 
the feature can be implemented only for [Meta Device](https://github.com/kravchenskaya/REQ4KinProd/wiki/Meta-Device--philosophy-v.01). Therefore User can control only devices that are connected to [the box](https://github.com/kravchenskaya/REQ4KinProd/wiki/Meta-Device--philosophy-v.01) as currently Meta Device can be controlled only by the box. 

## Use Case:
* User is logged in to Platform
* User opens the list of available Units
* User filters available boxes  
* User select the box -->
  * Platform should allow User to switch On/Off selected box
  * Platform should allow User enable/disable the box schedule -- if any is created
  * Platform should allow to set a schedule when the box should be on -- via the calendar


**Could be the following cases:**

1. Schedule is enabled by User
In case the box is turn off/on, the box should still follow the schedule

2. Schedule is disable
In case the box is turn off/on, the box should NOT follow the schedule.

### UI Notes:
Current implementation should allow User navigate only within a week with ability to set repetition.

QQQ: select time? no date?