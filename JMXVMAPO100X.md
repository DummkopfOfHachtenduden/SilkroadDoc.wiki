[Credits to "The other place" for is initial release.](http://said.thathat.net/2009/07/silkroad-maps-smviewer-project.html)

```csharp
const byte JMXVMAPO1000_GROUP_COUNT = 108; //3.33333333..
const byte JMXVMAPO1001_GROUP_COUNT = 144; //2.5

12  char[]  Header      //JMXVMAPM1000 or JMXVMAPM1001
for (int i = 0; i < GROUP_COUNT; i++) //GROUP_COUNT depending on Header 
{
	2	ushort	group.entryCount
	for (int i = 0; i < JMXVMAPO1001_GROUP_COUNT; i++)
	{
		4	uint	entry.ObjectID	//from MapObjectIndex
		4	float	entry.X
		4	float	entry.Y
		4	float	entry.Z
		2	ushort	entry.unkUShort0
		4	float	entry.Theta
		4	uint	entry.UniqueID
		2	ushort	entry.unkUShort1
		if(header is JMXVMAPM1001)
		{			
			2	ushort	entry.RegionID			
		}
	}
}
```