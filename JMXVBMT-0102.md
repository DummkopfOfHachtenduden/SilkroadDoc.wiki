```csharp
12  char[]  Header                              //JMXVBMT 0102
4   uint    entryCount
for(int i = 0; i < entryCount; i++)
{
    4   uint    Entry.Name.Length
    *   string  Entry.Name    
    4   float   Entry.unkFloat00                //Ambiente.A ???
    4   float   Entry.unkFloat01                //Ambiente.R ???
    4   float   Entry.unkFloat02                //Ambiente.G ???
    4   float   Entry.unkFloat03                //Ambiente.B ???
    4   float   Entry.unkFloat04                //Diffuse.A ???
    4   float   Entry.unkFloat05                //Diffuse.R ???
    4   float   Entry.unkFloat06                //Diffuse.G ???
    4   float   Entry.unkFloat07                //Diffuse.B ???
    4   float   Entry.unkFloat08                //Specular.A ???
    4   float   Entry.unkFloat09                //Specular.R ???
    4   float   Entry.unkFloat10                //Specular.G ???
    4   float   Entry.unkFloat11                //Specular.B ???
    4   float   Entry.unkFloat12                //Emissive.A ???
    4   float   Entry.unkFloat13                //Emissive.R ???
    4   float   Entry.unkFloat14                //Emissive.G ???
    4   float   Entry.unkFloat15                //Emissive.B ???
    4   uint    Entry.unkUInt0
    4   uint    Entry.unkUInt1
    4   uint    Entry.Texture.Length
    *   string  Entry.Texture
    4   float   Entry.unkFloat16
    2   ushort  Entry.unkUShort0
    1   byte    Entry.unkByte0        
}
```