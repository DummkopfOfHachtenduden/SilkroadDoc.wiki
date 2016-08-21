### REQUEST

`0x7006 - CLIENT_AGENT_LOGOUT_CANCEL_REQUEST`
```csharp
//Empty
```

### RESPONSE

`0xB006 - SERVER_AGENT_LOGOUT_CANCEL_RESPONSE`
```csharp
1   byte    result
if(result == 2)
{
    2   ushort  errorCode
}
```

***

See also:
* [[LogoutMode]]
* [[LogoutErrorCode]]