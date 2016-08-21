### REQUEST

`0x750A - CLIENT_AGENT_CONSIGNMENT_BUY_REQUEST`
```csharp
2   ushort  Seller.Length
*   string  Seller
4   uint    PersonalID
4   uint    item.RefItemID
```

### RESPONSE

`0xB50A - SERVER_AGENT_CONSIGNMENT_BUY_RESPONSE`
```csharp
1   byte    result
if(result == 1)
{
    4   uint    PersonalID
    1   byte    item.Slot
    *   object  item.<genericItemData>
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