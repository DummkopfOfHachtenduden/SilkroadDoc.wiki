_This file format is marked as obsolete!_

Search "JMXVMAPO1000" (7 hits in 7 files):
> \Map\0\0.o  
> \Map\0\1.o  
> \Map\0\2.o  
> \Map\1\0.o  
> \Map\1\1.o  
> \Map\54\84.o  
> \Map\55\84.o  

```csharp
12  char[]  Header      //JMXVMAPO1000
for (int i = 0; i < 108; i++) //3.333333f
{
	2	ushort	group.entryCount
	for (int ii = 0; ii < group.entryCount; ii++) 
	{
		4	uint	entry.ObjectID	//from MapObjectIndex
		4	float	entry.X
		4	float	entry.Y
		4	float	entry.Z
		2	ushort	entry.unkUShort0
		4	float	entry.Theta
		4	uint	entry.UniqueID
		2	ushort	entry.unkUShort1		
	}
}
```