## Request
`CLIENT_AGENT_LOGOUT_REQUEST = 0x7005`
```csharp
1   byte    LogoutMode
```

## Response
`SERVER_AGENT_LOGOUT_RESPONSE = 0xB005`
```csharp
1   byte    result
if(result == 1)
{
    1   byte    Countdown   //in seconds
    1   byte    LogoutMode
}
else if(result == 2)
{
    2   ushort  errorCode
}
```

## Cancel request
`CLIENT_AGENT_LOGOUT_CANCEL_REQUEST = 0x7006`
```csharp
//Empty
```

## Cancel response
`SERVER_AGENT_LOGOUT_CANCEL_RESPONSE = 0xB006`
```csharp
1   byte    result
if(result == 2)
{
    2   ushort  errorCode
}
```

## Success
Sent after the countdown ends and switches client into correct [[Process]] depending on [[LogoutMode]]

`SERVER_AGENT_LOGOUT_SUCCESS = 0x300A`
```csharp
//Empty
```

***

See also:
* [[LogoutMode]]
* [[LogoutErrorCode]]