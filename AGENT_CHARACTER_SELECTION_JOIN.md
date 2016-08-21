### REQUEST
`0x7001 - CLIENT_AGENT_CHARACTER_SELECTION_JOIN_REQUEST`
```csharp
2   ushort  Name.Length
*   string  Name
```
### RESPONSE
`0xB001 - SERVER_AGENT_CHARACTER_SELECTION_JOIN_RESPONSE`
```csharp
1   byte    result
if(result == 0x02)
{
    2   ushort  errorCode
}
```

***

See also:
* [[CharacterSelectionErrorCode]]