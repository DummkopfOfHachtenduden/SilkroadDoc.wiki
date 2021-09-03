State updates need to be propagates down the ceritifaction hierarchy.

### Structure
```cs
1    byte   updateFlag      //ServerStateUpdateFlag
if(updateFype.HasFlag(ServerStateUpdateFlag.ServerBody))
{
    1   byte    iteratorFlag       //ITERATOR_BEGIN = 0
    while(true)
    {
        1    byte   iteratorFlag    //ITERATOR_NEXT = 1, ITERATOR_END = 2
        if(iteratorFlag == 2)
            break;
        
        2   short  serverBody.ID
        4   int    serverBody.State
    }
}

if(updateFype.HasFlag(ServerStateUpdateFlag.ServerCord))
{
    1   byte    iteratorFlag       //ITERATOR_BEGIN = 0
    while(true)
    {
        1    byte   iteratorFlag    //ITERATOR_NEXT = 1, ITERATOR_END = 2
        if(iteratorFlag == 2)
            break;
        
        4   int   serverCord.ID
        4   int   serverCord.State
    }
}
```

### Related pages
- [FRAMEWORKMSG_STATE_REQ](0x6005-FRAMEWORKMSG_STATE_REQ.md)
- [ServerStateUpdateFlag](ServerStateUpdateFlag.md)
- [ServerBodyState](ServerBodyState.md)
- [ServerCordState](ServerCordState.md)