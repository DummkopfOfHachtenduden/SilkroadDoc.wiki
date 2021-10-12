`0x706D - CLIENT_AGENT_PARTY_MATCHING_JOIN_REQ`
```cs
4   uint    Party.MatchingID
```

`0xB06D - SERVER_AGENT_PARTY_MATCHING_JOIN_ACK`
```cs
1   byte    result
if(result == 1)
{
    2   ushort    joinResult
}
else
{
    2	ushort	errorCode 
    //ErrorCodes:
    //11292 = Cannot find corresponding party.
}
```