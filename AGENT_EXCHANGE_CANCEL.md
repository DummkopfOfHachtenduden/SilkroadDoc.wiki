### REQUEST

`0x7084 - SERVER_AGENT_EXCHANGE_CANCEL_REQUEST`
```csharp
//Empty
```

### RESPONSE

`0xB084 - SERVER_AGENT_EXCHANGE_CANCEL_RESPONSE`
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