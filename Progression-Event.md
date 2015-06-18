Progression events are used to track **attempts at completing** some part of a game (level, area). A defined area follow a 3 tier hierarchy structure (could be world:stage:level) to indicate what part of the game the player is trying to complete.

When a player is starting a progression attempt a **start** event should be added.<br>
When the player then finishes the attempt a **fail** or **complete** event should be added along with a score if needed.

Add a progression **start** event.
``` java
GameAnalytics.addProgressionEventWithProgressionStatus(GAProgressionStatus.GAProgressionStatusStart, "world01", "stage01", "level01");
```

It is not required to use all 3 if your game does not have them.<br>
* progression01
* progression01 and progression02
* progression01 and progression02 and progression03

<br>

Field         | Type     | Description | Example
:------------ | :------- | :------------- | :-----------
progressionStatus    | enum     | Status of added progression | GAProgressionStatus.GAProgressionStatusStart GAProgressionStatus.GAProgressionStatusFail GAProgressionStatus.GAProgressionStatusComplete
progression01        | string   | Required progression location. | World01 
progression02        | string   | Not required. Use if needed. | Stage01
progression03        | string   | Not required. Use if needed. | Level01
score                | integer  | An optional score when a user **completes** or **fails** a progression attempt. | 1023

<br>
> :information_source:  
> For more information on the progression event go [here](http://www.gameanalytics.com/docs/ga-data/).

<br><br>
[**NEXT &nbsp;→**](Error Event)