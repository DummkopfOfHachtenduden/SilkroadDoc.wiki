### KeySender (Server) -> KeyRecipient (Client):
```cs
1   byte    byOption  // EncodingOption
if(option & EncodingOption.Encryption)
{
    8   ulong   qwInsecureBlowfishKey
}
if(option & EncodingOption.ErrorDetection)
{
    4   uint    dwSequenceSeed
    4   uint    dwChecksumSeed
}
if(option & EncodingOption.KeyExchange)
{
    //SenderInfo
    8   ulong   qwInitialBlowfishKey
    4   uint    dwGenerator
    4   uint    dwPrime
    4   uint    dwSenderPublic
}
if(option & EncodingOption.KeyValidation) // this must be standalone
{    
    8   ulong  dwSenderSignature    //ServerSignature
}
```
```cs
enum EncodingOption : byte
{    
    None = 1 << 0,
    Encryption = 1 << 1,
    ErrorDetection = 1 << 2,
    KeyExchange = 1 << 3,
    KeyValidation = 1 << 4,
}
```

### KeyRecipient (Client) -> KeySender (Server):
```cs
//RecipientInfo
4   uint   dwRecipientPublic
8   ulong  qwRecipientSignature
```

### Related pages
- [NETENGINE_MSG_SESSION_HANDSHAKE_ACK](0x9000-NETENGINE_MSG_SESSION_HANDSHAKE_ACK.md)