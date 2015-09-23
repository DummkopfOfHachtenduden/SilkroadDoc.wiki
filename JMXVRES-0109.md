```csharp
12  byte[]  Header                          // JMXVRES 0109
4   uint    PointerMaterial                 // Structure:OK,         Usage:*.bmt
4   uint    PointerMesh                     // Structure:OK,         Usage:*.bms
4   uint    PointerSkeleton                 // Structure:OK,         Usage:*.bsk
4   uint    PointerAnimation                // Structure:OK,         Usage:*.ban
4   uint    PointerUnknown4                 // Structure:OK,         Usage: Look for particles?
4   uint    PointerUnknown5                 // Structure:OK,         Usage: Attachment points (weapons, avatars, nasruns). But what about spooky skeletons?
4   uint    PointerEffect                   // Structure:Incomplete, Usage: *.wav, *.efp, *.ddj
4   uint    PointerBoundingBox              // Structure:OK,         Usage: AABB, OOBB and other collision stuff

4   uint    unkUInt0                        //Important!
4   uint    unkUInt1
4   uint    unkUInt2
4   uint    unkUInt3
4   uint    unkUInt4

2   ushort  unkUShort0                      //bsrType0 -> Investigate
2   ushort  unkUShort1                      //bsrType1 -> Investigate

4   uint    Name.Length
*   string  Name

48  byte[]  unkBuffer

//PointerBoundingBox will get you here
4   uint    rootMesh.Length
*   string  rootMesh
24  float[] AABB
24  float[] OOBB
4   uint    boundingBoxExtraFlag
if(boundingBoxExtraFlag)
{
    64  float[] extraBoundingBox            //TODO: VISUALIZE TO UNDERSTAND
}

//PointerMaterial will get you here
4   uint    materialCount
for (int materialIndex = 0; materialIndex < materialCount; materialIndex++)
{
    4   uint    Material.unkUInt0           
    4   uint    Material.Path.Length
    4   uint    Material.Path
}

//PointerMesh will get you here
4   uint    meshCount
for (int meshIndex = 0; meshIndex < meshCount; meshIndex++)
{       
    4   uint    Mesh.Path.Length
    4   uint    Mesh.Path
}

//PointerAnimation will get you here
4   uint    unkUInt5
4   uint    unkUInt6
4   uint    animationCount
for (int animationIndex = 0; animationIndex < animationCount; animationIndex++)
{       
    4   uint    Animation.Path.Length
    4   uint    Animation.Path
}

//PointerSkeleton will get you here
4   uint    skeletonCount
for (int skeletonIndex = 0; skeletonIndex < skeletonCount; skeletonIndex++)
{       
    4   uint    Skeleton.Path.Length
    4   uint    Skeleton.Path
    4   uint    Skeleton.unkUInt0           //Could be located behind. Find multiple skeletons or != 0
}
//  4   uint    Material.unkUInt0           //or here


//PointerUnknown4 will get you here
4   uint    unknown4Count
for (int unknown4Index = 0; unknown4Index < unknown4Count; unknown4Index++)
{       
    4   uint    unknown4.Name.Length
    4   uint    unknown4.Name
    4   uint    unknown4ExtraCount
    for (int unknown4ExtraIndex = 0; unknown4ExtraIndex < unknown4ExtraCount; unknown4ExtraIndex++)
    {
        4   uint    unknown4ExtraValue
    }
}

//PointerUnknown5 will get you here
4   uint    unknown5GroupCount
for (int unknown5GroupIndex = 0; unknown5GroupIndex < unknown5GroupCount; unknown5GroupIndex++)
{       
    4   uint    unknown5Group.Name.Length
    4   uint    unknown5Group.Name   
    
    4   uint    entryCount
    for (int unknown5ExtraIndex = 0; unknown5ExtraIndex < entryCount; unknown5ExtraIndex++)
    {
        4   uint    entry.unkUInt0
        4   uint    entry.unkUInt1
        
        4   uint    entryExtraCount
        for(int entryExtraIndex = 0; entryExtraIndex < entryExtraCount; entryExtraIndex++)
        {
            4   uint    extraValue0
            4   uint    extraValue1
            4   uint    extraValue2            
        }
        
        4   uint    entry.unkUInt2          //0x02 00 00 00
        4   uint    entry.unkFloat0
        4   uint    entry.unkFloat1
        4   uint    entry.unkFloat2
        4   uint    entry.unkFloat3
        4   uint    entry.unkFloat4
    }
}

//PointerSoundEffect
4   uint    soundEffectCount
for (int soundEffectIndex = 0; soundEffectIndex < soundEffectCount; soundEffectIndex++)
{
    // 00 00 00 00 
    // FF FF FF FF 
    // 07 00 00 00 
    // 62 6F 77 5F 72 75 6E - bow_run
    // 01 00 00 00
    // 00 00 05 00 <- type?
    // 00 00 00 3F = 0.5f
    // 01 00 00 00 
    // 10 00 00 00 = 16
    // FF FF FF FF
    // 00 00 00 00 
    // 00 00 00 00 
    // 00 00 00 00 
    // 01 00 00 00 
    // C0 00 00 00 
    // 03 00 00 00
    // 00 00 00 00
    // 00 00 20 41 = 10.0f
    // 00 00 C8 42 = 100.0f
    // 00 00 00 00
    // 00 00 00 00 
    // 00 00 00 00
    // 00 00 00 00
    // 00 00 00 00
    
    // 00 00 00 00             
    // 07 00 00 00                 
    // 64 65 66 61 75 6C 74 - default
    // 02 00 00 00
        // 01 00 00 00 
            // 1F 00 00 00
            // 70 72 69 6D 5C 73 6E 64 5C 70 6C 61 79 65 72 5C 6D 76 72 75 6E 67 72 6F 75 6E 64 2E 77 61 76 - prim\snd\player\mvrunground.wav
            // 23 01 00 00
            // 07 00 00 00 
            // 73 6E 64 5F 72 75 6E - snd_run
        
        // 01 00 00 00
            // 1F 00 00 00 
            // 70 72 69 6D 5C 73 6E 64 5C 70 6C 61 79 65 72 5C 6D 76 72 75 6E 67 72 6F 75 6E 64 2E 77 61 76 - prim\snd\player\mvrunground.wav
            // 6B 02 00 00    
            // 07 00 00 00
            // 73 6E 64 5F 72 75 6E - snd_run 
}
```