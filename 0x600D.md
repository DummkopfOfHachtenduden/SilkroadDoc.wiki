```cs
1   byte    type    //MassiveMsgType
if(type == MassiveMsgType.Header)
{
    2   ushort  wMsgCount
    2   ushort  wRealMsgID
}
else
{
    4089    byte    realMsgDataSegment
}
```

```cs
enum MassiveMsgType : byte
{
    Data = 0,
    Header = 1,
}
```

***

A word from [pushedx about 0x600D](http://www.elitepvpers.com/forum/sro-coding-corner/798253-release-work-progress-loginserver-packet-documentation.html#post7805486)