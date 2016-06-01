
## Request
`CLIENT_GATEWAY_PATCH_REQUEST = 0x6100`

```csharp
//Encrypted
1   byte    OperationType
2   ushort  ServiceName.Length
*   string  ServiceName
4   uint    Version
```

## Response
`SERVER_GATEWAY_PATCH_RESPONSE = 0xA100`

```csharp
//Massive
1	byte	result
if(result == 0x02)
{
	1	byte	errorCode
	if(errorCode == 0x02)
	{
		2	ushort	DownloadServer.IP.Length
		*	string	DownloadServer.IP
		2	ushort	DownloadServer.Port
		4	uint	DownloadServer.CurVersion
		
		while(true)
		{
			1	bool hasEntries
			if(!hasEntries)
				break;
			
			4	uint	file.ID
			2	ushort	file.Name.Length			
			*	string	file.Name
			2	ushort	file.Path.Length
			*	string	file.Path
			4	uint	file.Length //in bytes
			1	bool	file.ToBePacked //into pk2
		}		
	}
}
```

***

See also:
* [[PatchErrorCodes]]
* [[OperationType]]