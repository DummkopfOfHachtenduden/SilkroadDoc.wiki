`0x3101 - SERVER_AGENT_GUILD_INFO_DATA`
```cs
4   uint    Guild.ID
2   ushort    Guild.NameLength
*   string    Guild.Name
1   byte    Guild.Level
4   uint    Guild.Points
2   ushort    Guild.NoticeTitleLength
*   string    Guild.NoticeTitle
2   ushort    Guild.NoticeTextLength
*   string    Guild.NoticeText
4   uint    unkUInt01
1   byte    unkByte01
1   byte    Guild.MemberCount
foreach(Guild.Member)
{
    4   uint    Member.ID
    2   ushort    Member.NameLength
    *   string    Member.Name
    1   byte    Member.unkByte01
    1   byte    Member.Level
    4   uint    Member.DonatedPoints
    4   uint    Member.GuildPermissionsFlags
    4   uint    Member.unkUInt01
    4   uint    Member.unkUInt02
    4   uint    Member.unkUInt03
    2   ushort    Member.NicknameLength
    *   string    Member.Nickname
    4   uint    Member.ModelId
    1   byte    Member.IsOwner
    1   byte    Member.IsOffline
}
```

See also:
* [[GuildPermissionsFlags]]