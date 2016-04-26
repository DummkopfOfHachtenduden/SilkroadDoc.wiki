```csharp
12  string  Header
4   uint    BoneCount
for (int boneIndex = 0; boneIndex < boneCount; boneIndex++)
{
    if(boneIndex > 0)
    {
        4   uint    relatedBoneCount                        //Number of bones with same parent bone. Bone itself included
        for (int ii = 0; ii < relatedBoneCount; ii++)
        {
            2   ushort  relatedBone.Name.Length
            *   string  relatedBone.Name
        }        
    }    
    
    1   byte    unkByte0
    2   ushort  Bone.Name.Length    
    *   string  Bone.Name
    2   ushort  ParentBone.Name.Length
    *   string  ParentBone.Name
    
    //Vector4
    4   float   rotationToParent.X
    4   float   rotationToParent.Y
    4   float   rotationToParent.Z
    4   float   rotationToParent.W
    
    //Vector3
    4   float   translationToParent.X
    4   float   translationToParent.Y
    4   float   translationToParent.Z
    
    //Vector4
    4   float   rotationToOrigin.X
    4   float   rotationToOrigin.Y
    4   float   rotationToOrigin.Z
    4   float   rotationToOrigin.W
    
    //Vector3
    4   float   translationToOrigin.X
    4   float   translationToOrigin.Y
    4   float   translationToOrigin.Z
    
    //Vector4
    4   float   unkRotation0.X
    4   float   unkRotation0.Y
    4   float   unkRotation0.Z
    4   float   unkRotation0.W
    
    //Vector3
    4   float   unkTranslation0.X
    4   float   unkTranslation0.Y
    4   float   unkTranslation0.Z
}

4   uint    unkUInt0
4   uint    unkUInt1
4   uint    unkUInt2
```

[Credits to theonly112 for is initial release.](http://www.elitepvpers.com/forum/sro-coding-corner/1992824-wip-silkroad-file-formats-bsr-bms-bmt-bsk-ban.html)

Sample Skeleton visualized by theonly112:
![Sample Skeleton visualized by theonly112](http://i49.tinypic.com/15x2zp1.jpg)
Source:
http://forum.ragezone.com/f721/wip-silkroad-file-formats-bsr-860286/#post7128382