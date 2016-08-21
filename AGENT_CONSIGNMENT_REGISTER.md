### REQUEST

`0x7508 - CLIENT_AGENT_CONSIGNMENT_REGISTER_REQUEST`
```csharp
1   byte    itemCount   //Maximum of 8 registations possible per request
foreach(item)
{
    1   byte    item.SourceSlot
    4   uint    SellCnt
    4   uint    item.RefItemID
    4   uint    item.TidGroupID
    8   ulong   Price
}
```

### RESPONSE

`0xB508 - SERVER_AGENT_CONSIGNMENT_REGISTER_RESPONSE` 
```csharp
1   byte    result
if(result == 1)
{
    1   byte    itemCount
    foreach(item)
    {
        1   byte    item.SourceSlot
        1   byte    SaleStatus
        4   uint    PersonalID
        4   uint    item.RefItemID
        8   ulong   Deposit
        8   ulong   SellFee
        4   uint    EndDate //epoch
    }
}
else if(result == 2)
{
    2   ushort  errorCode
}
```

***

See also:
* [[ConsignmentSaleStatus]]
* [[ConsignmentErrorCode]]