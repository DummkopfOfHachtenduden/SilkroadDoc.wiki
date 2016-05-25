## Join request
`0x7001 - CLIENT_AGENT_CHARACTER_SELECTION_JOIN_REQUEST`
```csharp
2   ushort  Name.Length
*   string  Name
```
## Join response
`0xB001 - SERVER_AGENT_CHARACTER_SELECTION_JOIN_RESPONSE`
```csharp
2   ushort  Name.Length
*   string  Name
```

***

## Action request
`0x7007 - CLIENT_AGENT_CHARACTER_SELECTION_ACTION_REQUEST`

## Action response
`0xB007 - SERVER_AGENT_CHARACTER_SELECTION_ACTION_RESPONSE`

***

## Rename request
`0x7450 - CLIENT_AGENT_CHARACTER_SELECTION_RENAME_REQUEST`

## Rename response
`0xB450 - SERVER_AGENT_CHARACTER_SELECTION_RENAME_RESPONSE``

***

See also:
* [[CharacterSelectionErrorCode]]