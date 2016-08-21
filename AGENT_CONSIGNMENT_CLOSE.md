### REQUEST

`0x7507 - CLIENT_AGENT_CONSIGNMENT_CLOSE_REQUEST`
```csharp
//Empty
```

### RESPONSE
`0xB507 - CLIENT_AGENT_CONSIGNMENT_CLOSE_RESPONSE`
```csharp
1   byte    result
if(result == 2)
{
    2   ushort  errorCode
}
```

***

See also:
* [[ConsignmentErrorCode]]