### REQUEST
`0x7506 - CLIENT_AGENT_CONSIGNMENT_DETAIL_REQUEST`
```csharp
1   byte    DetailType
2   ushort  Seller.Length
*   string  Seller
4   uint    PersonalID
4   uint    RefItemID
```

### RESPONSE
`0xB506 - SERVER_AGENT_CONSIGNMENT_DETAIL_RESPONSE`
```csharp
1   byte    result
if(result == 1)
{
    1   byte    DetailType
    2   ushort  Seller.Length
    *   string  Seller
    4   uint    PersonalID
    *   object  item.<genericItemData>
}
else if(result == 2)
{
    2   ushort  errorCode
}
```

***

See also:
* [[ConsignmentDetailType]]
* [[ConsignmentErrorCode]]
* [[genericItemData]]