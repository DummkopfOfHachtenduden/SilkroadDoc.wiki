State requests should be answered with [FRAMEWORKMSG_STATE_UPDATE](0x2005 - FRAMEWORKMSG_STATE_UPDATE.md)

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
        
        4   int   iteratorFlag.ID
    }
}
```

### Related pages
- [FRAMEWORKMSG_STATE_UPDATE](0x2005-FRAMEWORKMSG_STATE_UPDATE.md)
- [ServerStateUpdateFlag](ServerStateUpdateFlag.md)
- [ServerBodyState](ServerBodyState.md)
- [ServerCordState](ServerCordState.md)