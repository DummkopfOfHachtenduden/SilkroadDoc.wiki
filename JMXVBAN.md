```csharp
12  string  Signature           //"JMXVBAN 0102"
4   int     Int0                //Introduced in JMXVBAN 0102, 0 in all files
4   int     Int1                //Introduced in JMXVBAN 0102, 0 in all files
4   int     Name.Length
*   string  Name
4   int     Duration            // in ms
4   int     FramesPerSecond
4   int     Type                // 0 = OneShot, 1 = Cyclic

//Timings of the keyframes, so you can interpolate between two poses.
4   uint    keyframeTimeCount
foreach(keyframeTime)
{
    4   uint    keyframeTime    // in ms
}

//Amount of bones that have transformations, that are different from their bind poses.
4   uint    animatedBoneCount
foreach(animatedBone)
{
    4   uint    boneName.Length
    *   string  boneName    
    4   uint    keyframeCount
    foreach(keyframe)
    {
        //These two together give you the transformation Matrix relative to it's parent bone/joint.
        16  Quaternion  Rotation
        12  Vector3     Translation
    }
}
//EOF
```

![Animation](http://i.imgur.com/UdjYFlt.gif)

* [Credits to theonly112 for is initial release.](http://www.elitepvpers.com/forum/sro-coding-corner/1992824-wip-silkroad-file-formats-bsr-bms-bmt-bsk-ban.html)