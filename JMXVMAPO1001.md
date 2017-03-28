[Credits to "The other place" for is initial release.](http://said.thathat.net/2009/07/silkroad-maps-smviewer-project.html)

```csharp
12  char[]  Header      //JMXVMAPO1001
for (int i = 0; i < 144; i++) //2.5f
{
	2	ushort	group.entryCount
	for (int ii = 0; ii < group.entryCount; ii++)
	{
		4	uint	entry.ObjectID	//from MapObjectIndex
		4	float	entry.X
		4	float	entry.Y
		4	float	entry.Z
		2	ushort	entry.Visibility //0xFFFF visible
		4	float	entry.Theta
		4	uint	entry.UniqueID
		2	ushort	entry.Scale
		2	ushort	entry.RegionID			
	}
}
```