### REQUEST

`0x706C - CLIENT_AGENT_PARTY_MATCHING_LIST_REQUEST`
```csharp
1   byte    PageIndex
```

### RESPONSE

`0xB06C - SERVER_AGENT_PARTY_MATCHING_LIST_RESPONSE`
```csharp
1   byte    result
if(result == 1)
{
    1   byte    PageCount
    1   byte    PageIndex
    1   byte    PartyCount
    foreach(PartyMatch)
    {
        4   uint    PartyMatch.Number
	4   uint    PartyMatch.MasterJID
        2   ushort    PartyMatch.MasterName.Length
        *   string    PartyMatch.MasterName
        1   byte    PartyMatch.CountryType
        1   byte    PartyMatch.MemberCount
        1   byte    PartyMatch.PartySettingsFlag
        1   byte    PartyMatch.PurposeType
        1   byte    PartyMatch.LevelMin
        1   byte    PartyMatch.LevelMax
        2   ushort    PartyMatch.Title.Length
        *   string    PartyMatch.Title
    }
}
else
{
    2   ushort  errorCode
}
```

*** 

See also:
* [[PartySettingsFlag]]
* [[PurposeType]]