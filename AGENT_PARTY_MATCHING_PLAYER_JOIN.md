`0x706D - SERVER_AGENT_PARTY_MATCHING_PLAYER_JOIN_REQ`
```cs
4   uint            RequestID
4   uint            UserJID
4   uint            Party.MatchingID
4   uint            Member.PrimaryMastery //Joymax?
4   uint            Member.SecondaryMastery //Joymax?
1   byte            JobState
*   PartyMemberInfo memberInfo
```

`0x306E - CLIENT_AGENT_PARTY_MATCHING_PLAYER_JOIN_ACK`
```csharp
4   uint    RequestID
4   uint    PlayerJID
1   byte    RequestResponse // 0 = Deny, 1 = Accept
```
