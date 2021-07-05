`0x385F - SERVER_AGENT_SIEGE_UPDATE`
```csharp
1   byte    type
if (type == SiegeUpdateType.Entered)
{
	1   byte    unkByte01
	4   uint    Siege.ID
	2   ushort    Guild.NameLength
	*   string    Guild.Name
	1   uint    Guild.ID
	2   ushort    Guild.OwnerNameLength
	*   string    Guild.OwnerName
	1   ulong    unkULong01
	1   ulong    unkULong02
	1   ulong    unkULong03
	1   ulong    unkULong04
	1   ulong    unkULong05
	1   uint    unkUInt01
	1   ulong    unkULong06
	1   ulong    unkULong07
	1   ulong    unkULong08
	1   uint    unkUInt02
	1   byte    Siege.State
	1   uint    unkUInt03
}
else if (type == SiegeUpdateType.Taken)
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