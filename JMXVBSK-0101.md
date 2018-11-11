```csharp
12  string  Signature
4   uint    primNodeCount   //number of bones
for (int i = 0; i < primNodeCount; i++)
{
    1   byte    unkByte0
    4   uint    boneName.Length 
    *   string  boneName
    4   uint    parentBoneName.Length
    *   string  parentBoneName

    16  Vector4 rotationToParent
    12  Vector3 translationToParent
    
    16  Vector4 rotationToOrigin
    12  Vector3 translationToOrigin
    
    16  Vector4 rotationToUnknown
    12  Vector3 translationToUnknown
    
    4   uint    childBoneCount
    for (int ii = 0; ii < childBoneCount; ii++)
    {
        4   uint    childBoneName.Length
        *   string  childBoneName
    }    
}
4   uint    unkUInt0    //ASSERT(nCount == 0)
4   uint    unkUInt1    //ASSERT(nCount == 0)
```

[Credits to theonly112 for is initial release.](http://www.elitepvpers.com/forum/sro-coding-corner/1992824-wip-silkroad-file-formats-bsr-bms-bmt-bsk-ban.html)

![ChinamanSkeleton](http://i.imgur.com/WMFbVfdl.png)
![ChinamanSkeletonHand](http://i.imgur.com/DaOyqpgl.png)
![RocSkeletonBlended](http://i.imgur.com/ggXclA7l.png)