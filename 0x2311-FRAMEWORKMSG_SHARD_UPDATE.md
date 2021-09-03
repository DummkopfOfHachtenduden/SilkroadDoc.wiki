```cs
2   ushort  shardID
1   byte    updateType  //ShardUpdateType
if(updateType == ShardUpdateType.Name)
{
    2   ushort  Name.Length
    *   string  Name
}
else if(updateType == ShardUpdateType.MaxUser)
{
    2   ushort  MaxUser
}
```

[[ShardUpdateType]]