```csharp
12  string  Header
4   uint    PointerResourceRoot
4   uint    PointerResourceList
4   uint    PointerUnk0                                     //0 in every file
4   uint    PointerUnk1                                     //0 in every file
4   uint    PointerUnk2                                     //0 in every file
4   uint    PointerUnk3                                     //0 in every file
4   uint    PointerUnk4                                     //0 in every file

4   uint    Type                                            //See ResourceTypes

4   uint    Name.Length
*   string  Name
4   uint    unkUInt0                                        //3 when resources contain animation
4   uint    unkUInt1                                        //2 when resources contain particles

//PointerResourceRoot will get you here
4   uint    rootResource.Length
*   string  rootResource

//PointerResourceList will get you here
4   uint    resourceCount
for (int resourceIndex = 0; resourceIndex < resourceCount; resourceIndex++)
{
    4   uint    resource.Length
    *   string  resource
}
```

Related pages:   
[Resource](JMXVRES-0109)   
[ResourceTypes](ResourceTypes)