`0x7062 - CLIENT_AGENT_PARTY_INVITE_REQ`
```cs
4   uint    GID // of player to be invited
```

`0xB062 - SERVER_AGENT_PARTY_INVITE_ACK`
```cs
1   byte    result
if(result == 2)
{
    2   ushort  errorCode
}
```