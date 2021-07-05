`0x385F - SERVER_AGENT_SIEGE_UPDATE`
```csharp
1   byte    type
if (type == SiegeUpdateType.Entered)
{
	1   byte    unkByte01 // 3?
	4   uint    Siege.ID
	2   ushort    Guild.NameLength
	*   string    Guild.Name
	4   uint    Guild.ID
	2   ushort    Guild.OwnerNameLength
	*   string    Guild.OwnerName
	8   ulong    unkULong01
	8   ulong    unkULong02
	8   ulong    unkULong03 // 3?
	8   ulong    unkULong04
	8   ulong    unkULong05
	4   uint    unkUInt01
	8   ulong    unkULong06 // 6?
	8   ulong    unkULong07
	8   ulong    unkULong08
	4   uint    unkUInt02
	1   byte    Siege.State // 1 = Activated, 2 = Deactivated
	4   uint    unkUInt03 // 1
}
else if (type == SiegeUpdateType.Taken)
{
	4   uint    Siege.Id
	2   ushort    Guild.NameLength
	*   string    Guild.Name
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