`0x30FF - AGENT_GUILD_ENTITY_UPDATE`
```cs
4   uint    dwGID
4   uint    Guild.ID
2   ushort  Guild.Name.Length
*   string  Guild.Name
2   ushort  Member.GrandName
*   string  Member.GrandName
4   uint    Guild.CurRestRev
4   uint    Union.ID
4   uint    Union.CurCrestRev
1   byte    Guild.IsFriendly    // Crossed swords above head
1   byte    Member.SiegeAuthority
```