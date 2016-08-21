### REQUEST
```csharp
4	uint	NPC.UniqueID
4	uint	donatedGP
```

### RESPONSE

```csharp
1	byte	result
if(result == 1)
{
	4	uint	GP
	//UIIT_MSG_GUILD_GP_SUBSCRIPION_RESULT
	//Contributed [%d]GP.	
}
else if(result == 2)
{
	2	ushort	errorCode
}
```