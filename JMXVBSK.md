* [Credits to theonly112 for his initial release.](http://www.elitepvpers.com/forum/sro-coding-corner/1992824-wip-silkroad-file-formats-bsr-bms-bmt-bsk-ban.html)   
* [Credits to Cruor for his initial release.](http://www.silkroadforums.com/viewtopic.php?p=1157282#p1157282)

```cs
//CPrimBranch : CPrim, IPrim
12  string  Signature
4   uint    subPrimCount   //number of bones
for (int i = 0; i < subPrimCount; i++)
{
    //CPrimBone : CPrimNode, CSubPrim
    //BoneData
    1   byte    boneType            //0 = CPrimBone, 1 = CPrimDummy
    4   uint    boneName.Length 
    *   string  boneName
    4   uint    parentBoneName.Length
    *   string  parentBoneName

    //Transform
    16  Quaternion  rotationToParent
    12  Vector3     translationToParent
    
    //Transform
    16  Quaternion  rotationToOrigin
    12  Vector3     translationToOrigin
    
    //Transform
    16  Quaternion  rotationToUnknown
    12  Vector3     translationToUnknown
    
    4   uint    childBoneCount
    for (int ii = 0; ii < childBoneCount; ii++)
    {
        4   uint    childBoneName.Length
        *   string  childBoneName
    }    
}
4   uint    unkUInt0    //ASSERT(nCount == 0)?
4   uint    unkUInt1    //ASSERT(nCount == 0)?
```

## Sample pictures
![ChinamanSkeleton](http://i.imgur.com/WMFbVfdl.png)
![ChinamanSkeletonHand](http://i.imgur.com/DaOyqpgl.png)
![RocSkeletonBlended](http://i.imgur.com/ggXclA7l.png)