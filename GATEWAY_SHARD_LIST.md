# Request
`CLIENT_GATEWAY_SHARD_LIST_REQUEST = 0x6101`
```charp
//Encrypted
//Empty
```

# Response
`SERVER_GATEWAY_SHARD_LIST_RESPONSE = 0xA101`
```charp
//GlobalOperations
while(true)
{
	1	bool	hasEntries
	if(!hasEntries)	
		break;
	
	1	byte	operation.ID
	2	ushort	operation.Name.Length
	*	string	operation.Name
}

//Shards
while(true)
{
	1	bool	hasEntries
	if(!hasEntries)	
		break;
	
	2	ushort	shard.ID
	2	ushort	shard.Name.Length
	*	string	shard.Name
	2	ushort	shard.OnlineCount
	2	ushort	shard.Capacity
	1	bool	shard.IsChecked
	1	byte	shard.Operation.ID	
}
```

***

# Ping request
`CLIENT_GATEWAY_SHARD_LIST_PING_REQUEST = 0x6106`
```charp

```
# Ping response
`CLIENT_GATEWAY_SHARD_LIST_PING_RESPONSE = 0xA106`
```charp

```

***

See also:
* [[SilkroadTimeStamp]]