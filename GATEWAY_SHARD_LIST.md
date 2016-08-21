# Request
`CLIENT_GATEWAY_SHARD_LIST_REQUEST = 0x6101`
```csharp
//Encrypted
//Empty
```

# Response
`SERVER_GATEWAY_SHARD_LIST_RESPONSE = 0xA101`
```csharp
//Farm
while(true)
{
    1   bool    hasEntries
    if(!hasEntries) 
        break;

    1   byte    farm.ID 
    2   ushort  farm.Name.Length
    *   string  farm.Name 
}

//Shards
while(true)
{
    1   bool    hasEntries
    if(!hasEntries) 
        break;

    2   ushort  shard.ID
    2   ushort  shard.Name.Length
    *   string  shard.Name
    2   ushort  shard.OnlineCount
    2   ushort  shard.Capacity
    1   bool    shard.IsOperating
    1   byte    shard.FarmID
}
```

***

# Ping request
`CLIENT_GATEWAY_SHARD_LIST_PING_REQUEST = 0x6106`
```csharp
//Encrypted
//Empty
```
# Ping response
`CLIENT_GATEWAY_SHARD_LIST_PING_RESPONSE = 0xA106`
```csharp
1   byte    result
if(result == 0x01)
{
    1   byte    Farm.ID
    4   uint    IPAddress //IPv4
}
else
{
    1   byte    errorCode
}
```