### REQUEST

`0x70B5 - CLIENT_AGENT_STALL_LEAVE_REQUEST`
```csharp
//Empty
```
	
### RESPONSE

`0xB0B5 - SERVER_AGENT_STALL_LEAVE_RESPONSE`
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