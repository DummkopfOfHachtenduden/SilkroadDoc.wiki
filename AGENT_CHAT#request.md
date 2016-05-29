> If there is linking items in chat available the message is Unicode.

## Request
`0x7025 - CLIENT_AGENT_CHAT_REQUEST`
```csharp
1   byte    chatType
1   byte    chatIndex
if(chatType == ChatType.PM)
{
    2   ushort  reciver.Length
    *   string  reciver
}
2   ushort  message.Length
*   string  message
```

## Response
`0xB025 - SERVER_AGENT_CHAT_RESPONSE`
```csharp
1   byte    result
if(result == 2)
{
    2   ushort  errorCode    
}
1   byte    chatType
1   byte    chatIndex
```

## Update
`0x3026 - SERVER_AGENT_CHAT_UPDATE`
```csharp
1   byte    chatType
if(chatType == ChatType.All ||
   chatType == ChatType.AllGM ||
   chatType == ChatType.NPC)
{
    4   uint    message.Sender.UniqueID
}
else if(chatType == ChatType.PM ||
        chatType == ChatType.Party ||
        chatType == ChatType.Guild ||
        chatType == ChatType.Global ||
        chatType == ChatType.Stall ||
        chatType == ChatType.Union ||
        chatType == ChatType.Accademy)        
{
    2   ushort  message.Sender.Name.Length
    *   string  message.Sender.Name
}
2   ushort  message.Length
*   string  message
```

***

See also:
* [[ChatType]]
* [[ChatErrorCode]]