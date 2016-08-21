`0x3089 - SERVER_AGENT_EXCHANGE_UPDATE`
```csharp
1   byte    updateType
if(updateType == ExchangeUpdateType.Item)
{
	1	byte	Slot
	*	object	<genericItemData>
}
else if(updateType == ExchangeUpdateType.Gold)
{
	8   ulong   Gold	
}
```

See also:
* [[ExchangeUpdateType]]
* [[genericItemData]]