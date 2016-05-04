```csharp
12  string  Header
4   uint    PointerVertices
4   uint    PointerBones
4   uint    PointerFaces
4   uint    PointerUnk3
4   uint    PointerUnk4
4   uint    PointerBoundingBox
4   uint    PointerGates
4   uint    PointerCollision                                //0 when not used (characters, items, etc..)
4   uint    PointerUnk8                                     //0 in every file :/
4   uint    PointerUnk9                                     

4   uint    unkUInt0                                        
4   uint    unkUInt1                                        //Indicates special collision
4   uint    unkUInt2
4   uint    Lightmap                                        //0 = None, 1024 = Lightmap
4   uint    unkUInt3

4   uint    Name.Length
*   string  Name
4   uint    Material.Length
*   string  Material
4   uint    unkUInt4

//PointerVertices will get you here
4   uint vertexCount
for (int index = 0; index < vertexCount; index++)
{
    12  Vector3 vertex
    12  Vector3 normal
    8   Vector2 textureCoordinate    
    if(Lightmap > 0)
    {
        8   Vector2 lightmapCoordinate
    }    
    12  Vector3 unkVector0
}

if(Lightmap > 0)
{
    4   uint    LightmapPath.Length
    *   string  LightmapPath
}

//PointerBones will get you here
4   uint    boneCount
for (int boneIndex = 0; boneIndex < boneCount; boneIndex++)
{
    4   uint    BoneName.Length
    *   string  BoneName
}

if(boneCount > 0)
{
    for (int index = 0; index < vertexCount; index++)
    {
        1   byte    boneIndex1                              //Index of BoneName
        2   ushort  boneWeight1                             //Used to weight the two transformation matricies
        1   byte    boneIndex2                              //Index of BoneName
        2   ushort  boneWeight2                             //Used to weight the two transformation matricies
    }
}

//PointerFaces will get you here
4   uint    faceCount
for (int i = 0; i < faceCount; i++)
{
    2   ushort  face0
    2   ushort  face1
    2   ushort  face2
}

//PointerUnk3 will get you here
4   uint    unk3Count
for (int i = 0; i < unk3Count; i++)
{
    4   float   unkFloat0
    4   uint    unkUInt5
}

//PointerUnk4 will get you here
4   uint    unk4Count
for (int i = 0; i < unk4Count; i++)
{
    4   uint    unkUInt6                                    //Index from unk3
    4   uint    unkUInt7                                    //Index from unk3      
    4   float   unkFloat1    
}

for (int i = 0; i < unk4Count; i++)
{
    4   uint    unkUInt8                                    //Index from unk4
}

if(unk4Count > 0)
{
    4   uint    unkUInt9                                    //0 or 1
    4   float   unkFloat2
    4   float   unkFloat3
    4   float   unkFloat4
    4   float   unkFloat5
    4   float   unkFloat6
    4   float   unkFloat7
    4   float   unkFloat8
    4   uint    unkUInt10                                   //Index from unk4
}

//PointerBoundingBox will get you here
24  float  AABB

//PointerGates will get you here
4   uint    gateCount
for (int i = 0; i < unk6Count; i++)
{
    4   uint    gateName.Length
    *   string  gateName
    4   uint    gatePointCount
    for (int ii = 0; ii < gatePointCount; ii++)
    {
        12  Vector3 gatePoint
    }
    4   uint    gateLineCount
    for (int ii = 0; ii < gateLineCount; ii++)
    {
        2   ushort  pointIndexA
        2   ushort  pointIndexB
        2   ushort  pointIndexC
    }
}

//PointerUnk9 will get you here
4   uint    unk9Count                                       //0 in every file :/

//PointerCollision
if(PointerCollision > 0)
{
    4   uint    pointCount
    for (int i = 0; i < pointCount; i++)
    {
        12  Vector3 point
        1   byte    unkByte0
    }
    
    4   uint    objectGroundCount
    for (int i = 0; i < objectGroundCount; i++)
    {
        2   ushort  pointIndexA
        2   ushort  pointIndexB
        2   ushort  pointIndexC
        2   ushort  unkUShort0
        if(unkUInt1 == 6 || unkUInt1 == 7 || unkUInt1 == 14)
        {
            1   byte    unkByte1
        }
    }
    
    4   uint    objectOutlinesCount
    for (int i = 0; i < objectOutlinesCount; i++)
    {
        2   ushort  pointIndexA
        2   ushort  pointIndexB
        2   ushort  neighbourA                              //Index of neighbour triangle A --> ObjectGround
        2   ushort  neighbourB                              //Index of neighbour triangle B --> ObjectGround --> FFFF --> no neighbour triangle
        1   byte    collisionFlag                           
        if(unkUInt1 == 5 || unkUInt1 == 7)        
        {
            1   byte    unkByte2
        }
    }
    
    4   uint    objectInlinesCount
    for (int i = 0; i < objectInlinesCount; i++)
    {
        2   ushort  pointIndexA
        2   ushort  pointIndexB
        2   ushort  neighbourA                              //Index of neighbour triangle A --> ObjectGround
        2   ushort  neighbourB                              //Index of neighbour triangle B --> ObjectGround --> FFFF --> no neighbour triangle
        1   byte    collisionFlag                           
        if(unkUInt1 == 5 || unkUInt1 == 7)        
        {
            1   byte    unkByte2
        }
    }
    
    if(unkUInt1 == 4 || unkUInt1 == 5 || unkUInt1 ==6 || unkUInt1 == 7 || unkUInt1 == 8)
    {
        4   uint    eventCount
        for (int i = 0; i < eventCount; i++)
        {
            4   uint    eventName.Length
            *   string  eventName            
        }
    }
    
    4   float   unkFloat9
    4   float   unkFloat10
    4   uint    unkUInt11
    4   uint    unkUInt12    
    4   uint    unkCount
    for (int i = 0; i < unkCount; i++)
    {
        4   uint    unkCount2
        for (int ii = 0; ii < unkCount2; ii++)
        {
            2   ushort  unkUShort1
        }
    }
}

//EOF
```

![Sample](http://i.imgur.com/8vE36nU.png)

[Credits to theonly112 for is initial release.](http://www.elitepvpers.com/forum/sro-coding-corner/1992824-wip-silkroad-file-formats-bsr-bms-bmt-bsk-ban.html)

[Credits to illstar (keinplan1337) for his initial hitbox parsing](http://www.stealthex.org/site/showthread.php?5178-VB.NET-Silkroad-*.bms-hitbox)