`0x34D2 - SERVER_AGENT_BARENA_OPERATION` 

```csharp
1    byte   operation

if (operation == BArenaOperation.RegisterState)
{
    1    byte   errCode
    if (errCode == 0)
    {
        1    byte   state // 1 = Registered, 2 = Canceled
        1    byte   UnkByte02
    }
}
```
***

See also
* [[BArenaOperation]]