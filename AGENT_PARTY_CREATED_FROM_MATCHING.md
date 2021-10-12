`0x3065 - SERVER_AGENT_PARTY_CREATE_FROM_MATCHING`

```cs
1   byte    partyInfoFlag
4   int     partyInfo.ID
if(partyInfoFlag & PartyInfoFlag.Options)
{
    4   int     partyInfo.LeaderJID
    1   byte    partyInfo.Settings  //see PartySettingsFlag
}

if(partyInfoFlag & PartyInfoFlag.MemberList)
{
    1   byte    partyInfo.memberCount
    foreach(memberInfo)
    {
        *   PartyMemberInfo memberInfo
    }
}
```

Related pages:
* [[PartyInfoFlag]]
* [[PartyMemberInfo]]
* [[PartySettingsFlag]]