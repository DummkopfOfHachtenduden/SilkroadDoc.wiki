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
enum SiegeUpdateType: byte
{
	WillStartAt30 = 1,
	Started = 2,
	MinutesLeft30 = 3,
	MinutesLeft20 = 4,
	MinutesLeft10 = 5,
	Ended = 6,
	Taken = 8,
	MinutesLeft1 = 9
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