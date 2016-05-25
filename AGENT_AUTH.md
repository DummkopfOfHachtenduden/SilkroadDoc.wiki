## Request
`CLIENT_AGENT_AUTH_REQUEST = 0x6103`
```csharp
//Encrypted
4   uint    Token //from LOGIN_RESPONSE
2   ushort  Username.Length
*   string  Username
2   ushort  Password.Length
*   string  Password
1   byte    OperationType
6   byte[]  MAC-Address
```

## Response
`SERVER_AGENT_AUTH_RESPONSE = 0xA103`
```csharp
1   byte    result
if(result == 0x02)
{
    1   byte    errorCode
}
```

***

See also:
* [[AuthErrorCode]]