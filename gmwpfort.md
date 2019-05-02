```csharp
4   uint    wpCount

for(int wpIndex = 0; wpIndex < wpCount; wpIndex++)
{
    4   uint    wpName.Length
    *   string  wpName
    {
        2   ushort  wpLocation.RegionID
        2   ushort  wpLocation.pad0     //struct padding
        4   float   wpLocation.XOffset
        4   float   wpLocation.YOffset
        4   float   wpLocation.ZOffset
        4   uint    wpLocation.WorldID
    }
```