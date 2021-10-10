`0x304E - SERVER_AGENT_CHARACTER_INFO_UPDATE`
```csharp
1   byte    updateType
if(updateType == CharacterInfoUpdateType.Gold)
{
    8   ulong    gold
}
else if(updateType == CharacterInfoUpdateType.SP)
{
    4   uint    skillPoints
}
else if(updateType == CharacterInfoUpdateType.BerserkerPoints)
{
    1   byte    berserkerPoints
}
```

See also:
* [[CharacterInfoUpdateType]]