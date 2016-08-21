### REQUEST

`0x7509 - CLIENT_AGENT_CONSIGNMENT_UNREGISTER_REQUEST`
```csharp
1   byte    itemCount
foreach(item)
{
    4   uint    PersonalID
}
```
### RESPONSE

`0xB509 - SERVER_AGENT_CONSIGNMENT_UNREGISTER_RESPONSE`
```csharp
1   byte    result
if(result == 1)
{
    1   byte    itemCount
    foreach(item)
    {
        4   uint    PersonalID
        1   byte    item.Slot
        *   object  item.<genericItemData>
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
* [[genericItemData]]