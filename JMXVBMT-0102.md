```csharp
12  char[]  Header                      //JMXVBMT 0102
4   uint    entryCount
for(int i = 0; i < entryCount; i++)
{
    4   uint    Entry.Name.Length
    *   string  Entry.Name    
    4   float   unkFloat00              //Ambiente.A ???
    4   float   unkFloat01              //Ambiente.R ???
    4   float   unkFloat02              //Ambiente.G ???
    4   float   unkFloat03              //Ambiente.B ???
    4   float   unkFloat04              //Diffuse.A ???
    4   float   unkFloat05              //Diffuse.R ???
    4   float   unkFloat06              //Diffuse.G ???
    4   float   unkFloat07              //Diffuse.B ???
    4   float   unkFloat08              //Specular.A ???
    4   float   unkFloat09              //Specular.R ???
    4   float   unkFloat10              //Specular.G ???
    4   float   unkFloat11              //Specular.B ???
    4   float   unkFloat12              //Emissive.A ???
    4   float   unkFloat13              //Emissive.R ???
    4   float   unkFloat14              //Emissive.G ???
    4   float   unkFloat15              //Emissive.B ???
    4   uint    Entry.unkUInt0
    4   uint    Entry.unkUInt1
    4   uint    Entry.Texture.Length
    *   string  Entry.Texture
    4   float   unkFloat16
    2   ushort  unkUShort0
    1   byte    unkByte0        
}
```