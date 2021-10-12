`0x706B - CLIENT_AGENT_PARTY_MATCHING_DELETE_REQ`
```cs
4   uint    Party.MatchingID
```

`0xB06B - SERVER_AGENT_PARTY_MATCHING_DELETE_ACK`
```cs
1   byte    result
if(result == 1)
{
    4   uint    Party.MatchingID
}
else if(result == 2)
{
	2	ushort	errorCode
}
```


