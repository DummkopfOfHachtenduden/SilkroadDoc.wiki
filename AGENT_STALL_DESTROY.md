### REQUEST

`0x70B2 - CLIENT_AGENT_STALL_DESTROY_REQUEST`
```csharp
//Empty
```

### RESPOSNE

`0xB0B2 - SERVER_AGENT_STALL_DESTROY_RESPONSE`
```csharp
1   byte    result
if(result == 2)
{
    2   ushort  errorCode
}
```

*** 

See also:
* [[StallErrorCode]]