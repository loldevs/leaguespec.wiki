This is a (probably incomplete) list of the service methods of LoL's RTMP Server.

## PlayerPreferencesService

###Methods
|Service Name           |Method Name         |Number of Parameters|
|-----------------------|--------------------|--------------------| 
|playerPreferenceService|loadPreferencesByKey|3                   |
|playerPreferenceService|savePreferences     |1                   |
|playerPreferenceService|setEnabled          |2                   |

###Method details

**loadPreferencesByKey**

Parameters:

`1. String  ??? | ???`

`2. Double  ??? | ???`

`3. Boolean ??? | ???`

Returns: 
`???`
***

**savePreferences**

Parameters:

`1. PlayerPreferences  ??? | ???`

Returns: 
`???`
***

**setEnabled**

Parameters:

`1. String  ??? | ???`

`2. Double  ??? | ???`

Returns: 
`???`
***
## SummonerRuneService

###Methods
|Service Name       |Method Name             |Number of Parameters|
|-------------------|------------------------|--------------------| 
|summonerRuneService|getSummonerRunes        |1                   |
|summonerRuneService|getSummonerRuneInventory|1                   |

###Method details

**getSummonerRunes**

Parameters:

`1. Double  ??? | ???`

Returns: 
`???`
***

**getSummonerRuneInventory**

Parameters:

`1. Double  summonerId | A Summoner ID`

Returns: 
`SummonerRuneInventory`
***
## RerollService

###Methods
|Service Name       |Method Name             |Number of Parameters|
|-------------------|------------------------|--------------------| 
|lcdsRerollService  |getPointsBalance        |0                   |
|lcdsRerollService  |roll                    |0                   |

###Method details

**getPointsBalance**

Returns: 
`PointSummary`
***

**roll**

Returns: 
`???`
***