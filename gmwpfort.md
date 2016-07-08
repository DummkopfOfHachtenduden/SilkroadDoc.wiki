```csharp
4	uint	entrycount

for(int i = 0; i < entryCount; i++)
{
	4	uint	WarpName.Length
	*	string	WarpName
	2	ushort	RegionID
	2	ushort	Unk //We don't fully understand what exactly is this ushort, it can be 0, or anything else and the warp wont be affected, will always work. 
	4	float	Xpos
	4	float	Ypos
	4	float	Zpos
	4	uint	WorldID
}
```