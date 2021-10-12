`0x706A - CLIENT_AGENT_PARTY_MATCHING_CHANGE_REQUEST`
```cs
4   uint    Party.MatchingID
4   uint    Party.ID
1   byte    Party.SettingsFlag
1   byte    Party.Purpose
1   byte    Party.LevelRangeMin
1   byte    Party.LevelRangeMax
2   ushort  Party.Title.Length
*   string  Party.Title
```

`0xB06A - SERVER_AGENT_PARTY_MATCHING_CHANGE_RESPONSE`
```cs
1   byte    result
if(result == 1)
{
    4   uint    Party.MatchingID
    4   uint    Party.ID
    1   byte    Party.SettingsFlag
    1   byte    Party.Purpose
    1   byte    Party.LevelRangeMin
    1   byte    Party.LevelRangeMax
    2   ushort  Party.Title.Length
    *   string  Party.Title
}
else if(result == 2)
{
	2	ushort	errorCode
}
```


