### REQUEST

`0x7083 - SERVER_AGENT_EXCHANGE_APPROVE_REQUEST`
```csharp
//Empty
```

### RESPONSE

`0xB083 - SERVER_AGENT_EXCHANGE_APPROVE_RESPONSE`
```csharp
1   byte    result
if(result == 2)
{
    2   ushort  errorCode
}
```

***

See also:
* [[InventoryErrorCode]]