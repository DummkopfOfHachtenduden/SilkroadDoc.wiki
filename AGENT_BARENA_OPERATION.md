`0x74D3 - SERVER_AGENT_BARENA_REQUEST` 

```csharp
1    byte   operation

if (operation == BArenaOperation.RegisterState)
{
    1    byte   UnkByte01
    1    byte   state // 1 = Registered, 2 = Canceled
}
```
***

See also
* [[BArenaOperation]]