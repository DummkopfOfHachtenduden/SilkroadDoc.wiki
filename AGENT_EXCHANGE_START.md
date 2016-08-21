### REQUEST
`0x7081 - CLIENT_AGENT_EXCHANGE_START_REQUEST`
```csharp
4   uint    target.UniqueID
```

### RESPONSE
`0xB081 - SERVER_AGENT_EXCHANGE_START_RESPONSE`
```csharp
1   byte    result
if(result == 1)
{
    4   uint    target.UniqueID
}
else if(result == 2)
{
    2   ushort  errorCode
}
```

*** 

See also:
* [[InventoryErrorCode]]