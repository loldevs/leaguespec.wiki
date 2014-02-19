#XMPP Documentation

This is a full documentation of the XMPP protocol and the various nuances of the implementation in Riot's offical client.

## Status

To set a status, when sending a presence you need to modify the `show` variable to indicate the status of the user.

The various types of statuses that are implemented are:
* null (or anything not listed here) -> This will show your status with a yellow circle
* `chat` -> This will show your status with a green circle
* `away`, `dnd`, `xa` -> This will have a red status with the word "Away" and a yellow circle
* `chatMobile` -> same as null, but presumably implemented later (in client files)

## Presence

The general format of the presence status to be sent is:

`<body><profileIcon>1</profileIcon><level>30</level><wins>1</wins>`

If the player is ranked then include this in the status:
`<queueType /><rankedLeagueName>Urgot's Patriots</rankedLeagueName><rankedLeagueDivision>SILVER</rankedLeagueDivision><rankedLeagueTier>I</rankedLeagueTier><rankedLeagueQueue>RANKED_SOLO_5x5</rankedLeagueQueue><rankedWins>999</rankedWins>`

Then after:
`<gameStatus>outOfGame</gameStatus><statusMsg>My Status</statusMsg></body>`

You can fudge all the data here without any verification. Note fudging the League Name, Division or Tier to something non-standard will result in some rendering errors. Any non ascii characters or after a length of 28 characters will be stripped from the official client, but the entire presence will be sent.

Game status's include:
* outOfGame -> When not doing any actions
* inQueue -> While in queue
* spectating -> Spectating
* championSelect -> While in champion select
* inGame -> While in-game
* hostingPracticeGame -> While in a custom game

Some extra data will need to be included with different game status's.

`inQueue` & `championSelect`:
Include `<timeStamp>1386460142847</timeStamp>` with a timestamp being JavaTimeStamp

`spectating`:
Include `<dropInSpectateGameId>featured_game_23446097</dropInSpectateGameId><featuredGameData>{&quot;gameType&quot;:&quot;MATCHED_GAME&quot;,&quot;encryptionKey&quot;:&quot;COrsDwe1UL91/PRvChtljDqnLdJtllil&quot;,&quot;gameId&quot;:23446097,&quot;mapId&quot;:1,&quot;platformId&quot;:&quot;OC1&quot;}</featuredGameData>` (example data)

`inGame`:
Include `<skinname>Ziggs</skinname><gameQueueType>NONE</gameQueueType><isObservable>ALL</isObservable>`

Sometimes skinname will be transmitted even if they aren't in a game - this is rubbish data and can be ignored.

to be continued