### REQUEST

`0x70A2 - CLIENT_AGENT_SKILL_MASTERY_LEARN_REQUEST`
```csharp
4   uint  Mastery.ID
1   byte  useSP // 1 = True (Any other value will avoid spent SP)
```

### RESPONSE

`0xB0A2 - SERVER_AGENT_SKILL_MASTERY_LEARN_RESPONSE`
```csharp
1   byte    result
if (result == 1)
{
    4   uint  Mastery.ID
    1   byte  Mastery.Level
}
```