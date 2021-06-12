`0x385F - SERVER_AGENT_SIEGE_UPDATE`
```csharp
1   byte    type
if (type == SiegeUpdateType.Taken)
{
	4   uint    siegeId
	2   ushort    guildNameLength
	*   string    guildName
}
```

```csharp
enum SiegeId: uint
{
	Jangan = 1,
	Hotan = 3,
	Bandit = 6
}
```


See also:
* [[SiegeUpdateType]]