### REQUEST
`0x7516 - CLIENT_AGENT_FRPVP_UPDATE_REQUEST` 
```csharp
1   byte    FRPVPMode
```

### RESPONSE
`0xB516 - CLIENT_AGENT_FRPVP_UPDATE_RESPONSE` 
```csharp
1   byte    result
if(result == 1)
{
    4   uint    Player.UniqueID
    1   byte    Player.FRPVPMode
}
else if(result == 2)
{
    2   ushort  errorCode
}
```
***

See also:
* [[FRPVPMode]]
* [[FRPVPErrorCode]]