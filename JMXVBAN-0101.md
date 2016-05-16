_This file format is marked as obsolete!_

Only references found:
> prim\ani\char\china\man\spidey_attack01.ban   
> prim\ani\mob\china\chakji\chakji_stand02.ban

```csharp
12  string  Header      //JMXVBAN 0101
4   uint    Name.Length
*   string  Name
4   uint    Duration
4   uint    FramesPerSecond
4   uint    IsContinuous
4   uint    animatedBoneCount
foreach(animatedBone)
{
    4   uint    BoneName.Length
    *   string  BoneName    
    4   uint    keyframeCount
    foreach(keyframe)
    {
        4   uint        RotationTime        //Both times where identical in all test files.
        4   uint        TranslationTime     //They reduced it in JMXVBAN 0102 to a keyframeList
        16  Quaternion  Rotation
        12  Vector3     Translation
    }
}
//EOF
```

[Credits to theonly112 for is initial release.](http://www.elitepvpers.com/forum/sro-coding-corner/1992824-wip-silkroad-file-formats-bsr-bms-bmt-bsk-ban.html)