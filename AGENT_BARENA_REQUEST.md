`0x74D2 - CLIENT_AGENT_BARENA_REQUEST` 

```csharp
1    byte   register // 1 = Register, 2 = Cancel
if (register == 1)
{
    1    byte   barenaGameType
    1    byte   barenaMatchType
}
```
***

See also
* [[BArenaGameType]]
* [[BArenaMatchType]]