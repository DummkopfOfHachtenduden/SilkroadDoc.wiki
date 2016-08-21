### REQUEST

`0x750B - CLIENT_AGENT_CONSIGNMENT_SETTLE_REQUEST`
```csharp
1   byte    itemCount
foreach(item)
{
    4   uint    PersonalID
}
```

### RESPOSNE

`0xB50B - SERVER_AGENT_CONSIGNMENT_SETTLE_RESPONSE`
```csharp
1   byte    result
if(result == 1)
{
    1   byte    itemCount
    foreach(item)
    {
        4   uint    PersonalID
    }
}
else if(result == 2)
{
    2   ushort  errorCode
}
```

*** 

See also:
* [[ConsignmentErrorCode]]