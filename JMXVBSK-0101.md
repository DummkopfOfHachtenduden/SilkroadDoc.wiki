[Credits to theonly112 for his initial release.](http://www.elitepvpers.com/forum/sro-coding-corner/1992824-wip-silkroad-file-formats-bsr-bms-bmt-bsk-ban.html)   
[Credits to Cruor for his initial release.](http://www.silkroadforums.com/viewtopic.php?p=1157282#p1157282)

```csharp
12  string  Signature               // JMXVBSK 0101
4   uint    subPrimCount            // number of bones
for (int i = 0; i < primNodeCount; i++)
{
    1   byte    subPrimType         // 0 = PrimBone, 1 = PrimDummy
    4   uint    boneName.Length 
    *   string  boneName
    4   uint    parentBoneName.Length
    *   string  parentBoneName

    16  Vector4 rotationToParent    // quaternion
    12  Vector3 translationToParent
    
    16  Vector4 rotationToOrigin    // quaternion
    12  Vector3 translationToOrigin
    
    16  Vector4 rotationToUnknown   // quaternion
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

## Sample pictures
![ChinamanSkeleton](http://i.imgur.com/WMFbVfdl.png)
![ChinamanSkeletonHand](http://i.imgur.com/DaOyqpgl.png)
![RocSkeletonBlended](http://i.imgur.com/ggXclA7l.png)