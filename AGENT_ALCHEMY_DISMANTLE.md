### REQUEST

`0x7157 - CLIENT_AGENT_ALCHEMY_DISMANTLE_REQUEST`
```csharp
1   byte    SlotCount
*   byte[]  Slots
```

### RESPONSE

`0xB157 - SERVER_AGENT_ALCHEMY_DISMANTLE_RESPONSE`
```csharp
1   byte    result
if(result == 2)
{
    2   ushort  errorCode
}
```

*** 

See also:
* [[AlchemyErrorCode]]