### REQUEST

`0x7082 - SERVER_AGENT_EXCHANGE_CONFIRM_REQUEST`
```csharp
//Empty
```

### RESPONSE

`0xB082 - SERVER_AGENT_EXCHANGE_CONFIRM_RESPONSE`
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