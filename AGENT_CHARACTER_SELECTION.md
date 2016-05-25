## Join request
`0x7001 - CLIENT_AGENT_CHARACTER_SELECTION_JOIN_REQUEST`
```csharp
2   ushort  Name.Length
*   string  Name
```
## Join response
`0xB001 - SERVER_AGENT_CHARACTER_SELECTION_JOIN_RESPONSE`
```csharp
1   byte    result
if(result == 0x02)
{
    2   ushort  errorCode
}
```

***

## Action request
`0x7007 - CLIENT_AGENT_CHARACTER_SELECTION_ACTION_REQUEST`
```csharp
1   byte    action
if(action == CharacterSelectionAction.Create)
{
	2   ushort  Name.Length
	*   string  Name
	4   uint    RefObjID
	1   byte    Scale
	4   uint    RefItemID // EQUIP_SLOT_MAIL
	4   uint    RefItemID // EQUIP_SLOT_PANTS
	4   uint    RefItemID // EQUIP_SLOT_BOOTS
	4   uint    RefItemID // EQUIP_SLOT_WEAPON
}
else if(action == CharacterSelectionAction.Delete || 
        action == CharacterSelectionAction.CheckName || 
        action == CharacterSelectionAction.Restore)
{
	2   ushort  Name.Length
	*   string  Name
}
```
## Action response
`0xB007 - SERVER_AGENT_CHARACTER_SELECTION_ACTION_RESPONSE`
```csharp
1   byte    action
1   byte    result
if(result == 0x01 && type == CharacterSelectionAction.List)
{
	1   byte    characterCount
	foreach(character)
	{
		4   uint    character.RefObjID
		2   ushort  character.Name.Length
		*   string  character.Name
		1   byte    character.Scale
		1   byte    character.CurLevel
		8   ulong   character.ExpOffset
		2   ushort  character.Strength
		2   ushort  character.Intelligence
		2   ushort  character.StatPoint
		4   uint    character.CurHP 
		4   uint    character.CurMP
		1   bool    isDeleting
		if(isDeleting)
		{
			4   uint    character.DeleteTime	//in Minutes
		}
		
		1   byte    guildMemberClass
		1   bool    isGuildRenameRequired
		if(isGuildRenameRequired)
		{
			2   ushort  CurGuildName.Length
			*   string  CurGuildName
		}		
		1   byte    academyMemberClass
		
		1   byte    itemCount
		foreach(item)
		{
			4   uint    item.RefItemID
			1   byte    item.Plus
		}
		
		1   byte    avatarItemCount
		foreach(avatarItem)
		{
			4   uint    avatarItem.RefItemID
			1   byte    avatarItem.Plus
		}
	}
}
else if(result == 0x02)
{
	2   ushort  errorCode
}              
```
***

## Rename request
`0x7450 - CLIENT_AGENT_CHARACTER_SELECTION_RENAME_REQUEST`
```csharp
1	byte	renameAction
if(renameAction == CharacterSelectionRenameAction.CharacterRename ||
   renameAction == CharacterSelectionRenameAction.GuildRename)
{
	2	ushort	curName.Length
	*	string	curName
	2	ushort	newName.Length
	*	string	newName
}
else if(renameAction == CharacterSelectionRenameAction.GuildNameCheck)
{
	2	ushort	Name.Length
	*	string	Name
}
```
## Rename response
`0xB450 - SERVER_AGENT_CHARACTER_SELECTION_RENAME_RESPONSE``
```csharp
1	byte	renameAction
1	byte	result
if(result == 0x02)
{
	2	ushort	errorCode	//errorCode depending on CharacterRename or GuildRename
}
```
***

See also:
* [[CharacterSelectionAction]]
* [[CharacterSelectionMemberClass]]
* [[CharacterSelectionRenameAction]]
* [[CharacterSelectionErrorCode]]
* [[CharacterSelectionRenameErrorCode]]