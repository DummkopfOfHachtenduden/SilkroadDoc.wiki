`0x3864 - SERVER_AGENT_PARTY_UPDATE`
```cs
1   byte    partyUpdateType
if(partyUpdateType == PartyUpdateType.Dismissed)
{
    2   ushort  errorCode
    //ErrorCodes:
    //11 = The party is dismissed.
}
else if(partyUpdateType == PartyUpdateType.Joined)
{
    *   PartyMemberInfo memberInfo
}
else if(partyUpdateType == PartyUpdateType.Leave)
{
    4   uint    memberInfo.JID
    1   byte    leaveType
}
else if(partyUpdateType == PartyUpdateType.MemberInfo)
{
    4   uint            memberInfo.JID
    *   PartyMemberInfo memberInfo  // updated memberInfo
}
else if(partyUpdateType == PartyUpdateType.Leader)
{
    4   uint    memberInfo.ID
}
```

Related pags:
* [[PartyUpdateType]]
* [[PartyMemberInfo]]
* [[PartyLeaveType]]