### REQUEST

`0x706D - SERVER_AGENT_PARTY_MATCHING_PLAYER_JOIN_REQUEST`
```csharp
4   uint    RequestID
4   uint    PlayerJID
4   uint    MatchNumber
4   uint    PlayerMasteryPrimaryID
4   uint    PlayerMasterySecondaryID
1   byte    unkByte01
1   byte    unkByte02
4   uint    PlayerJID_x2
2   ushort    PlayerName.Length
*   string    PlayerName
// continue with repeated information, I can't remember..
```

### RESPONSE

`0x306E - CLIENT_AGENT_PARTY_MATCHING_PLAYER_JOIN_RESPONSE`
```csharp
4   uint    RequestID
4   uint    PlayerJID
1   byte    RequestResponse // 0 = Deny, 1 = Accept
```
