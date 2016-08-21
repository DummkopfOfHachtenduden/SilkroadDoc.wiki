### REQUEST

`0x74E0 - CLIENT_AGENT_TAP_UPDATE_REQUEST`
```csharp
//Empty
```
	
### RESPONSE

`0xB4E0 - SERVER_AGENT_TAP_UPDATE_RESPONSE`
```csharp
foreach(entry) //entryCount taken from INFO packet.
{
	4	uint	traderUnionPoints
	4	uint	thiefUnionPoints	
}
```