```cs
//Header
12  char[]  header.Signature
4   uint    header.BlockOffset
4   uint    header.BlockLinkOffset
4   uint    header.ChunkOffset
4   uint    header.BlockGroupOffset
4   uint    header.BlockNameOffset
4   uint    header.Offset5                                    // Has been 0 in every file...
4   uint    header.Offset6                                    // Has been 0 in every file...
4   uint    header.BoundingBoxOffset  

//ObjGeneralInfo
4   uint    objInfo.Type
4   uint    objInfo.Name.Length
*   string  objInfo.Name
4   uint    objInfo.unkUInt0
4   uint    objInfo.unkUInt1

2  ushort   dungeon.RegionID

//CollisionOffset
24  float[] dungeon.CollisionBox0
24  float[] dungeon.CollisionBox1 // not used in CRTNavMeshDungeon

//BlockOffset
4   uint    dunBlockCnt
for (int i = 0; i < dunBlockCnt; i++)
{
    4   uint    block.Path.Length
    *   string  block.Path
    
    4   uint    block.Name.Length
    *   string  block.Name    
    
    //field_17
    4   uint    block.unkUInt0
    
    12  Vector3 block.Position
    4   float   block.Yaw
    4   float   block.IsEntrance            // obsolete?
    24  float[] block.CollisionBox0
    
    //field_18
    4   uint    block.unkUInt1
    
    //FogParamters
    4   uint    block.FogParam.Color
    4   float   block.FogParam.NearPlane
    4   float   block.FogParam.FarPlane
    4   float   block.FogParam.Intensity
    1   byte    block.FogParam.hasHeightFog
    if(block.FogParam.hasHeightFog)            // == 0x01
    {
        4   float   block.FogParam.unkFloat3
        4   float   block.FogParam.unkFloat4
        4   float   block.FogParam.unkFloat5
        4   float   block.FogParam.unkFloat6
    }
    
    1   byte   block.unkByte1
    if(block.unkByte1)                      // == 0x02?
    {
        12  Vector3 block.unkVector0
        12  Vector3 block.unkVector1
        4   uint    block.unkUInt2
    }
    
    4   uint    block.unkString.Length
    *   string  block.unkString             //""

    4   uint    block.RoomIndex
    4   uint    block.FloorIndex
    
    4   uint    iCount                      //iCount < 100
    *   uint[]  block.ConnectedBlockIndices // lists blocks that are connected (walkable) to this block
    
    4   uint    iCount
    *   uint[]  block.VisibleBlockIndices   // lists block that can be seen from this block. (portal based occlusion culling)
    
    4   uint    dwObjCount
    4   uint    dwColObjCount
    for (int ii = 0; ii < objCount; ii++)
    {
        4   uint    obj.Path.Length
        *   string  obj.Path
    
        4   uint    obj.Name.Length
        *   string  obj.Name 
        
        12  Vector3 obj.Position
        12  Vector3 obj.Rotation
        12  Vector3 obj.Scale
        
        4   uint    obj.Flag                //0 = None, 2 = ColObj, 4 = WaterObj
        4   uint    obj.Int0                //
        4   float   obj.RadiusSqrt
        if(obj.Flag & 4)
        {
            4   uint    obj.WaterColor
        }      
    }
    
    4   uint    lightCount
    for (int ii = 0; ii < lightCount; ii++)
    {
        4   uint    light.Name.Length
        *   string  light.Name 
        
        12  Vector3 light.Position
        12  Color3  light.Color0
        12  Color3  light.Color1
        12  Color3  light.Color2

        4   float   light.Float0
        4   float   light.Float1
        4   float   light.Float2
    }
}

//ChunkOffset
4   uint    dungeon.ChunksX
4   uint    dungeon.ChunksY
4   uint    dungeon.ChunksZ
4   uint    chunkCount
foreach(chunk)
{
    4   uint    chunk.ID            // 10 bit per dimension, YZX
    4   uint    chunk.BlockCount
    *   uint[]  chunk.BlockIndices
}

//BlockLinkOffset
4   uint    blockLinkCount
foreach(blockLinkCount)
{
    4   uint    blockLink.ConnectionCount
    *   uint[]  blockLink.BlockIndices          // neighbor blocks
}

//IndexNameOffset
4   uint    roomCounter
for (int roomIndex = 0; roomIndex < roomCounter; roomIndex++)
{
    4   uint    roomName.Length
    *   string  roomName
}
4   uint    floorCounter
for (int floorIndex = 0; floorIndex < floorCounter; floorIndex++)
{
    2   ushort  floorName.Length
    *   string  floorName
}

//BlockGroups
4   uint    blockGroupCount
for (int i = 0; i < blockGroupCount; i++)
{
    2   ushort  group.Name.Length
    *   string  group.Name
    4   uint    group.Flag                                 //0 or 1 -> Service?
    4   uint    group.blockCount
    4   uint[]  group.BlockIndices
}

//EOF
```