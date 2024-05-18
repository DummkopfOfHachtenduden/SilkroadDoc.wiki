## Request
`CLIENT_GATEWAY_LOGIN_REQUEST = 0x6102`
```csharp
//Encrypted
1   byte    Content.ID
2   ushort  Username.Length
*   string  Username
2   ushort  Password.Length
*   string  Password
2   ushort  Shard.ID
```
## Response
`SERVER_GATEWAY_LOGIN_RESPONSE = 0xA102`
```csharp
1   byte    result
if(result == 0x01)
{
    4   uint    AgentServer.Token
    2   ushort  AgentServer.IP.Length
    *   string  AgentServer.IP
    2   ushort  AgentServer.Port
}
else if(result == 0x02)
{
    1   byte    errorCode
    if(errorCode == 0x01)
    {
        4   uint    MaxAttempts
        4   uint    CurAttempts
    }
    else if(errorCode == 0x02)
    {
        1   byte    blockType
        if(blockType == BlockType.Punishment)
        {
            2   ushort  punishment.Reason.Length
            *   string  punishment.Reason
            2   ushort  punishment.EndDate.Year
            2   ushort  punishment.EndDate.Month
            2   ushort  punishment.EndDate.Day
            2   ushort  punishment.EndDate.Hour
            2   ushort  punishment.EndDate.Minute
            2   ushort  punishment.EndDate.Second
            2   ushort  punishment.EndDate.Microsecond
        }
    }
}
else if(result == 0x03) //Custom Message as A102 result, not supported by every client.
{
    //I've not looked into this yet.
    1   byte    unkByte0
    1   byte    unkByte1
    2   ushort  Message.Length
    *   string  Message
    2   ushort  unkUShort0
}
```

***

## IBUV challenge
`SERVER_GATEWAY_LOGIN_IBUV_CHALLENGE = 0x2322`
```csharp
1   byte    image.Flag
2   ushort  image.remain	//in bytes
2   ushort  image.compressed //in bytes
2   ushort  image.uncompressed //in bytes
2   ushort  image.width //200
2   ushort  image.height //64
*   byte[]  image.compressedData
```

## IBUV confirm request
`CLIENT_GATEWAY_LOGIN_IBUV_CONFIRM_REQUEST = 0x6323`
```csharp
2   ushort  Code.Length
*   string  Code
```

## IBUV confirm response
`SERVER_GATEWAY_LOGIN_IBUV_CONFIRM_RESPONSE = 0xA323`
```csharp
1   byte    result
if(result = 0x02)
{
    4   uint    MaxAttempts
    4   uint    CurAttempts
}
```

***

See also:
* [[OperationType]]
* [[LoginErrorCode]]
* [[BlockType]]
* [ImageCodeServer (C#)](http://www.elitepvpers.com/forum/sro-coding-corner/1320065-imagecodeserver-c.html)