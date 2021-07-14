`0x34B1 - SERVER_AGENT_FLAGWAR_UPDATE` 

```csharp
1    byte   updateType
if (updateType == FlagWarUpdateType.OperationResult) // 255
{
    2    ushort   errCode // 0 = success
}
```
***

See also
* [[FlagWarUpdateType]]