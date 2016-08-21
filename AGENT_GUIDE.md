### REQUEST
`0x70EA - CLIENT_AGENT_GUIDE_REQUEST`
```csharp
8   ulong   GuideFlag
```

### RESPONSE
`0xB0EA - SERVER_AGENT_GUIDE_RESPONSE`
```csharp
1   byte    result
if(result == 0x01)
{
    8   ulong   GuideFlag    
}
else
{
    2   ushort  errorCode
}
```

***

See also:
* [[GuideFlag]]
* [[GuideErrorCode]]